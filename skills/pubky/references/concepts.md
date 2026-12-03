# Pubky protocol concepts

> **CANONICAL.** This file is the single source of truth for identity, `pubky://` addressing, PKARR, the
> homeserver model, and the write/read split. `pubky-mobile`, `pubky-infra`, and the other `pubky` references
> **link** to a section here. Do not restate it elsewhere.

Pubky gives each public key its own backend, built from PKARR (signed DNS records on the Mainline DHT) plus ordinary HTTP.
Resolution always starts from the key:

```
Ed25519 public key (the identity)
  -> PKARR record `_pubky` on the Mainline DHT (signed by the user)
    -> points at the user's homeserver (chosen by the user, changeable)
      -> stores the user's files under /pub
         (/priv exists but is ALPHA: not for production, not encrypted from the operator)
        -> read/written by apps through an SDK; aggregated reads go through indexers (Nexus)
```

## Versions and sources

- **Current release: 0.18.0** (2026-11-09) for Rust [`pubky`](https://docs.rs/pubky/0.18.0/pubky/), JS/WASM
  [`@synonymdev/pubky`](https://www.npmjs.com/package/@synonymdev/pubky), and the homeserver. As of 2026-12-01 nothing newer is
  published on GitHub, npm, or crates.io; commits on `main` after the tag are **unreleased**
  ([Stability](#stability-and-known-limits)). Releases since 0.16.2: **0.17.1** (2026-10-26) and **0.18.0**. There is
  **no 0.17.0** release (a `chore: v0.17.0` commit exists; the published version is 0.17.1). React Native and UniFFI are covered
  by the `pubky-mobile` skill.
- **Pin exact versions** and check signatures against docs.rs or the JS README for that version. Minor releases break
  APIs. v0.17.1 rejects `HEAD` on token and SSE endpoints and takes the client IP from the TCP peer or PROXY protocol.
  v0.18.0 makes storage paths plain names ([Path rules](#path-rules)) and accepts only numeric event cursors
  ([Event streams](#event-streams)). See the [release notes](https://github.com/pubky/pubky-homeserver/releases).
- **Link homeserver docs at the `v0.18.0` tag, not `main`.** Several docs on `main` already describe unreleased behaviour
  (child grants, private-stream expiry).
- **KB docs are flat:** `https://pubky.org/<page>/`, for example [security-model](https://pubky.org/security-model/)
  and [pkarr](https://pubky.org/pkarr/). Old `explore/...` paths only redirect to the flat pages, and the homeserver root README
  still links some of them; link the flat URL.
- **KB snippets:** the KB CI type-checks its one remaining snippet file,
  [`snippets/js/src/developer-guide.ts`](https://github.com/pubky/pubky-knowledge-base-v2/blob/9b6ee9de312d4c47efc350af37a95195964817e4/snippets/js/src/developer-guide.ts),
  against `@synonymdev/pubky` pinned to exactly **0.18.0** (since 2026-11-19). The KB deleted its other snippet files on
  2026-10-02. Snippets adapted from the deleted `troubleshooting.ts` link to the **permalink**
  [`bb7232d`](https://github.com/pubky/pubky-knowledge-base-v2/tree/bb7232d5e8ebebc61c55945bedc87d83d2d6bc26/snippets/js/src)
  (their `blob/main` URLs return 404); they were only ever CI-checked at **0.14.0**. Rust KB snippets exist only at that
  permalink (`pubky =0.14.0`).
- **Snippet verification:** unless a caption says otherwise, every snippet below was **executed against a local testnet on
  0.18.0** (`pubky =0.18.0` / `@synonymdev/pubky` 0.18.0). Rust snippets are clippy-clean (`-D warnings`) and JS snippets pass
  `tsc --noEmit`. Captions note where a snippet also ran on, or fails on, the older 0.12.0 pin.

## Identity: the Ed25519 keypair

An identity **is** an Ed25519 keypair. Its z-base-32 public key is the permanent identity (a "pubky"). There are no
accounts, no passwords, and no server-side recovery.

- **Whoever holds the private key is the identity.** Lose every copy and the identity is gone. A leaked key is a permanent
  compromise: changing homeservers or revoking app sessions does **not** make it safe again
  ([KB key custody](https://pubky.org/security-model/#key-custody)).
- **Apps should not hold user keys.** Get access through an authenticator (Pubky Ring), which issues a **grant** for the access
  the user approves. The app never receives the private key. See [`auth.md`](auth.md).
  - `signer.signin()` on a raw keypair creates a **root session** (`/:rw`, no encryption keys) with account-level privileges.
    Only key managers and trusted first-party account tools should do that.
  - **Signup is not the app's job in real flows.** Assume the user already has an account; send them to separate onboarding if not.
- **JS `Keypair`:** `Keypair.random()`, `Keypair.fromSecret(Uint8Array(32))`, `keypair.secret()` (the raw 32-byte secret; never
  log, transmit, or store it unencrypted), `keypair.publicKey` (a getter), `keypair.createRecoveryFile(passphrase)` (returns a
  `Uint8Array`), and `Keypair.fromRecoveryFile(bytes, passphrase)`.
  - **Gotcha:** `fromSecret` with the wrong length throws a **plain string** (`"Expected secret to be 32 bytes, got N"`), not a
    `PubkyError`. Don't branch on `error.name`.

Generate a key and write a passphrase-encrypted recovery file:

```rust
use anyhow::Result;
use clap::Parser;
use pubky_common::crypto::Keypair;
use pubky_common::recovery_file::create_recovery_file;
use std::path::PathBuf;

#[derive(Parser, Debug)]
#[command(
    version,
    about = "Generate a keypair and save a passphrase-encrypted recovery file"
)]
struct Cli {
    /// Path to write the recovery file
    #[arg(short, long, default_value = "recovery.key")]
    output: PathBuf,
}

fn main() -> Result<()> {
    let cli = Cli::parse();

    // 1) Generate a fresh keypair
    let keypair = Keypair::random();
    println!("Generated new keypair");
    println!("Public key: {}", keypair.public_key());

    // 2) Encrypt and save the recovery file
    println!("Enter a passphrase to encrypt the recovery file:");
    let passphrase = rpassword::read_password()?;

    println!("Confirm passphrase:");
    let confirm = rpassword::read_password()?;

    if passphrase != confirm {
        anyhow::bail!("Passphrases do not match");
    }

    if passphrase.is_empty() {
        println!("Warning: You entered an empty passphrase. This is not recommended for a production environment.");
    }

    let recovery_bytes = create_recovery_file(&keypair, &passphrase);
    std::fs::write(&cli.output, &recovery_bytes)?;
    println!("Recovery file written to {}", cli.output.display());

    Ok(())
}
```

<sub>Source: [`examples/rust/keygen.rs`](https://github.com/pubky/pubky-homeserver/blob/v0.18.0/examples/rust/keygen.rs), byte-identical at v0.18.0 and unchanged since v0.12.0. Clippy-clean on `pubky-common =0.18.0` and executed under a pseudo-TTY. The file it wrote round-tripped through `decrypt_recovery_file` to the same public key, and a wrong passphrase errored. It also compiles on 0.12.0. Dependencies: `anyhow`, `clap` (derive), `pubky-common`, `rpassword = "7"`. To skip the direct `pubky-common` dependency, use the re-exports `pubky::Keypair` and `pubky::recovery_file`. `rpassword::read_password` needs a TTY: piped stdin fails with `Device not configured (os error 6)`.</sub>

> **Recovery-file caveat (from reading the code, not stated upstream).** The format is the spec line `pubky.org/recovery`
> (decrypt also accepts the legacy `pkarr.org/recovery`), a newline, then the encrypted 32-byte secret. Encryption is
> `pubky_common::crypto::encrypt` (XSalsa20Poly1305, random nonce). The key comes from `Argon2::default()` (argon2id) with a
> **fixed salt `"recovery"`**. With no per-file salt, the passphrase is the only protection. Fix two flaws when you adapt the example:
> - It accepts an empty passphrase with only a warning. **Reject empty or weak passphrases.**
> - `std::fs::write` uses default permissions (observed `-rw-r--r--`), so any local user can copy the file and brute-force the
>   passphrase offline. **Create it owner-only:** `OpenOptions::new().write(true).create_new(true)` plus
>   `std::os::unix::fs::OpenOptionsExt::mode(0o600)`. `mode` applies only when the file is created, so an existing 0644 file
>   keeps its permissions unless you use `create_new` or call `set_permissions`.
>
> Never publish or share recovery files.
> Source: [`recovery_file.rs`](https://github.com/pubky/pubky-homeserver/blob/v0.18.0/pubky-common/src/recovery_file.rs).

**Sign up once, then sign in.** Rust `PubkySigner` methods ([docs.rs](https://docs.rs/pubky/0.18.0/pubky/struct.PubkySigner.html)):

| Method | Returns | PKDNS side effect |
| :-- | :-- | :-- |
| `signup(&self, homeserver: &PublicKey, signup_token: Option<&str>)` | `Result<()>` (**no session**) | Force-publishes `_pubky` pointing at `homeserver` |
| `signin(&self, client_id: ClientId)` | `Result<PubkySession>` | Background `publish_homeserver_if_stale(None)` |
| `signin_blocking(&self, client_id: ClientId)` | `Result<PubkySession>` | Awaits that if-stale publish. Use it when others must find the user right away. |

`signup_cookie`, `signin_cookie`, and `signin_cookie_blocking` are `#[deprecated]`.

Sign up on a testnet, sign in, then write and read one file:

```js
const pubky = Pubky.testnet();

const keypair = Keypair.random();
const signer = pubky.signer(keypair);
console.log("Your pubky:", signer.publicKey.toString());

const homeserver = PublicKey.from(
  "pubky8pinxxgqs41n4aididenw5apqp1urfmzdztr8jt4abrkdn435ewo",
);

await signer.signup(homeserver, null);

const session = await signer.signin("myapp.example");

const path = "/pub/hello-world/data.json";
await session.storage.putJson(path, { message: "Hello Pubkyverse!" });

const data = await session.storage.getJson(path);
```

<sub>Source (KB CI type-checked, 0.18.0): [`snippets/js/src/developer-guide.ts#L17-L44`](https://github.com/pubky/pubky-knowledge-base-v2/blob/9b6ee9de312d4c47efc350af37a95195964817e4/snippets/js/src/developer-guide.ts#L17-L44), with the region markers and DOM rendering removed. Executed against a local testnet on 0.18.0 and 0.12.0, with imports added; the read-back was asserted equal to the write. **Adapted:** upstream logs `signer.publicKey.z32()` as "Your pubky", but anything a person reads must use `toString()` (`pubky<z32>`); see [Public-key string formats](#public-key-string-formats). The testnet homeserver key is always `8pinxxgqs41n4aididenw5apqp1urfmzdztr8jt4abrkdn435ewo`. On first signup, a console **404** for `http://localhost:15411/<user-key>` is expected: the SDK checks for an existing PKARR record before publishing one. Testnet setup: [`testing-and-testnet.md`](testing-and-testnet.md).</sub>

### Public-key string formats

A `PublicKey` has two string forms. **Don't mix them up.**

| Call (Rust / JS) | Returns | Use for |
| :-- | :-- | :-- |
| `Display` / `.to_string()` · `publicKey.toString()` | `pubky<z32>` | UI, logs, human-facing IDs, addressed paths (`pubky<z32>/pub/...`) |
| `.z32()` · `publicKey.z32()` | raw z-base-32 (**52 characters**) | Hostnames (`_pubky.<z32>`), `/storage/<z32>/...` segments, the legacy `pubky-host` header, query params, serde/JSON, DB keys, cache keys |

- **Gotcha:** JS `PublicKey.from(value)` accepts raw z32 or `pubky<z32>` and strips the `pubky` prefix. It **throws** `InvalidInput`
  ("pubky:// is not supported") for `pubky://…` input, so strip the scheme and path first.
- **Gotcha:** the `/storage/{user_z32}` segment must match `^[ybndrfg8ejkmcpqxot1uwisza345h769]{52}$`, so a `pubky`-prefixed key there
  is rejected. A `pubky<z32>` value in a hostname, header, or DB key likewise won't resolve or match.

## Addressing and the /pub tree

A resource is a public key plus an **absolute path**. SDK storage APIs take these shapes:

| Form | Example | Pass it to |
| :-- | :-- | :-- |
| Absolute path | `/pub/my-app/file.json` | **Session storage** (the signed-in user's own data) |
| Address (preferred) | `pubky<z32>/pub/my-app/file.json` | **Public storage** (anyone's public data) |
| URL | `pubky://<z32>/pub/my-app/file.json` | **Public storage** (also accepted) |

JS types: `` Path = `/pub/${string}` | `/priv/${string}` `` for session storage (`/priv` is **alpha**), and
`` Address = `pubky${string}/pub/${string}` | `pubky://${string}/pub/${string}` `` for public storage, which is **always `/pub`**.
`"data.json"` and `"/myapp/data.json"` are type errors.

### Own data vs. another user's data

| You want to… | Rust | JS | Auth |
| :-- | :-- | :-- | :-- |
| Read or write **your own** data | `session.storage()` + path | `session.storage` + path | Session with a matching capability |
| Read **anyone's** public data | `pubky.public_storage()` + address | `pubky.publicStorage` + address | None |

```rust
use pubky::{ClientId, Keypair, Pubky};

let pubky = Pubky::new()?;
let session = pubky
    .signer(keypair)
    .signin(ClientId::new("my-cool-app").unwrap())
    .await?;

let storage = session.storage();
storage.put("/pub/my-cool-app/data.txt", "hi").await?;
let text = storage.get("/pub/my-cool-app/data.txt").await?.text().await?;
```

```rust
use pubky::{Pubky, PublicKey};

let pubky = Pubky::new()?;
let public = pubky.public_storage();

let file = public
    .get(format!("{user_id}/pub/example.com/file.bin"))
    .await?
    .bytes()
    .await?;

let entries = public
    .list(format!("{user_id}/pub/example.com/"))?
    .limit(10)
    .send()
    .await?;
for entry in entries {
    println!("{}", entry.to_pubky_url());
}
```

<sub>Source: [`pubky-sdk/README.md`](https://github.com/pubky/pubky-homeserver/blob/v0.18.0/pubky-sdk/README.md#storage-api-session--public), two separate `no_run` doctests. `keypair: Keypair` and `user_id: PublicKey` are doctest parameters. Both were executed on 0.18.0 against a local testnet, with `Pubky::testnet()` in place of `Pubky::new()` and a previously signed-up user. `format!("{user_id}")` uses `Display` (`pubky<z32>`), which is the accepted addressed form. The `PublicKey` import is unused in the snippet body, so a standalone copy warns. Since 0.18.0, `entry.to_pubky_url()` prints **plain** (not percent-encoded) names; see [Path rules](#path-rules).</sub>

```js
import { Pubky } from "@synonymdev/pubky";

const pubky = a.testnet ? Pubky.testnet() : new Pubky();

// PublicStorage reads from addressed `pubky<pk>/<abs-path>` or `pubky://<pk>/<abs-path>` values
const exists = await pubky.publicStorage.exists(resource);
const stats = await pubky.publicStorage.stats(resource);
const bytes = await pubky.publicStorage.getText(resource);
```

<sub>Source: [`examples/javascript/3-storage.mjs`](https://github.com/pubky/pubky-homeserver/blob/v0.18.0/examples/javascript/3-storage.mjs). Executed against a local testnet on 0.18.0 and 0.12.0, in both address forms. `a` holds the parsed CLI args. In TypeScript, `resource` must be typed `Address`: a plain `string` from `toString()` fails with TS2322. `getText` returns a string despite the variable name `bytes`; use `getBytes` for bytes.</sub>

JS storage gotchas at 0.18.0 (method list: [JS README](https://github.com/pubky/pubky-homeserver/blob/v0.18.0/pubky-sdk/bindings/js/pkg/README.md#storage) and [`sdk-js.md`](sdk-js.md#storage-operations)):
- `stats` returns a `ResourceStats` with **camelCase, optional** fields, or **`undefined`** when the entry is missing
  ([`stats.rs`](https://github.com/pubky/pubky-homeserver/blob/v0.18.0/pubky-sdk/bindings/js/src/actors/storage/stats.rs)). The JS
  README comment showing snake_case fields and `null` is stale.
- A `list` address **must end with `/`**.
- Prefer `SessionStorage.putBlob(path, Blob | File)` (0.17.1+) for files and large payloads: it uploads without copying the
  contents into WASM memory.

### Path rules

Paths are validated by [`StoragePath`](https://github.com/pubky/pubky-homeserver/blob/v0.18.0/pubky-common/src/storage_path.rs):

- **Absolute.** At most **255 bytes** per segment and **972 bytes** in total, measured as decoded UTF-8 (room for the 52-byte
  tenant key in a 1024-byte object key).
- **A path is the file's plain name (SDK 0.18.0+, breaking, #797).** Write `/pub/app/My File.txt`, not `/pub/app/My%20File.txt`. The SDK
  percent-encodes only when it builds the HTTP URL. Rust `ResourcePath::as_str()`, `Display`, and `to_pubky_url()`, and JS
  `resource.path`, `toPubkyUrl()`, `list()` entries, and `event.resource.path` all return plain names.
- **Listings and event lines carry the stored name unencoded on every homeserver version.** The server has always formatted them as
  `pubky://<user><stored name>`; the OpenAPI documents this since 0.18.0. What changed in 0.18.0 is the SDK. Pass a listed value back
  unchanged as a listing cursor.
- `%` is literal, so URL-decode **before** you construct a path.
- **Migration gotcha:** SDK v0.6 to v0.17 stored names that HTTP encoding escapes in encoded form, so `pub/my file.txt` was stored as
  `pub/my%20file.txt`, and is **not renamed**. From SDK 0.18, read such files at the stored name, `pub/my%20file.txt`.
- **Rejected:** control characters, backslashes, trailing Unicode whitespace, and `..` that climbs above the root (`TraversalAboveRoot`).
- **Scope coverage (`covers_path`, 0.16.0+):** a directory scope covers itself and its descendants; a file scope covers only itself.
  `/pub/app/` covers `/pub/app/file` but **not** `/pub/app` and **not** `/pub/app-evil/file`. Always end directory scopes with `/`.
- **A path can't be both a file and a folder.** If `/pub/app/foo` exists, writing `/pub/app/foo/bar.json` returns **409**. If anything
  exists under `/pub/app/foo/`, writing `/pub/app/foo` returns **409**.
- **`PUT` or `DELETE` on a path ending in `/` returns 400** ("Target path must be a file"). A `GET` on a path ending in `/` is a LIST.

### Scopes and data layout

- By convention, the first segment under `/pub` is a **scope**: an app domain (`pubky.app`, `mapky.app`, `bitkit.to`) or a protocol
  (`paykit`). One app may use several. Mapky writes `/pub/mapky.app/*` and reuses `/pub/pubky.app/*` for profiles. Bitkit writes
  `/pub/bitkit.to/*` and uses `/pub/paykit/*`.
- For new app data, use a domain-like folder such as `/pub/my-new-app/`. The `pubky.app` schema is in [`app-specs.md`](app-specs.md).
- **Store each independently edited record in its own file**, for example `/pub/myapp/posts/001.json` and `002.json`. A write replaces
  the whole file, so this keeps updates small, lets you load records on demand via LIST, and reduces write conflicts. Keep fields in
  one file when they are read and updated as a unit.
- **In directory names you will list with `shallow`, use no regex metacharacter other than `.`** (avoid `+ * ? $ | ( ) [`) while
  released homeservers carry the LIST bug in [the homeserver model](#the-homeserver-model).

> The `/pub` layout is **not stabilized**. These scope conventions describe current practice only.

### Storage roots and access

| Root | Read | Write (`PUT`/`DELETE`) |
| :-- | :-- | :-- |
| `/pub/` | Public | A session for **this owner** with write capability |
| `/priv/` (**ALPHA**) | A session for this owner with read capability | A session for this owner with write capability |
| Anything else | **Forbidden** ("Reading from directories other than … is forbidden") | **403** "Writing to directories other than '/pub/' and '/priv/' is forbidden" |

> **`/priv` is alpha: not for production, not encrypted from the operator.** It shipped in homeserver v0.10.0 and is
> **access control only**: operators and the admin API can read and write all tenant data, including `/priv`. For
> confidentiality, encrypt client-side and manage the keys yourself. `/priv` does not provide sharing with other identities,
> and choosing `/priv` does not retract copies already published under `/pub`. See the guardrail in
> [`shipped-vs-planned.md`](shipped-vs-planned.md), the upstream
> [`PRIVATE_STORAGE.md`](https://github.com/pubky/pubky-homeserver/blob/v0.18.0/docs/PRIVATE_STORAGE.md), and
> [KB private storage](https://pubky.org/private-storage/).

**HTTP caching of `/priv` (0.18.0+):**
- **Successful private file reads** (`GET`/`HEAD` returning 200 or 304) carry `Cache-Control: private, no-cache`: a browser may keep the
  body but must revalidate it with the ETag.
- **Every other private response** (errors, directory listings, `/events-stream`) is `no-store`. Shared caches never store either kind.
- **`Vary`:** `/storage/{user_z32}/priv/...` varies on `Authorization` and `Cookie`. The deprecated `/priv/...` route and `/events-stream`
  also vary on `pubky-host`. Public `/storage/{user_z32}/pub/...` responses do not vary on `pubky-host`.
- **Gotcha:** private file bodies **stay in the browser's disk cache after sign-out**, because the server sends no `Clear-Site-Data`
  by design. On shared machines, request private files with Fetch `cache: 'no-store'`, or clear the browser cache.
- Source: [homeserver README, caching and proxies](https://github.com/pubky/pubky-homeserver/blob/v0.18.0/pubky-homeserver/README.md#caching-and-proxies).

## PKARR resolution

PKARR associates a public key with **signed discovery records** distributed through the Mainline DHT. Posts and profiles stay on
the homeserver, never in the DHT. A record's signature proves **who authorized the discovery record**; it does **not** authenticate
the files that host serves. Upstream: [KB pkarr](https://pubky.org/pkarr/) and
[pkarr introduction](https://github.com/pubky/pkarr/blob/main/docs/introduction.md#the-trade-offs).

- **SignedPacket layout:** `public-key(32) + signature(64) + timestamp(8, big-endian µs) + compressed DNS packet (≤1000)`, at most
  **1104 bytes**. The signature is Ed25519 over the bencoded seq/timestamp and the DNS packet (BEP44). Clients accept a packet only
  when its timestamp is newer than the cached one, its signature is valid, and its DNS packet parses. See the
  [design doc](https://github.com/pubky/pkarr/blob/main/design/base.md).
- **PKDNS is a separate DNS server** for public-key domains (the 52-character z32 key; subdomains are supported). It serves only
  `A`, `AAAA`, `TXT`, `CNAME`, and `MX` records. That limit is the PKDNS server's, **not** the SDK's: the SDK resolves the
  HTTPS/SVCB `_pubky` records itself. See [KB pkdns](https://pubky.org/pkdns/).

> **Operational limits that change your code**
> - **Records are ephemeral.** DHT nodes drop unrefreshed records after a few hours, so republish them (see
>   [Republishing](#republishing)). PKARR is discovery, **not storage**: never put app data in it.
> - **Lookups are slow and cached.** An uncached DHT traversal can take several seconds, and client, relay, and DHT caches can
>   delay hosting changes. **Cache resolved homeservers** and invalidate them deliberately.
> - **Browsers cannot open UDP sockets, so they must use HTTP relays.** The defaults are `https://pkarr.pubky.app` and
>   `https://pkarr.pubky.org`. Relays also help native services with limited DHT reachability. These PKARR relays are separate
>   from the HTTP Relay used in auth.
> - **Cloud reachability varies.** Direct DHT access has shown low reachability on some AWS and GCP deployments, with no single
>   established cause. A relay helps only if the relay itself has working DHT connectivity, and relay clients can still time out on
>   uncached lookups ([pkarr#240](https://github.com/pubky/pkarr/issues/240)). See
>   [KB mainline-dht](https://pubky.org/mainline-dht/#cloud-network-reachability).
> - **Timeouts (0.15.0+):** DHT and relay timeouts are configured separately. DHT peer requests default to **2 s**, relay HTTP requests to **5 s**.
> - DNS TTLs guide caching, not DHT retention. The PKARR churn study's republish schedules are experimental, not guaranteed
>   retention periods or SDK defaults.

### Finding a homeserver

Finding a user's homeserver takes two records. The SDK publishes the user record, the homeserver publishes its own, and the
SDK resolves the alias for you:

| Packet | Signed and published by | Content (all TTL 3600) |
| :-- | :-- | :-- |
| User, name `_pubky` | User key, via the SDK | `HTTPS` record `SVCB(0, <homeserver z32>)`: an alias to the homeserver key. The SDK **preserves** the user's other (non-`_pubky`) records when it rebuilds the packet. |
| Homeserver, at root | Homeserver key, via its key republisher (hourly) | `HTTPS`/SVCB priority 1 with the PubkyTLS port; an optional priority-10 SVCB targeting the ICANN domain (with an HTTP port param only when the domain is `localhost`); an `A` record for the public IP. |

```rust
use pubky::{Pubky, PublicKey, Keypair};

let pubky = Pubky::new()?;

// read-only homeserver resolver
let host: Option<PublicKey> = pubky.get_homeserver_of(&other).await?;

// publish with your key
let signer = pubky.signer(Keypair::random());
signer.pkdns().publish_homeserver_if_stale(None).await?;
// or force republish (e.g. homeserver migration)
signer.pkdns().publish_homeserver_force(Some(&new_homeserver_id)).await?;
// resolve your own homeserver
signer.pkdns().get_homeserver().await?;
```

<sub>Source: [`pubky-sdk/README.md`](https://github.com/pubky/pubky-homeserver/blob/v0.18.0/pubky-sdk/README.md#pkdns-pkarr) (`no_run`; `other` and `new_homeserver_id` are doctest parameters). Executed on 0.18.0 against a local testnet with `Pubky::testnet()`. `get_homeserver_of(&other)` resolved to the testnet homeserver. On the fresh key, `publish_homeserver_if_stale(None)` was a silent no-op. After the force publish, `get_homeserver()` resolved to the testnet homeserver. API reference: [docs.rs `Pkdns`](https://docs.rs/pubky/0.18.0/pubky/struct.Pkdns.html).</sub>

- **Rust `get_homeserver_of(&PublicKey) -> Result<Option<PublicKey>>`** (and `get_homeserver()` for your own key) uses `CacheFirst`.
  `Ok(None)` means no record or no `_pubky` target. Errors: `Pkarr` (resolution failed) and `PkarrError::InvalidRecord` (the existing
  target is malformed). Publishing without a keypair returns `Authentication`.
- **Publishing with `None` and no existing host does nothing.** Both `publish_homeserver_force(None)` and
  `publish_homeserver_if_stale(None)` log that no existing host was found, skip the publish, and return `Ok(())`.
  Pass an explicit homeserver, or run `signup` first.
- **Staleness:** `DEFAULT_STALE_AFTER` is **1 hour**. `set_stale_after` is a builder-style `#[must_use] const fn`, not a setter, so assign
  the result: `let pkdns = pkdns.set_stale_after(d);`.
- **JS:** `pubky.getHomeserverOf(user: PublicKey): Promise<PublicKey | undefined>` returns `undefined` when no record resolves and
  **throws** if PKARR fails or the `_pubky` target is malformed. For your own key: `signer.pkdns.getHomeserver()`,
  `publishHomeserverForce(overrideHost?)`, and `publishHomeserverIfStale(overrideHost?)`.

A homeserver-lookup cache that keys by z32, expires entries, and never hands out a cached handle:

```ts
const HOMESERVER_TTL_MS = 60 * 60 * 1000; // match the SDK's 1 h staleness window
const homeserverCache = new Map<string, { z32: string; expires: number }>();

async function getCachedHomeserver(
  pubky: Pubky,
  userPublicKey: string,
): Promise<PublicKey | undefined> {
  const user = PublicKey.from(userPublicKey);
  const key = user.z32();
  const hit = homeserverCache.get(key);
  if (hit && hit.expires > Date.now()) return PublicKey.from(hit.z32);

  const homeserver = await pubky.getHomeserverOf(user);
  if (!homeserver) {
    homeserverCache.delete(key);
    return undefined;
  }
  homeserverCache.set(key, {
    z32: homeserver.z32(),
    expires: Date.now() + HOMESERVER_TTL_MS,
  });
  return homeserver;
}

// Call on request failure or after a known migration.
function invalidateHomeserver(userPublicKey: string): void {
  homeserverCache.delete(PublicKey.from(userPublicKey).z32());
}
```

<sub>Adapted from the KB snippet (CI type-checked, 0.14.0) [`troubleshooting.ts#L112-L131`](https://github.com/pubky/pubky-knowledge-base-v2/blob/bb7232d5e8ebebc61c55945bedc87d83d2d6bc26/snippets/js/src/troubleshooting.ts#L112-L131) (permalink; the file has since been deleted). Executed on 0.18.0 against a local testnet: cache miss, a hit via the other string form (`<z32>` and `pubky<z32>` share one entry), invalidation, TTL expiry, and an unknown user returning `undefined`. **Version gotcha:** on SDK 0.12.0, `getHomeserverOf` for an unpublished key **throws** a `PkarrError` ("resolve query received no responses") instead of returning `undefined`, so the `if (!homeserver)` branch works as written only on newer SDKs. Upstream keys the cache by the raw input string (so `<z32>` and `pubky<z32>` become two entries) and never expires entries (so after a [migration](#trust-model-and-credible-exit) they keep pointing at the old homeserver). This version stores the z32 string and builds a fresh `PublicKey` per hit, because some JS calls consume their `PublicKey` argument (see [Republishing](#republishing)).</sub>

Route PKARR through specific relays (browsers require relays):

```ts
const client = new Client({
  pkarr: {
    relays: ["https://pkarr.pubky.org"],
  },
});

const pubky = Pubky.withClient(client);
```

<sub>Source (KB CI type-checked, 0.18.0): [`developer-guide.ts#L68-L74`](https://github.com/pubky/pubky-knowledge-base-v2/blob/9b6ee9de312d4c47efc350af37a95195964817e4/snippets/js/src/developer-guide.ts#L68-L74); imports are `Client` and `Pubky` from `@synonymdev/pubky`. Type-checks and the constructors run on 0.18.0 and 0.12.0; it makes no network call and was not run against the mainnet relays. **Gotcha:** `pkarr.relays` **replaces** the default relays rather than appending to them, so list every relay you want. Config options (including `requestTimeout` for the relay HTTP timeout): [`sdk-js.md`](sdk-js.md#wasm-needs-pkarr-relays).</sub>

### Republishing

**JS `pkdns.publishHomeserverForce` and `publishHomeserverIfStale` consume a `PublicKey` argument** by moving it into WASM. After the
call, that JS object is a null handle, and reusing it fails in two different ways (observed on 0.18.0):
- Calling a method on it (for example `z32()`) throws `null pointer passed to rust`.
- **Passing it to `publish*` again does not throw.** The null handle is read as no argument, so an intended explicit-host (migration)
  publish **silently** becomes a reuse-the-existing-host publish.

Build a fresh `PublicKey` for every explicit call.

**Pass an explicit host only for the initial or migration publish.** An explicit host on a periodic `IfStale` tick re-asserts that
host whenever the record is over 1 h old, so a long-running process silently reverts a migration the user made from another
device. For periodic refresh, call `publishHomeserverIfStale()` with **no argument**: it reuses the host already in the record, as the
SDK's own post-signin publish does.

```ts
// Initial or migration publish: explicit host. publish* consumes its
// PublicKey argument, so pass a freshly built one.
await signer.pkdns.publishHomeserverForce(PublicKey.from(homeserverPk.z32()));

// Periodic refresh: NO host. IfStale reuses the host already in the record,
// so this loop never reverts a migration made elsewhere.
setInterval(
  async () => {
    try {
      await signer.pkdns.publishHomeserverIfStale();
    } catch (error) {
      console.error("PKDNS republish failed", error);
    }
  },
  60 * 60 * 1000,
); // Hourly; IfStale publishes only once the 1 h staleness window has passed
```

<sub>Adapted from [`troubleshooting.ts#L17-L33`](https://github.com/pubky/pubky-knowledge-base-v2/blob/bb7232d5e8ebebc61c55945bedc87d83d2d6bc26/snippets/js/src/troubleshooting.ts#L17-L33) (KB, 0.14.0, permalink). Upstream passes the same `homeserverPk` on every call, so every call after the first silently degrades to the no-argument form; it also uses a 2 h interval with no error handling. `signer` and `homeserverPk` are declared elsewhere. Executed on 0.18.0 and 0.12.0 against a local testnet, with `setInterval` shimmed to fire once. The force publish with a fresh `PublicKey` and the no-argument `publishHomeserverIfStale()` both succeeded, `homeserverPk` stayed usable, and `getHomeserverOf` then resolved to the homeserver.</sub>

**Who republishes user records.** By default the homeserver republishes its users' keys every **4 h**
(`[pkdns] user_keys_republisher_interval = 14400`), over the DHT plus the relays in
`dht_relay_nodes = ["https://pkarr.pubky.app", "https://pkarr.pubky.org"]`. It republishes a packet only when that packet's `_pubky`
target is the homeserver itself; users who point elsewhere are skipped, and their data is not removed. Publishing directly from cache
is disabled. 4 h is slower than both the 1 h SDK staleness default and the "few hours" retention (the KB suggests about hourly for
active keys), so don't rely on server-side refresh alone. Operating a homeserver:
[`pubky-infra`](../../pubky-infra/SKILL.md) and
[`REPUBLISHING.md`](https://github.com/pubky/pubky-homeserver/blob/v0.18.0/docs/REPUBLISHING.md).

## The homeserver model

A **homeserver** stores and serves user data, with one tenant per public key. Users choose their homeserver and can move at any time.
It provides public-key signup and signin, third-party app authorization, WebDAV-like file storage (`PUT`/`GET`/`DELETE` plus listing),
PKARR/PKDNS publishing, event streams, storage locking, and admin and metrics endpoints for operators. It serves files while the
user's device is offline. It does **not** decide feeds or ranking; apps and indexers do. Upstream:
[homeserver README](https://github.com/pubky/pubky-homeserver/blob/v0.18.0/README.md#what-is-a-homeserver) and
[KB homeserver](https://pubky.org/homeserver/).

- **Default listen sockets (unchanged at v0.18.0):** PubkyTLS `127.0.0.1:6287`, ICANN HTTP `127.0.0.1:6286` (clear-text; the browser and
  localhost fallback), admin `127.0.0.1:6288` (enabled), and metrics `127.0.0.1:6289` (disabled). The testnet runs a PKARR relay on
  **15411** and an HTTP relay on **15412**. **The admin interface is privileged, so keep it private.** Apps use the client API through
  the SDK. Running one: [`pubky-infra`](../../pubky-infra/SKILL.md).
- **Behind proxies:** since v0.17.1 the homeserver takes the client IP (used for rate limits) from the TCP peer or PROXY protocol, not
  forwarding headers. v0.18.0 adds opt-in trusted client-IP headers (`icann_client_identity` and `pubky_client_identity`, default
  `mode = "direct"`); configuring them is in [`pubky-infra`](../../pubky-infra/SKILL.md).
- **`HEAD` returns 405 (v0.17.1+)** on `/signup_tokens/{token}`, the admin `/generate_signup_token`, and both `/events-stream` endpoints.
  `HEAD` on storage and websites is unchanged.
- **Internals apps never touch:** user files live in a file store (local disk by default, or an object store), and PostgreSQL holds the
  metadata (users, quotas, sessions, events). **Apps never connect to PostgreSQL.**

**What apps see.** Status codes and schemas are authoritative in
[`openapi-client.yml`](https://github.com/pubky/pubky-homeserver/blob/v0.18.0/pubky-homeserver/openapi-client.yml):

- **Entries are opaque byte blobs with a MIME type:** JSON, images, ciphertext, or anything else.
- **`PUT`** creates or overwrites an entry and returns **201**. Handle these errors:

  | Code | Meaning | Do |
  | :-- | :-- | :-- |
  | 400 | Invalid owner or path | Fix the input |
  | 401 / 403 | No session; or wrong user, missing write capability, path outside `/pub` and `/priv`, or a disabled account | Re-auth or request the capability |
  | 409 | A file/folder collision, **or** "the file changed since the write was prepared" (an object-store backend's conditional publish) | For a change conflict, **read again and retry** |
  | 412 / 423 | The `If` header names a non-live lock token / the path is locked and no token was sent | See [Storage locks](#storage-locks) |
  | 429 | Rate limited | Back off; honor `Retry-After` |
  | 507 | Quota exceeded | Surface it to the user, with usage from [`GET /account`](#your-own-account-and-quota). If you send `Content-Length`, the quota is checked before streaming starts. |

- **`DELETE`** returns 204, 404 if the entry is missing, and 412/423 for lock conflicts.
- **LIST** is a `GET` on a path ending in `/`. It returns newline-separated `pubky://<user><path>` lines carrying the stored name
  unencoded ([Path rules](#path-rules)). It takes `limit`, `cursor` (a bare entry path or a `pubky://` URL, **as a listing returned it**),
  `shallow`, and `reverse`.
  - `limit` defaults to **100** and is **clamped to 1000** in code; the OpenAPI `maximum: 65535` is not honored.
  - Ordering is **lexicographic by path** (`COLLATE "C"`), **not** by time. `reverse` reverses it.
  - **`shallow` gotcha on released homeservers (≤ v0.18.0; from running the v0.18.0 SQL expression in PostgreSQL, not stated
    upstream).** The server interpolates the listed directory path into a PostgreSQL regex. If the directory name contains a regex
    metacharacter other than `.`, a shallow LIST returns wrong entries or fails:
    - `+`, `*`, `?`, `$`: full descendant paths come back instead of one de-duplicated child folder.
    - `|`: corrupted paths.
    - `(`, `)`, `[`: the regex is invalid, so the LIST fails with a server error.
    - `.` (as in `/pub/pubky.app/`) and a lone `{` list correctly.

    The fix ([#837](https://github.com/pubky/pubky-homeserver/commit/743fe1e)) is **unreleased**. Until it ships, avoid those
    characters in directory names you list with `shallow=true`, or list deep and collapse client-side.
- **429 is normal.** Rate-limiter responses carry `Retry-After: <seconds>`, and the header is CORS-exposed. Since v0.15.0 the server also
  returns 429 when its storage backend rate-limits a request, with `Retry-After: 1` (the object store's per-object mutation limit). Fall
  back to backoff when the header is absent.
- **There is no hard per-request body cap to rely on, at v0.18.0 or on `main`** (from reading the code, not stated upstream). Tenant
  routes declare a `DefaultBodyLimit` of 100 MiB, but the streaming `PUT` handler reads the raw body, which that limit does not
  cover. Quotas (507) and operator policy or proxies are what actually limit uploads. Claims of a 10 MB / 413 default do not match
  the code. A 100 MiB / **413** cap landed on `main` (#808) and was **reverted**
  ([#859](https://github.com/pubky/pubky-homeserver/commit/85dac0b)) before any release. The homeserver itself never returns 413 for a
  large upload; a fronting proxy may.

```ts
function statusCodeOf(error: unknown): number | undefined {
  const data = (error as PubkyError).data;
  if (typeof data !== "object" || data === null || !("statusCode" in data)) {
    return undefined;
  }

  return (data as { statusCode?: number }).statusCode;
}

async function putWithRetry(
  session: Session,
  path: Path,
  data: string,
  retries = 3,
): Promise<void> {
  for (let i = 0; i < retries; i++) {
    try {
      return await session.storage.putText(path, data);
    } catch (error) {
      if (statusCodeOf(error) === 429) {
        await new Promise((resolve) => setTimeout(resolve, 1000 * (i + 1)));
        continue;
      }
      throw error;
    }
  }

  throw new Error("PUT failed after retrying rate limits");
}
```

<sub>Source (KB CI type-checked, 0.14.0): [`troubleshooting.ts#L68-L98`](https://github.com/pubky/pubky-knowledge-base-v2/blob/bb7232d5e8ebebc61c55945bedc87d83d2d6bc26/snippets/js/src/troubleshooting.ts#L68-L98) (permalink). Executed on 0.18.0 against a local testnet: the write read back correctly, and `statusCodeOf` extracted 404 from a real `RequestError` (its `data` was `{reason:"Http",statusCode:404}` on 0.18.0 and `{statusCode}` on 0.12.0, so the check works on both). The testnet does not rate-limit, so the 429 branch ran only against a stub session (two 429s then success: three calls, linear backoff). `statusCodeOf` is not an SDK export; see [`sdk-js.md`](sdk-js.md#error-handling). The snippet **ignores `Retry-After`**; honor the header when it is present.</sub>

**Error categories (0.17.1+).** A JS `RequestError` carries `RequestErrorData` with a `reason` (`Http`, `Timeout`, `Connection`,
`TlsVerification` (0.18.0+), `Body`, `Decode`, `InvalidRequest`, `Other`) and, for HTTP failures, `statusCode`. Browser Fetch may only
report `Other`. A grant refresh failure is a separate `CredentialRefreshError`, with `data: { statusCode }` only when the refresh endpoint
responded. **A reason describes the failure, not whether retrying a write is safe:** a timeout does not prove the write was not
committed. Rust: `errors::RequestError::kind`. At 0.18.0 an oversized listing response is `RequestError::Validation`. The SDK never
retries by itself. Details: [`sdk-js.md`](sdk-js.md#error-handling) and the
[SDK README](https://github.com/pubky/pubky-homeserver/blob/v0.18.0/pubky-sdk/README.md#request-errors).

### Your own account and quota

`GET /account` (0.18.0+) returns the caller's own account: `pubky`, `created_at`, `disabled`, `used_bytes`, and `quota.{effective,overrides}`
(the admin `UserItem` shape). Use it to show storage use, for example alongside a 507.

- **Needs a grant (bearer) session with read on the root scope** (`/:r` or `/:rw`). A cookie session gets **401**; a session without root
  read gets **403**. Disabled users can still read it.
- Responses are `no-store`, vary on `Authorization`, and are rate-limited to **60 requests/min per IP** by default.
- **Rust:** `session.as_grant()` returns `Option<GrantSessionView>` (`None` for cookie sessions); then `.account().await` returns
  `Result<AccountInfo>`. **JS:** `session.grant.account()`, with camelCase fields.

```js
// With a grant session that has read permission on `/` (`/:r`, `/:rw`, ...):
// storage used and the quota that applies.
const account = await session.grant.account();
console.log(account.usedBytes, account.quota.effective.storageQuotaMb);
```

<sub>Source: [JS README](https://github.com/pubky/pubky-homeserver/blob/v0.18.0/pubky-sdk/bindings/js/pkg/README.md) (0.18.0). Executed on 0.18.0 against a local testnet with a root session from `signinBlocking`; it printed `usedBytes` and `quota.effective`. It **fails on 0.12.0** (`account` does not exist on `GrantSession`). Under strict TS, `session.grant` is `GrantSession | undefined` (cookie sessions have none), so guard it: `const account = await session.grant?.account();` plus an `undefined` check. Requesting `/:r` exposes the user's whole tree to your app, so ask for it only if you need the account view.</sub>

### Static websites

Since v0.17.1 a homeserver serves each user's static sites from their **public** storage, chosen by the `Host` header. A homeserver that
serves sites lists the `/info` feature `websites`. This is on by default; when an operator sets `[drive] websites = false`, requests fall
through to the normal client API and `/info` omits `websites`. Spec: [`WEBSITES.md`](https://github.com/pubky/pubky-homeserver/blob/v0.18.0/docs/WEBSITES.md);
overview: [KB homeserver, static websites](https://pubky.org/homeserver/#static-websites).

| `Host` | Site folder |
| :-- | :-- |
| `<user-key>` | `/pub/website/_/` |
| `<label>.<user-key>` | `/pub/website/<label>/` |

- **Upload with the normal storage API**, for example `PUT /storage/<user-key>/pub/website/_/index.html`. The files are ordinary public
  storage, so they move with the user.
- **Content types are the ones stored at upload**, and every response sends `X-Content-Type-Options: nosniff` and
  `Cache-Control: no-cache`. Store HTML with an HTML content type.
- **Hosts are case-insensitive, so label folders must be lowercase.** The owner comes from `Host` alone; `pubky-host` is ignored.
- **Only `GET`/`HEAD` reach a site.** A site cannot use client-API route names as top-level folders; the list is in
  [`WEBSITES.md`](https://github.com/pubky/pubky-homeserver/blob/v0.18.0/docs/WEBSITES.md#paths-that-stay-on-the-api).
- An unknown user returns 404. A disabled user returns 403.
- **Limits:** no Range requests, so Safari cannot play `<video>` from a site. Opening `https://<user-key>/` needs a browser that
  supports PKARR discovery and TLS verification of public-key addresses (PubkyTLS, raw public keys), plus a signed PKARR record
  pointing the user key at the homeserver. Ordinary browsers do neither today, and **the SDK has no helper to publish that record yet**.

### Storage locks

Storage locks are **new since 0.12.0**: homeserver v0.13.0 added WebDAV `LOCK`/`UNLOCK`, the Rust SDK added `StorageLock`, and JS SDK
v0.15.0 added the JS helpers. A homeserver that supports locks advertises the `/info` feature `webdav-locks`. Locks are **opt-in**:
ordinary operations never lock.

- A lock is an exclusive write lock on a **file path only**; a directory or shared lock returns 400. The timeout defaults to 30 s and is
  **capped at 60 s** (`Infinite` also means 60 s). The response carries `Lock-Token: opaquelocktoken:...`. **The token is a bearer secret.**
- While a lock is live, `PUT`/`DELETE` must send `If: (<token>)`. Without it the server returns **423**; with a non-live token, **412**.
  `UNLOCK` with an unknown token returns 409, a `lockinfo` body over 16 KiB returns 413, and a homeserver without lock support returns 405.
- A write that presents the token keeps the lock alive until the write ends. **An unlocked write holds nothing:** a `LOCK` taken while
  the write is still streaming does not stop it.
- **Your app owns the lock lifecycle and retries;** the SDK only sends the requests and carries the token.
- **JS gotchas:** there is **no `putJsonLocked`** (`putBlobLocked` exists since 0.17.1). While a lock lives, a plain
  `putJson`/`putText`/`putBytes`/`putBlob`/`delete` on that path rejects with 423. If `lock()` rejects without a status code, the lock may
  still be held until it times out, and the path answers 423 meanwhile. Helper list, usage, and renewal:
  [`sdk-js.md`](sdk-js.md#locks-optional), [KB storage locking](https://pubky.org/sdk/#storage-locking), and the
  [typedoc `lock` API](https://pubky.github.io/pubky-homeserver/js-sdk-typedoc/classes/SessionStorage.html#lock).
- **Not "Pubky Locks".** The KB page [Pubky Locks](https://pubky.org/pubky-locks/) describes a separate paid-content application service
  ([pubky/locks](https://github.com/pubky/locks)) whose Lock Server can read the content it serves. It is not a homeserver primitive, is
  unrelated to these WebDAV locks, and is not protocol-level encrypted or guarded data (still **planned**).

```rust
let storage = session.storage();
let lock = storage.lock("/pub/my.app/state.json", Duration::from_secs(30)).await?;
let state = storage.get(lock.path()).await?.bytes().await?;
// ... modify `state` ...
storage.put_locked(&lock, state).await?;
storage.unlock(&lock).await?;
```

<sub>Source: rustdoc example for [`StorageLock`](https://docs.rs/pubky/0.18.0/pubky/struct.StorageLock.html#example) (`no_run`), byte-identical to the 0.18.0 doc example. Executed on 0.18.0 against a local testnet: lock (30 s timeout), get, `put_locked`, and unlock all succeeded, and a plain `put` worked after unlock. **Requires `pubky >= 0.13.0`** (on 0.12.0 the `lock`, `put_locked`, and `unlock` methods do not exist; not re-checked this run). `session` is a `PubkySession`; add `use std::time::Duration;`.</sub>

### Transport and wire addressing

**Let the SDK build requests.** Choose endpoints or set headers yourself only for deliberate raw HTTP.

- **PubkyTLS** is TLS with Raw Public Keys (RFC 7250): the server's Ed25519 key is verified directly, with no X.509 CA chain
  ([KB glossary](https://pubky.org/glossary/#pubkytls)). **ICANN** endpoints use standard HTTPS. Transport encryption protects the
  connection, **not** your data from the homeserver that handles it.
  - **A rejected server certificate surfaces as `TlsVerification` (0.18.0+).** After a legitimate homeserver key rotation, a stale
    PKARR cache produces the same error, so it does not prove interception on its own. Re-resolve the homeserver (and drop your own
    cached entry) before treating it as an attack.
- **How native clients choose a transport (Rust and native bindings, not WASM):** the client resolves the HTTPS endpoints in `_pubky.<pk>`.
  - No ICANN endpoint: PubkyTLS. Only an ICANN endpoint: ICANN.
  - Both: it TCP-probes the direct addresses (1500 ms timeout) and falls back to ICANN if they are unreachable.
  - The decision is cached per host for 60 s. **The fallback is based on TCP reachability only:** a later TLS or request failure does not trigger it.
  - Native clients behind HTTPS proxies have reported discovery and routing problems
    ([pubky-homeserver#657](https://github.com/pubky/pubky-homeserver/issues/657)). Since v0.15.0 you can add extra CA roots for ICANN HTTPS.
- **Browsers and WASM** reach public homeservers over ICANN HTTPS with standard CA validation.
- **Path addressing (current):** `/storage/{user_z32}/{path}`. The owner in the path is authoritative; any `pubky-host` header or query
  param is accepted but ignored.
- **Legacy owner-relative routes (deprecated, still served):** the owner comes from `pubky-host`, then `Host`, then `?pubky-host=`.
- **Feature detection:** `GET /info` returns `{"features":[...]}`: stable, opaque identifiers. Clients **must ignore unknown values**.
  - At 0.18.0 the list is `path-addressed-storage`, `grant-proof-logout`, and `webdav-locks`, plus `websites` when the operator leaves
    `[drive] websites` enabled (the default). `grant-delegation` exists only on unreleased `main`.
  - The SDK reads `/info` with a 16 KiB body cap and a 5 s timeout, and caches features for 60 s.
  - **Since SDK 0.18.0, a failed `/info` fetch keeps the last known features** and retries after 5 s. Earlier SDKs could fall back to
    legacy addressing after one transient `/info` error.
  - High-level Rust storage APIs and JS `Client.fetch` fall back to legacy addressing automatically when the feature is absent.
  - **Raw HTTP clients should send `/storage/{owner}/...` only to homeservers that advertise `path-addressed-storage`**, always with the
    owner as **z32**.
- **Deprecation clock:** the first stable SDK release with path addressing was v0.12.0 (2026-09-14). Legacy removal comes up for review no
  earlier than **2027-09-14**, and still requires an explicit review. Keep the fallback until then. See
  [`STORAGE_ADDRESSING_MIGRATION.md`](https://github.com/pubky/pubky-homeserver/blob/v0.18.0/docs/STORAGE_ADDRESSING_MIGRATION.md).
- **SDK client limits (0.13.0+):** HTTP error bodies are captured up to **4096 bytes** by default. Change this with Rust
  `PubkyHttpClient::builder().max_error_body_bytes(n)` or JS `new Client({ maxErrorBodyBytes })`; `0` skips the body and uses the status
  reason. Event streams default to effectively **unbounded** per-event size, so set Rust `.max_event_bytes(n)` or JS `.maxEventBytes(n)`
  for untrusted streams. Details: [SDK README](https://github.com/pubky/pubky-homeserver/blob/v0.18.0/pubky-sdk/README.md#error-body-limits).

```rust
use pubky::{PubkyHttpClient, resolve_pubky};
use reqwest::Method;

let client = PubkyHttpClient::new()?;
let url = resolve_pubky("pubkyoperrr8wsbpr3ue9d4qj41ge1kcc6r7fdiy6o3ugjrrhi4y77rdo/pub/pubky.app/posts/0033X02JAN0SG")?;
assert_eq!(
    url.as_str(),
    "https://_pubky.operrr8wsbpr3ue9d4qj41ge1kcc6r7fdiy6o3ugjrrhi4y77rdo/storage/operrr8wsbpr3ue9d4qj41ge1kcc6r7fdiy6o3ugjrrhi4y77rdo/pub/pubky.app/posts/0033X02JAN0SG"
);

let response = client.request_async(Method::GET, url).await?.send().await?;
```

<sub>Source: [`pubky-sdk/README.md`](https://github.com/pubky/pubky-homeserver/blob/v0.18.0/pubky-sdk/README.md#resolve-identifiers-into-transport-urls) (`no_run`). Executed verbatim on 0.18.0 as a **read-only `GET` against mainnet**, not the testnet: the assert holds and the request returned 200 with the post JSON. The `pubky<z32>` input becomes raw z32 in both the hostname and the `/storage/` segment. **Gotcha:** `use reqwest::Method` type-checks only when your `reqwest` major version matches pubky's (0.13); with 0.12 it is a type mismatch. Use the re-export `pubky::Method` to avoid the extra dependency. In JS, `resolvePubky(identifier)` returns the same URL string, and `pubky<pk>/…` and `pubky://<pk>/…` resolve identically ([`sdk-js.md`](sdk-js.md#raw-fetch-resolvepubky)).</sub>

### Trust model and credible exit

> **The operator is trusted.** A signed discovery record does **not** prove stored content is authentic. Design for an operator
> that alters, withholds, or deletes data, or observes access patterns. Client-side encryption hides contents, but access patterns
> and sizes stay visible. Independent copies help availability but do not detect tampering. Encrypted or guarded data as a general
> primitive, and homeserver mirroring, are **planned, not shipped**; see [`shipped-vs-planned.md`](shipped-vs-planned.md) and the
> [KB security model](https://pubky.org/security-model/).
> **For apps:** users review requested scopes and can revoke grants ([KB authentication](https://pubky.org/authentication/)), so
> request only the capabilities you need and handle revoked sessions.

- **PKARR decides where an identity lives,** but only as clients re-resolve it. Records expire, lookups fail, and caches (DHT, relay,
  and app caches such as `homeserverCache` above) delay hosting changes. A new discovery record does **not** recover missing files.
- **Migrating today:** sign up on the new homeserver, copy the data there **manually**, then update the record with
  `publish_homeserver_force` / `publishHomeserverForce`. There is no automatic migration or failover.
- **Pubky Backup** (desktop) keeps local copies and snapshots of **homeserver files**: an identity's public files by public key,
  and its private files only after the user signs in to Pubky Backup and approves read access in Pubky Ring (`/priv` itself is
  still alpha). It copies files as stored, so encrypted files stay encrypted. Signing out stops private sync and leaves existing
  copies on disk. **Restoring to a homeserver is a manual upload.** Backup restore, cloud backup, two-way sync, and homeserver
  mirroring with failover are **planned, not shipped** ([KB Pubky Backup](https://pubky.org/pubky-backup/),
  [KB censorship resistance](https://pubky.org/censorship-resistance/)).
- Identity separation makes credible exit possible, but with few providers and migration tools it may not yet be fully practical
  ([KB credible exit](https://pubky.org/credible-exit/)).

## Homeserver-write vs Nexus-read

**Writes always go to the author's homeserver, whichever read approach you use.** Choose the read path per screen.

| Operation | Goes to | API |
| :-- | :-- | :-- |
| **Write** your own data | The author's **own homeserver** | `session.storage()` / `session.storage` (authenticated) |
| **Direct read** of known users or paths | **That user's homeserver** | `pubky.public_storage()` / `pubky.publicStorage` (no auth) |
| Search or feeds across many users | Your **own backend** that indexes event streams | `/events/`, `/events-stream` |
| **Aggregated social read** (feeds, followers, tags) | A shared indexer such as **Pubky Nexus** | Nexus REST `/v0`: [`nexus-api.md`](nexus-api.md) |

- **An index is a derived view,** limited by its coverage and policies, and it lags. A missing Nexus result can mean that instance
  hasn't indexed the record yet, not that the record doesn't exist. Right after a user publishes, read it back from their homeserver.
- **Nexus** indexes public social data (per [`app-specs.md`](app-specs.md)) from homeserver event feeds and serves an API. It does not
  write users' posts or replace homeserver storage. Components: nexus-webapi, nexus-watcher, nexus-common, and nexusd, backed by Neo4j
  and Redis. Its watcher consumes `GET /events/?cursor=&limit=` and per-user `GET /events-stream?user=<pk>:<cursor>&limit=&path=/pub/`.

```js
const response = await fetch(
  "https://nexus.pubky.app/v0/stream/posts?limit=10",
);
const posts = await response.json();
```

<sub>Source (KB CI type-checked, 0.18.0): [`developer-guide.ts#L80-L83`](https://github.com/pubky/pubky-knowledge-base-v2/blob/9b6ee9de312d4c47efc350af37a95195964817e4/snippets/js/src/developer-guide.ts#L80-L83). Executed verbatim as a **read-only `GET` against live Nexus** (not the testnet) on 2026-12-01: HTTP 200 with an array of 10 post views (`details`, `counts`, `tags`, `relationships`, `bookmark`), matching the live `/v0` OpenAPI (`limit` 1–50, default 10).</sub>

> **Nexus `/v0` is unstable.** Expect breaking changes, and don't hardcode response shapes. Swagger is authoritative:
> <https://nexus.pubky.app/swagger-ui/>. To run Nexus, see [`pubky-infra`](../../pubky-infra/SKILL.md). For read-only Cypher over the
> graph, use the `nexus-scout` skill.

### Event streams

These are what indexers consume. Parameters are authoritative in
[`openapi-client.yml`](https://github.com/pubky/pubky-homeserver/blob/v0.18.0/pubky-homeserver/openapi-client.yml):
- `GET /events/` covers public `/pub` events only: `text/plain` lines of `PUT|DEL pubky://...`, then `cursor: N`.
- `GET /events-stream` is SSE, per user (`user=<z32>[:cursor]`, repeatable), with optional `path` filters and a `live` mode. Each message
  is `event: PUT|DEL` with the URL, `cursor:`, and a base64 `content_hash:`.
  - A repeated `user` key counts once and resumes from the last cursor given for it. **More than 50 distinct users returns 400.**
  - It accepts **only `GET`**; anything else, including `HEAD`, returns 405 with `Allow: GET`.
  - **`/priv/` filters are alpha.** They need exactly one user and a session with read capability, and fail with 401/403 otherwise.
  - **Slow live clients are disconnected.**
- **Cursors are numeric event IDs only (0.18.0+, breaking, #753).** Both endpoints, and the admin `/events-stream`, reject legacy Base32
  timestamp cursors with **400**. The default cursor is `0`. Persist the numeric cursor you last processed; if you only have a legacy
  cursor, restart from `0` and make event handling idempotent, since events repeat.
- Event URLs carry the stored name unencoded, as listings do ([Path rules](#path-rules)).
- **Private (`/priv`, alpha) streams: build reconnect-with-cursor now.**
  - **Unreleased on `main`** ([#876](https://github.com/pubky/pubky-homeserver/commit/859da31)): a stream that includes a private path
    closes when the credential that opened it is revoked or expires. It closes **as a whole**, including any public paths in it, and
    **without an error event**. A bearer lasts at most one hour and refreshing it does not extend an open stream, so a long-lived
    private subscriber must reconnect at least hourly (`token_expires_at` gives the deadline) and resume from its last cursor.
    Public-only and cookie streams are unaffected.
  - **At v0.18.0** the stream does not close at expiry: per that fix's commit message, a private stream opened with a grant bearer
    could outlive its credential until the client reconnected. Don't rely on either behaviour. Treat a silent close as normal,
    re-authenticate, and resume from the last cursor you processed.

### SDK actors and the social write flow

**SDK actors** (see the [README mental model](https://github.com/pubky/pubky-homeserver/blob/v0.18.0/pubky-sdk/README.md#mental-model)):
- `Pubky`: the facade and starting point; it owns the transport. **Reuse one shared instance.**
- `PubkySigner`: the local key holder. It signs up, signs in, approves QR auth, and publishes PKDNS.
- `PubkySession`: the authenticated handle with session-scoped storage. `session.as_grant()` adds grant-only calls such as
  [`account()`](#your-own-account-and-quota).
- `GrantManager`: lists and revokes grants using an authenticated root session.
- `PublicStorage`: unauthenticated reads.
- `Pkdns`: resolves and publishes `_pubky`.
- `PubkyHttpClient`: the transport.

The JS package initializes WASM before it exposes any API, and it needs Node 20+.

**Social write flow** ([KB architecture](https://pubky.org/architecture/)):
1. The authenticator (Pubky Ring) issues a grant, and the app exchanges the grant plus a proof-of-possession for a bearer token
   ([`auth.md`](auth.md)).
2. The app builds the object per [`app-specs.md`](app-specs.md) and `PUT`s it under `/pub/pubky.app/...` on the user's homeserver.
3. The homeserver emits an event. Indexers such as Nexus poll the event feed and index it.
4. Others read it via Nexus (`GET /v0/stream/posts`, unstable) or directly via public storage.

## Authentication

- **Bearer sessions are current.** `Authorization: Bearer <token>` comes from `POST /auth/grant/session`. Session cookies from
  `POST /signup` and `POST /session` are **deprecated** (since v0.10.0), and a resolved bearer session takes precedence over a cookie.
- **Cookie auth is being removed.** From v0.18.0 it gets only limited security maintenance, and it **will be removed in August 2027**.
  Use grant auth for new code and migrate existing code now; see
  [`docs/v0.10-migration`](https://github.com/pubky/pubky-homeserver/tree/v0.18.0/docs/v0.10-migration). Grant-only features such as
  [`GET /account`](#your-own-account-and-quota) return 401 to cookie sessions.
- **A grant** is a signed authorization bound to the app's proof-of-possession (PoP) key. Its capabilities authorize storage reads,
  writes, or delivery of scoped encryption keys. The grant expires; delivered encryption keys do not.
- **Capabilities** have the form `<scope>:<actions>`; `/:rw` covers both roots.
- **The `e` action (0.16.0+)** lets the signer deliver scoped content keys with the grant: symmetric keys derived from the identity
  secret and the approved storage paths. It grants **no** HTTP storage access: it is client-side key delivery, **not** encrypted
  storage on the homeserver (encrypted or guarded data as a general primitive is still **planned**).
  - **The keys are permanent.** Revoking or expiring the grant does not take them back, and they cannot be rotated. An app that
    received a key can decrypt content encrypted under it, **including future content**.
  - **Request the narrowest scopes you need.** Requesting `e` on `/` hands over every key the user will ever have. Older homeservers
    reject grants containing `e`.
  - **Saved signed approvals hold the encryption keys as plaintext in IndexedDB.** Scripts on the same origin, and anyone with a copy
    of the browser profile, can read them, even when the delegated signing key is non-extractable. Treat session exports and saved
    records as sensitive key material.
  - Upstream: [KB security model, scoped encryption keys](https://pubky.org/security-model/#scoped-encryption-keys) and
    [`scoped-encryption-keys.md`](https://github.com/pubky/pubky-homeserver/blob/v0.18.0/docs/scoped-encryption-keys.md).

Never collect a user's secret key or recovery material in an app (see [Identity](#identity-the-ed25519-keypair)). Grant flows,
capabilities, `pubkyauth` URLs, signup tokens, session lifecycle, and scoped encryption keys are in [`auth.md`](auth.md).

## Stability and known limits

- **The shipped-vs-planned guardrail is a hard rule.** [`shipped-vs-planned.md`](shipped-vs-planned.md) decides what apps may depend
  on: `/priv` is alpha, and encryption, mirroring, and backup restore are planned.
- **Everything is pre-1.0:** the `/pub` layout is not stabilized, Nexus `/v0` is unstable, and app-specs are v0.x. Pin `pubky` /
  `@synonymdev/pubky` to an exact version (current: **0.18.0**).
- **Unreleased on `main` after v0.18.0.** The full list is the
  [compare view](https://github.com/pubky/pubky-homeserver/compare/v0.18.0...main). **Do not document or depend on any of it as
  available.** The items that will change app code:
  - **Child (delegated) grants** and redirect sign-in from Pubky Accounts (#792, #805, #831, #852; breaking). They add the `/info`
    feature `grant-delegation` and `POST /auth/grant/reconnect`. The doc `docs/delegated-grants.md` exists only on `main`.
  - **Upload controls on `PUT`:** a per-user concurrent upload limit (extra uploads get **429** with `Retry-After`; #861) and **408**
    after 60 s without body data, keeping the previous file (#865). Connections that send no first request within 10 s are closed (#855).
  - **SDK errors (breaking):** `RequestError::Server` gains `retry_after` (#853); byte-limit overflows become `RequestError::Oversized` /
    JS reason `Oversized`; mid-stream SSE failures become `RequestError::Transport` (#819).
  - **Private event streams** close when their credential is revoked or expires (#876; see [Event streams](#event-streams)).
  - **The `shallow` LIST regex fix** (#837; see the LIST gotcha in [the homeserver model](#the-homeserver-model)).
  - **`/info` 404 handling:** a 404 counts as an answer and clears the cached features.
  - **Reverted, never released:** the 100 MiB / 413 upload cap (#808, reverted by #859).
- **Stale sources to avoid.** The [pubky-ai-kit](https://github.com/pubky/pubky-ai-kit/blob/5654d0d27218/pubky-dev-context.md)
  core-architecture section (unchanged since 2026-05-27) is out of date. It:
  - says `/priv` is not formalized (it shipped as **alpha** in homeserver v0.10.0);
  - claims a 10 MB / 413 default per-request limit, which the same document attributes to Synonym's public-homeserver policy
    (1 GB per user, 10 MB per file); it does not match the code at v0.18.0 or on `main`;
  - says Pubky Backup covers public `/pub` data only (the KB now documents private-file backup after sign-in through Ring);
  - says all sessions share one cookie, uses `startAuthFlow()` (now `startCookieAuthFlow`; the grant flow is `startGrantAuthFlow`),
    and describes 3-minute AuthTokens (superseded by grant and bearer auth).

  Still valid there: its scope conventions, the three path forms, the public-key string formats, the shared-facade advice, blobs
  carrying a MIME type, PostgreSQL holding only metadata, 429 being normal, and the Nexus component list.
- Gotchas in brief:
  - Storage paths are plain names since SDK 0.18.0, and older files with escaped names keep their `%XX` names ([Path rules](#path-rules)).
  - Event cursors must be numeric since 0.18.0 ([Event streams](#event-streams)).
  - Private event streams need reconnect-with-cursor logic ([Event streams](#event-streams)).
  - JS `pkdns.publish*` consumes its `PublicKey` argument; reusing it silently drops the explicit host. An explicit host on a periodic
    `IfStale` can revert migrations ([Republishing](#republishing)).
  - `pkarr.relays` replaces the default relays.
  - LIST clamps `limit` at 1000 and orders by path.
  - On homeservers up to v0.18.0, `shallow` LIST returns wrong entries or a server error for directory names containing a regex
    metacharacter other than `.` (`+ * ? $ | ( ) [`) ([the homeserver model](#the-homeserver-model)).
  - Homeservers have no reliable per-request body-size cap. The homeserver itself never returns 413 for a large upload; a fronting
    proxy may.
  - A 409 can mean "read again and retry" ([the homeserver model](#the-homeserver-model)).
  - Private file bodies can outlive sign-out in the browser cache ([Storage roots and access](#storage-roots-and-access)).
  - Delivered `e` keys are permanent and are stored as plaintext in IndexedDB ([Authentication](#authentication)).

## Upstream references

- **Rust SDK:** [docs.rs/pubky 0.18.0](https://docs.rs/pubky/0.18.0/pubky/) · [SDK README](https://github.com/pubky/pubky-homeserver/blob/v0.18.0/pubky-sdk/README.md)
- **JS/WASM SDK:** [JS README](https://github.com/pubky/pubky-homeserver/blob/v0.18.0/pubky-sdk/bindings/js/pkg/README.md) · [npm](https://www.npmjs.com/package/@synonymdev/pubky)
- **Homeserver client API:** [`openapi-client.yml`](https://github.com/pubky/pubky-homeserver/blob/v0.18.0/pubky-homeserver/openapi-client.yml) ·
  [`PRIVATE_STORAGE.md`](https://github.com/pubky/pubky-homeserver/blob/v0.18.0/docs/PRIVATE_STORAGE.md) ·
  [`WEBSITES.md`](https://github.com/pubky/pubky-homeserver/blob/v0.18.0/docs/WEBSITES.md) ·
  [`STORAGE_ADDRESSING_MIGRATION.md`](https://github.com/pubky/pubky-homeserver/blob/v0.18.0/docs/STORAGE_ADDRESSING_MIGRATION.md) ·
  [`REPUBLISHING.md`](https://github.com/pubky/pubky-homeserver/blob/v0.18.0/docs/REPUBLISHING.md) ·
  [`scoped-encryption-keys.md`](https://github.com/pubky/pubky-homeserver/blob/v0.18.0/docs/scoped-encryption-keys.md) ·
  [releases](https://github.com/pubky/pubky-homeserver/releases)
- **PKARR:** [pkarr introduction](https://github.com/pubky/pkarr/blob/main/docs/introduction.md) · [design](https://github.com/pubky/pkarr/blob/main/design/base.md)
- **Knowledge base:** [architecture](https://pubky.org/architecture/) · [homeserver](https://pubky.org/homeserver/) ·
  [security model](https://pubky.org/security-model/) · [authentication](https://pubky.org/authentication/) ·
  [pkarr](https://pubky.org/pkarr/) · [pkdns](https://pubky.org/pkdns/) · [mainline-dht](https://pubky.org/mainline-dht/) ·
  [SDK](https://pubky.org/sdk/#storage-paths) · [Pubky Backup](https://pubky.org/pubky-backup/) ·
  [credible exit](https://pubky.org/credible-exit/) · [glossary](https://pubky.org/glossary/) ·
  [app architectures](https://pubky.org/app-architectures/) · [developer guide](https://pubky.org/developer-guide/)
- **Nexus:** [repo](https://github.com/pubky/pubky-nexus) · [Swagger](https://nexus.pubky.app/swagger-ui/)
