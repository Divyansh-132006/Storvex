# Storvex / UFDS application architecture

This guide describes the application as it is currently wired in this
repository, including the deployed three-service path, file lifecycle,
authentication, encryption, erasure coding, APIs, and the separate standalone
implementation.

## 1. At a glance

The Render configuration deploys three services:

```text
Browser (React SPA)
        |
        | HTTPS / JSON / multipart uploads / streamed downloads
        v
storvex-frontend (ufds-frontend)
        |
        | HTTPS /api/*
        v
storvexx-backend (ufds-backend; public API gateway)
        |
        | HTTPS + internal service token
        | owner JWT on private file operations
        v
storvex-storage (server; encryption and 4+1 storage)
        |                         |
        | MongoDB metadata        | five provider slots
        v                         v
     MongoDB                GridFS (development) or
                            S3-compatible object stores
```

In ordinary use, a person interacts with the frontend and gateway. The gateway
authenticates the person and handles the public API contract. The storage
service owns encrypted distributed files, their shards, and their share-link
records. The gateway sends requests to storage using a server-only internal
token and passes the person's access JWT for owner-protected operations.

### The three meanings of “server”

| Component | Repository directory | Main responsibility |
|---|---|---|
| Frontend | `ufds-frontend/` | Renders the UI, keeps the short-lived access token in browser memory, sends API calls to the gateway, and displays uploads, files, downloads, and shares. |
| Backend / gateway server | `ufds-backend/` | Public entry point for the SPA; handles user authentication, sessions, authorization, validation, legacy-file access, and proxies distributed-storage requests. It does not perform the 4+1 encryption workflow itself. |
| Storage server | `server/` | Service-to-service API for encrypted distributed storage. Its file routes require the internal service credential and owner access token; it derives file keys, encrypts content and metadata, creates/checks shards, and reads/repairs provider objects. |

“Backend” and “server” are often used interchangeably, but here there are two
Node.js servers. The **gateway** is the public application backend; the
**storage server** is a separately deployed backend service behind it.

### Repository layout and which code is deployed

| Path | Role |
|---|---|
| `ufds-frontend/` | Frontend referenced by `render.yaml`; React 19/Vite SPA. |
| `ufds-backend/` | Public Express gateway referenced by `render.yaml`. |
| `server/` | Encrypted 4+1 storage service referenced by `render.yaml`. |
| `client/` | Separate Vite/React client implementation; not the frontend selected by `render.yaml`. |
| `server/src/` | Storage service implementation, including crypto, erasure coding, providers, and repair worker. |
| `ufds-backend/` | Gateway implementation, including auth, legacy GridFS handling, and storage proxy. |

The root `client/` + `server/` combination is a separate, standalone
implementation with overlapping auth and file APIs. Do not assume it is the
frontend used by the Render deployment: `render.yaml` explicitly uses
`ufds-frontend/`, `ufds-backend/`, and `server/`. The gateway can also serve
legacy files already held in its GridFS bucket.

## 2. Request and data workflows

### Sign up, sign in, and session refresh

1. The browser sends registration or login requests to the gateway's
   `/api/auth` routes. Google sign-in uses the gateway's Google OAuth flow.
2. The gateway validates input and credentials. Passwords are stored as bcrypt
   hashes (cost 12), not plaintext. Google identity is verified by the gateway.
3. The gateway issues a short-lived access JWT and a random refresh token.
   The refresh token is stored in MongoDB only as a SHA-256 digest and sent to
   the browser in an HttpOnly cookie.
4. The frontend keeps the access JWT in JavaScript memory and sends it as a
   Bearer token. When an API request returns 401, it attempts one refresh using
   the cookie, then retries the request.
5. Refresh rotates the token. Reuse of a revoked refresh token revokes active
   tokens in that session family. Logout revokes the refresh token and clears
   the cookie.

The gateway's access JWT has the user's id in `sub`; the storage service checks
the signature using the shared `JWT_ACCESS_SECRET` and uses `sub` as the owner
id. This is why the gateway and storage service must be configured with the
same access-token secret.

### Upload

1. The authenticated frontend sends a single multipart `file` to
   `POST /api/files/upload` on the gateway.
2. The gateway streams the request to storage rather than buffering the whole
   upload. It forwards the owner JWT, `Idempotency-Key` (if present), and the
   multipart content headers, and adds `x-internal-service-token`.
3. Storage requires both the internal service credential and a valid owner
   access JWT. It applies the upload-size/quota checks and creates a pending
   metadata record.
4. Storage assigns a file id, random 32-byte file salt, key version, and
   random storage key. It derives the file and metadata keys, then encrypts
   the incoming stream. The original filename and MIME type are encrypted
   separately as metadata.
5. The encrypted byte stream is SHA-256 hashed, split into 1 MiB blocks, and
   assembled into 4+1 groups. Storage writes each group's five shards to the
   configured provider slots, records their checksums and locations, and
   verifies provider writes/readback according to configuration.
6. After storage and metadata are complete, the file record is committed. A
   failed upload is marked failed and successful partial provider writes are
   cleaned up best-effort. An idempotency key can return the existing file
   record instead of creating a duplicate upload.

The default upload threshold is five verified shards per group. Thus, the
system can recover a later single-shard failure, but a new upload normally
fails if a provider cannot store its shard. `UPLOAD_MIN_SHARDS_PER_GROUP`
controls that threshold.

### List and download

- The gateway authenticates the user and returns the combined list of that
  user's legacy GridFS files and distributed-storage files.
- For a distributed file download, the gateway forwards the request and
  streams the response back. Storage checks ownership, reads the needed
  provider objects, checks shard size and SHA-256 digest, and reconstructs one
  missing/corrupt shard per group with parity when necessary.
- Storage trims the padded tail of the final group using the recorded
  ciphertext size, then decrypts and authenticates all units in a preflight
  pass before beginning the HTTP response. It fetches/reconstructs and
  decrypts a second pass to stream the file to the caller. This avoids
  returning partial plaintext before discovering a later authentication
  failure; the tradeoff is additional storage reads and decryption work.
- Legacy GridFS downloads are served by the gateway from the old bucket and
  are not encrypted using the new distributed-storage encryption scheme.

### Share links

1. The file owner creates a link through the authenticated gateway. The
   gateway proxies creation to storage with the owner JWT and internal token.
2. Storage generates an unguessable token, stores its SHA-256 digest rather
   than the raw token, and records optional expiration, download limit, and
   bcrypt password hash.
3. The raw link is returned once so the owner can copy it. Listing links
   returns status and usage but not the raw tokens.
4. A public visitor opens `/s/:token` in the SPA. Public info/download calls
   pass through the gateway to storage using the internal token; the user's
   JWT is intentionally not forwarded. Storage checks the token, status,
   expiration, download limit, and optional password before decrypting and
   streaming the file.
5. Owners can revoke links. Deleting a file also deletes its links.

Possession of an active share link grants the access allowed by that link.
Treat it like a bearer secret; use expiry, download limits, or a password when
appropriate.

## 3. Encryption, hashes, and erasure coding

### Key derivation

Each distributed file gets a random 32-byte salt and a key version. The
storage service derives separate 32-byte keys from a versioned master key
using HKDF-SHA-256:

```text
file key = HKDF-SHA-256(master key, file salt, "ufds-file-v1:<file id>")
meta key = HKDF-SHA-256(master key, file salt, "ufds-meta-v1:<file id>")
```

Master keys are loaded from `MASTER_KEY_V<n>` environment variables (base64
for exactly 32 bytes). MongoDB stores the salt and key version, not the
derived keys or master key. `CURRENT_KEY_VERSION` selects the key for new
files; older keys must remain configured while files encrypted with them are
still needed.

### ChaCha20-Poly1305: confidentiality plus authenticated integrity

ChaCha20-Poly1305 is an **authenticated-encryption-with-associated-data
(AEAD)** algorithm. It encrypts bytes and attaches a 16-byte Poly1305
authentication tag. Decryption fails if ciphertext, tag, or authenticated
context was changed. The 12-byte nonce is not secret; it must never be reused
with the same key.

For file content, the storage service:

- encrypts in units up to 1 MiB using the per-file derived key;
- constructs a nonce from the unit index (a 64-bit big-endian counter in the
  final eight bytes of a 12-byte nonce);
- authenticates the file id, unit index, and final-unit marker as associated
  data; and
- appends each 16-byte tag to its encrypted unit.

The per-file key and unit counter make these nonces distinct for a file. The
final marker and index bind units to their position, so units cannot be
silently reordered, substituted between files, or truncated without
authentication failure.

Metadata such as the original filename and MIME type is also encrypted with
ChaCha20-Poly1305 under the separately derived metadata key. Its record
contains a random 12-byte nonce, ciphertext, and 16-byte tag, encoded as
base64; the file id is authenticated as associated data.

This is **server-side encryption**, not browser-side or zero-knowledge
encryption. Plaintext reaches the storage service over the service connection
before encryption, and the storage service has access to the master key
configuration needed to decrypt files.

### SHA-256: digest, not encryption

SHA-256 maps input to a 256-bit (64-hex-character) digest. It does not hide
data, decrypt data, or prove who created data. In this application it is used
for:

- checking the size and digest of each stored shard before using it, and
  generating replacement-shard digests during repair;
- recording a full ciphertext digest for distributed files (and checking the
  digest on the older single-object encrypted path);
- hashing refresh and share tokens before storing them in MongoDB;
- the hash function inside HKDF key derivation; and
- checksumming legacy, unencrypted GridFS uploads.

For distributed files, the current read/recovery path checks the individual
shard digests and then relies on Poly1305 authentication during decryption.
The whole-ciphertext digest is recorded, but is not the integrity check used
by that distributed read path.

A plain SHA-256 digest is not a keyed authentication mechanism. If an attacker
can replace both a shard and its stored digest, the digest comparison alone
cannot establish authenticity. The AEAD tag provides cryptographic
authentication of encrypted content because producing a valid tag requires
the secret file key.

### ChaCha20-Poly1305 vs SHA-256

| Property | ChaCha20-Poly1305 | SHA-256 |
|---|---|---|
| Type | AEAD encryption algorithm | Cryptographic hash function |
| Reversible? | Yes, with the right key and nonce | No |
| Hides plaintext? | Yes | No |
| Integrity signal | Authentication tag verified with secret key | Digest comparison; unkeyed |
| Application uses | Encrypt/decrypt content and metadata | Shard/file checksums, token digests, HKDF |

They complement each other; one is not a substitute for the other.

### 4+1 XOR erasure coding

After encryption, storage splits the ciphertext into 1 MiB blocks. Four data
blocks (`D0`–`D3`) and one parity block (`P`) form each group. The parity block
is the bytewise XOR of the four data blocks:

```text
P = D0 XOR D1 XOR D2 XOR D3
```

If one of the five blocks is unavailable, the service XORs the four available
blocks to reconstruct it. The parity position rotates across provider slots:

```text
group 0: P  D0 D1 D2 D3
group 1: D0 P  D1 D2 D3
group 2: D0 D1 P  D2 D3
... then repeat
```

This adds about 25% shard data overhead and tolerates one missing or
checksum-invalid shard **per group**. Two bad shards in the same group cannot
be reconstructed. This is redundancy, not encryption or a backup strategy.
The last partial group is padded for parity calculations; the stored
ciphertext size identifies the meaningful bytes.

Five GridFS buckets in one MongoDB cluster are useful for development but
share a failure domain. Production resilience requires appropriately
independent provider accounts, endpoints, or regions; configure the five
provider slots for S3-compatible storage and validate their actual failure
domains.

## 4. Data ownership and storage layout

| Data | Owner | Stored where |
|---|---|---|
| Gateway users and refresh-token records | Gateway | MongoDB |
| Legacy file metadata | Gateway | MongoDB collection; actual old file bytes in GridFS bucket `uploads` |
| Distributed file metadata, encrypted metadata, key version, sizes, status | Storage service | MongoDB collection `distributedfiles` |
| Shard records: group, provider slot, object key, size, SHA-256, health | Storage service | MongoDB `Shard` collection |
| Encrypted shard bytes | Storage service | Five configured provider slots |
| Share links: token digest, expiry, usage, optional password hash | Storage service | MongoDB |
| Master encryption keys and internal service token | Deployment environment | Not committed; must not be sent to the browser |

Providers receive encrypted shard bytes and random object keys. Distributed
file names and MIME types are encrypted in MongoDB metadata. Operational
metadata (such as owner id, sizes, status, timestamps, shard positions, and
checksums) is not encrypted by the file-content cipher.

## 5. Public APIs

The browser should call the **gateway**, not the storage server directly.
`VITE_API_URL` is the gateway base URL; frontend calls append `/api/...`.

### Authentication and account management (gateway)

| Method | Route | Purpose |
|---|---|---|
| POST | `/api/auth/register` | Create a password account |
| POST | `/api/auth/login` | Sign in with email/password |
| GET | `/api/auth/google` | Begin Google OAuth redirect |
| GET | `/api/auth/google/callback` | Complete Google OAuth |
| POST | `/api/auth/refresh` | Rotate refresh session and issue access JWT |
| POST | `/api/auth/logout` | Revoke current refresh session |
| POST | `/api/auth/logout-all` | Revoke all active sessions |
| GET | `/api/auth/me` | Return the authenticated user |
| GET | `/api/auth/sessions` | List active sessions |
| DELETE | `/api/auth/sessions/:sessionId` | Revoke one session |

The gateway uses browser cookies for refresh and Bearer access tokens for
protected requests. Cookie security and CORS must be configured for the
deployed frontend origin.

### Files and shares (gateway)

All owner operations below require a valid access token.

| Method | Route | Purpose |
|---|---|---|
| POST | `/api/files/upload` | Stream one multipart `file` upload |
| GET | `/api/files` | List legacy and distributed files |
| GET | `/api/files/:id/download` | Stream a file owned by the caller |
| DELETE | `/api/files/:id` | Delete a file and its share links |
| GET | `/api/files/:id/health` | Report distributed group health |
| POST | `/api/files/:id/shares` | Create a share link |
| GET | `/api/files/:id/shares` | List link status/usage without tokens |
| DELETE | `/api/shares/:shareId` | Revoke a share link |

Public share routes do not need a user access token:

| Method | Route | Purpose |
|---|---|---|
| GET | `/api/share/:token/info` | Read share/file information |
| GET | `/api/share/:token/download` | Download an unpassworded share |
| POST | `/api/share/:token/download` | Download, optionally submitting a password |

The storage service also exposes storage/admin routes for the gateway and
operations. File and share-management routes require both the internal
service token and, for owner actions, the owner's access JWT. Keep
`INTERNAL_SERVICE_TOKEN` and master keys server-side; never put them in
frontend variables.

Health and operations endpoints:

| Service | Method | Route | Access / purpose |
|---|---|---|---|
| Gateway | GET | `/api/health` | Service health response |
| Storage | GET | `/api/health` | Storage service health response |
| Storage | GET | `/api/files/:id/health` | Owner-only file/group health |
| Storage | GET | `/api/admin/providers` | Admin JWT; provider state and shard counts |
| Storage | POST | `/api/admin/providers/:index/fault` | Admin JWT; development fault simulation only |
| Storage | POST | `/api/admin/repair/run` | Admin JWT; execute one repair/reconciliation pass |

## 6. Deployment, configuration, and operations

`render.yaml` declares these service root directories:

| Render service | Root directory | Health endpoint |
|---|---|---|
| `storvex-frontend` | `ufds-frontend` | Static SPA rewrite to `/index.html` |
| `storvexx-backend` | `ufds-backend` | `/api/health` |
| `storvex-storage` | `server` | `/api/health` |

The gateway's `DISTRIBUTED_STORAGE_URL` must be the storage service base URL.
Set the same `INTERNAL_SERVICE_TOKEN` on both backend services and the same
`JWT_ACCESS_SECRET` on both services that verify access JWTs. The frontend's
`VITE_API_URL` points to the gateway. Set Google OAuth callback/origin values
and exact frontend CORS URL to match the deployed domains.

Storage configuration also requires `MONGODB_URI`, `MASTER_KEY_V1` (or
versioned key selected by `CURRENT_KEY_VERSION`), and provider 1–5 settings.
Use separate, real provider failure domains in production; do not treat five
development GridFS buckets as independent cloud providers. Render's checked-in
configuration declares variable names only; supply secret values in the
deployment dashboard.

Useful storage settings include:

| Variable | Purpose |
|---|---|
| `MAX_FILE_SIZE_MB` | Maximum accepted upload size |
| `MAX_USER_STORAGE_MB` | Per-user storage quota |
| `UNIT_SIZE_BYTES` | Plaintext encryption unit size (default 1 MiB) |
| `SHARD_SIZE_BYTES` | Ciphertext block size for erasure coding (default 1 MiB) |
| `UPLOAD_MIN_SHARDS_PER_GROUP` | Minimum verified provider writes per group (default 5) |
| `VERIFY_READBACK` | Read shards back after write for verification |
| `PROVIDER_N_TYPE` | Provider adapter (`gridfs` or `s3`) for slot 1–5 |
| `ENABLE_FAULT_INJECTION` | Development-only provider fault simulation |

Storage starts a repair/reconciliation worker after startup and runs a pass
every minute. It attempts to rebuild missing/corrupt shards when four valid
siblings are available and marks stale pending uploads failed. Monitor provider
health and per-file group health; repair cannot recover a group with two
unavailable shards.

For local development, run the storage server and gateway on distinct ports
(the server defaults to 5000, so configure one service to use another port,
such as 5001). Point the gateway's `DISTRIBUTED_STORAGE_URL` at storage and
configure matching internal and JWT secrets in both environments. Run the SPA
from `ufds-frontend/` with its API URL pointing at the gateway. The root
`README.md` contains the standalone setup and existing endpoint details.

## 7. Security boundaries and limitations

- **TLS:** Use HTTPS between the browser, gateway, and storage in production.
  The internal token supplements service-to-service authentication; it does
  not replace TLS.
- **Internal credential:** Use a high-entropy `INTERNAL_SERVICE_TOKEN` of at
  least 32 bytes. Only the gateway and storage service need it.
- **Access control:** The gateway checks the user session and passes the owner
  JWT; storage independently checks the service credential and owner JWT for
  private storage endpoints. The gateway checks ownership itself for legacy
  files.
- **Refresh cookies:** Keep refresh cookies HttpOnly, Secure in production,
  and scoped to the auth path. Configure allowed origins precisely.
- **Key management:** Back up master keys securely, restrict environment
  access, and keep historical versions available for decryption. Losing a
  master key makes corresponding encrypted files unreadable.
- **Legacy data:** Existing gateway GridFS files use the older unencrypted
  path. Their SHA-256 digest helps detect accidental change when compared to
  a trusted digest, but does not encrypt or authenticate plaintext.
- **Provider topology:** Erasure coding protects against a single shard loss
  per group, not simultaneous loss of two shards in one group, compromised
  credentials, key loss, or common-mode provider failures.
- **Zero knowledge:** This design is not end-to-end/zero-knowledge
  encryption; the storage service has the keys required to decrypt.
- **Logging:** Avoid logging credentials, access/refresh tokens, share tokens,
  plaintext file contents, or master keys.

## 8. Validation and tests

Run tests in the relevant service directory:

```powershell
cd server
npm test
npm run verify:system
```

The storage tests cover encryption units, erasure coding, startup
configuration, and distributed gateway flows. `verify:system` runs the
resource/provider verification harness. Gateway tests are available from
`ufds-backend/` using `npm test`; the frontend offers build/lint checks via
its package scripts. Test behavior can depend on required environment values
and available test dependencies.

## 9. Glossary

- **AEAD:** Encryption that also authenticates ciphertext and associated
  context.
- **Access JWT:** Short-lived signed token used on protected API requests.
- **Gateway:** The public backend API in `ufds-backend/`.
- **HKDF:** Key derivation function that derives context-specific keys from a
  master key and salt.
- **Parity shard:** XOR redundancy data used to rebuild one missing shard.
- **Provider slot:** One of five storage positions used by the 4+1 layout.
- **Refresh token:** Longer-lived random token held in an HttpOnly cookie and
  rotated by the gateway.
- **Shard:** One data or parity block placed in a provider slot.
- **Storage service:** The encrypted storage API in `server/`.
