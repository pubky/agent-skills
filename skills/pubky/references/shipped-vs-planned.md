# Shipped vs planned (the production guardrail)

> **CANONICAL.** This file alone decides what is shipped, alpha, release-candidate, unreleased or planned in Pubky. Other `pubky` references and the `pubky-mobile` / `pubky-infra` skills link here. Link to a section; do not restate it.

**Only document what ships.** Never write code, docs or answers that depend on encrypted storage, restore or mirroring. The protocol model (homeserver, PKARR, write/read split, event streams) is canonical in [`concepts.md`](concepts.md).

Release, registry and live-endpoint facts below were checked on **2026-12-01**.

## The split

| Status | Items | What an app may do |
| :-- | :-- | :-- |
| **Shipped** | Public `/pub` storage · capability-scoped sessions · PKARR identity and homeserver discovery · pubky-app-specs data models (0.x) · resumable `pubkyauth` flows · homeserver event streams · local Pubky Backup (one-way local copy; `/pub` by default, `/priv` after sign-in since v0.6.0; see [Backup](#backup-restore-and-mirroring)) · PostgreSQL-backed homeservers · scoped encryption-key **delivery** (v0.16.0+, keys only, not encrypted storage; see [below](#scoped-encryption-keys-shipped-key-delivery-only)) · static website serving from public `/pub` files (v0.17.1+, operator can disable; see [below](#shipped-with-rough-edges)) | Depend on it, with exact version pins ([Everything is v0](#everything-is-v0)) |
| **Alpha, released, NOT for production** | `/priv` private storage (`pubky-homeserver` and SDK v0.10.0+) | Experiment only, with all three caveats in [`/priv`](#priv-private-storage-alpha) |
| **Release candidate or unreleased** | pubky-social-specs 1.0.0-rc (`/pub/social/v1/`, [below](#pubky-app-specs-is-a-v0-draft)) · everything on homeserver `main` after v0.18.0, including parent/child grants ([below](#unreleased-on-main-after-v0180)) | Don't target in production. Never present as shipped. |
| **Planned / NOT shipped** | Encrypted or guarded data as a *general* storage primitive · data signing as a general primitive · homeserver mirroring · backup **restore** · **cloud** backup · **two-way** backup sync | Treat as non-existent. Never present as available. |

**Code-presence ≠ availability.** A route, symbol, config key, merged PR or even a release-note line upstream is not a supported feature until a release ships it enabled and docs say so. Example: Pubky Backup's release notes list mirroring, but released builds compile it off ([Backup](#backup-restore-and-mirroring)).

## Everything is v0

Every released layer is pre-1.0; the only 1.x artifacts are release candidates. Pin **exact** versions, put Pubky paths and response shapes behind your own adapters, and read the release notes before every bump.

### SDK and homeserver: 0.18.0

- **Current release: v0.18.0** (2026-11-09); none has followed. This is the workspace `Cargo.toml` version, the crates.io [`pubky`](https://docs.rs/pubky) max (stable), and the npm [`@synonymdev/pubky`](https://www.npmjs.com/package/@synonymdev/pubky) `latest`. Recent releases: v0.16.2 (2026-10-15), **v0.17.1** (2026-10-26), **v0.18.0** ([releases](https://github.com/pubky/pubky-homeserver/releases)).
- **There is no v0.17.0.** No GitHub release, npm version or crates.io version exists; the v0.17.1 release notes cover its changes. Never pin `0.17.0`.
- **npm gotcha:** the `alpha` (0.10.0-alpha.0) and `next` (0.6.0-rc.7) dist-tags are **older** than `latest`. Never install `@synonymdev/pubky@alpha` or `@next`.
- **Do not trust semver-minor compatibility.** Minor bumps keep breaking app-facing APIs:
  - **v0.10.0** deprecated cookie auth, introduced grant auth, renamed auth-flow APIs and made capability matching strict. See the [v0.10 migration guide](https://github.com/pubky/pubky-homeserver/blob/main/docs/v0.10-migration/README.md). Current usage: [`sdk-js.md`](sdk-js.md), [`sdk-rust.md`](sdk-rust.md), [`auth.md`](auth.md#capabilities).
  - **v0.12.0** broke only the testnet and Docker interfaces (`DockerPostgres::shared`; the Docker default build target became `homeserver`). See [`testing-and-testnet.md`](testing-and-testnet.md).
  - **v0.15.0** (BREAKING): browser sessions are shared across tabs (#635).
  - **v0.16.0** (BREAKING, scoped encryption keys, #668):
    - Grants containing `e` need upgraded homeservers **and** signers.
    - Apps that request keys must select signed approvals (`af=v1`).
    - Build grant parameters with `new()`, not struct literals.
    - Apps and tabs that share an origin must upgrade **together**: older SDKs cannot safely share V2 browser session records.

    See the [v0.16.0 release notes](https://github.com/pubky/pubky-homeserver/releases/tag/v0.16.0).
  - **v0.17.1** (BREAKING, #738): `HEAD` returns **405** on `/signup_tokens/{token}`, admin `/generate_signup_token`, and both `/events-stream` endpoints. Use `GET` to look up tokens and read event streams, and `POST` to generate tokens. Storage and website `HEAD` support is unchanged. Upstream also marks two operator-breaking changes in this release (the opendal 0.59.4 upgrade and client IP from #643; see Operator-only changes below). See the [v0.17.1 release notes](https://github.com/pubky/pubky-homeserver/releases/tag/v0.17.1).
  - **v0.18.0** (BREAKING, [release notes](https://github.com/pubky/pubky-homeserver/releases/tag/v0.18.0)):
    - **Event cursors must be numeric event IDs (#753).** Client `/events/` and `/events-stream` and admin `/events-stream` no longer accept legacy Base32 timestamp cursors. Non-numeric cursors get **400**. **Cursors your app saved in the old format stop working after the upgrade.** Upstream: *"Resume from a numeric event ID, or restart from 0 and handle repeated events."*
    - **Resource paths are plain names, not percent-encoded (#797).** SDK path accessors, `toPubkyUrl()` / `to_pubky_url()`, `list()` entries and event paths return plain names (accessor list: release notes). Pass `/pub/app/My File.txt` as is; the SDK percent-encodes it when it builds the HTTP URL, so don't encode it yourself.
      - **Data gotcha:** SDK v0.6 to v0.17 stored files whose names HTTP encoding escapes under the encoded name: `pub/my file.txt` became `pub/my%20file.txt`. The upgrade doesn't rename them. From v0.18, read them at the stored name, `pub/my%20file.txt`.
    - **Grant recovery after a rejected bearer token (#741).** Marked breaking, with no migration text. A rejected refresh surfaces as Rust `Error::CredentialRefresh` / JS `CredentialRefreshError`, and Rust `PubkySession::revalidate` returns `None` only for a confirmed 401/404. See [`auth.md`](auth.md#session-lifecycle) and upstream [grant-session-lifecycle.md](https://github.com/pubky/pubky-homeserver/blob/main/docs/grant-session-lifecycle.md).
    - **Embedders only (#769):** `PathLimit` and `GoogleBucketConfig` no longer implement `serde_valid::Validate`. Call `PathLimit::validate()` instead.
- **Additive, shipped in v0.17.1 and v0.18.0.** The sibling references show how to use them:
  - Static website serving, v0.17.1, #718 ([below](#shipped-with-rough-edges)).
  - Typed failures for automatic grant refresh (#698) and categories for request errors (#717).
  - `GET /account` (#749): Rust `session.as_grant()` (returns `Option<GrantSessionView>`) then `.account()`; JS `session.grant.account(): Promise<AccountInfo>`. The release-note title "`session.account()`" is not the Rust API. It accepts **grant sessions only** (cookie sessions are rejected) and needs **read on the root scope** (`/:r`, `/:rw`); path-scoped sessions get **403**. Read-only root sessions may call it (#754). Source: [Rust SDK README](https://github.com/pubky/pubky-homeserver/blob/main/pubky-sdk/README.md).
  - Grant sign-in links can require an expected identity: `expectedSigner` adds `spk=<z32>` to the link (#787). Pass `publicKey.z32()`, not `toString()` (the `pubky<z32>` form is rejected). See [`auth.md`](auth.md).
  - The SDK reports rejected TLS certificates as `TlsVerification` (#800).
  - Browsers may revalidate private file reads (#790). This adds a [`/priv` caching caveat](#priv-private-storage-alpha).
- **Operator-only changes** don't affect app APIs: upload staging in `data/files-tmp` (v0.14.0), the entries-index migration (v0.15.0), client IP from the TCP peer or PROXY protocol (v0.17.1, #643, operator-breaking), trusted client-IP headers (v0.18.0, #801), and new admin endpoints. Operator guide: [`pubky-infra` homeserver](../../pubky-infra/references/homeserver.md).
- **Feature-detect via `/info`, never by version number.** v0.18.0 defines exactly `grant-proof-logout`, `path-addressed-storage`, `webdav-locks` and `websites` (listed only when the operator enables it). `grant-delegation` exists only on unreleased `main`.

### Unreleased on `main` after v0.18.0

46 commits sit on `main` after the v0.18.0 tag ([compare](https://github.com/pubky/pubky-homeserver/compare/v0.18.0...main); HEAD `ebc4e28`, 2026-12-01). **None is in a release. Don't target them or present them as shipped.** `!` marks a change whose commit title declares it breaking.

**Parent/child (delegated) grants** `!` (homeserver #792, SDK #805, redirect sign-in through an Accounts holder #831, encrypted parent-grant storage in the browser #852). Design: [delegated-grants.md](https://github.com/pubky/pubky-homeserver/blob/main/docs/delegated-grants.md). SDK-level summary: [`auth.md`](auth.md#unreleased-parent-and-child-grants).

- One Ring approval gives a trusted holder such as Pubky Accounts a parent grant. The holder then issues child grants to first-party apps. Existing direct grants don't change.
- **Older homeservers reject the new token types.** Even after a release, check support first: `GET /info` lists `grant-delegation`, or use the SDK check, JS `pubky.grantDelegationSupport(userPublicKey)` (returns `supported`, `unsupported` or `unknown`) or Rust `pubky.grant_delegation_support(&user)`.
- It adds new credential-token and browser-storage formats (details: delegated-grants.md). Upstream: *"Deploy the SDK to every page of an origin together. Older tabs need a reload; …"* Older SDKs reject child sessions. A direct signed approval keeps the existing formats.
- **Key-custody warning.** Approving `e` on a parent grant makes the holder a holder of the user's keys. Upstream: it *"can decrypt existing and future data under the approved scopes"*, and *"Signing out or revoking a grant doesn't take back delivered keys, and there's no key rotation."* `parentGrantStore.save()` encrypts the stored approval with a non-extractable AES-GCM key, but scripts on the holder's origin can still use that key to decrypt it.
- Upstream's examples request `/pub/:rwe,/priv/:rwe`. `/priv` is still [alpha](#priv-private-storage-alpha).
- Child-grant key recovery in Rust exists only on `main`; see [scoped-encryption-keys.md](https://github.com/pubky/pubky-homeserver/blob/main/docs/scoped-encryption-keys.md).

**SDK error shapes** `!`:

- **#819:** a response body or SSE event over a client-side byte limit returns `RequestError::Oversized` (kind and JS reason `Oversized`). It used to surface as an auth, validation or JSON decode error. An oversized grant refresh is `CredentialRefreshError::Oversized` (JS `data: { reason: "Oversized" }`). Mid-stream SSE transport failures surface as `RequestError::Transport`. Upstream: `Oversized` means a client-side limit was exceeded, *"not that the homeserver rejected the session"*, so don't sign the user out on it.
- **#853:** `RequestError::Server` keeps `Retry-After`. Marked breaking, with no migration text.

**Homeserver upload and request behaviour** (contract: [`openapi-client.yml`](https://github.com/pubky/pubky-homeserver/blob/main/pubky-homeserver/openapi-client.yml)):

- **Concurrent upload limit (#861 `!`):** both storage `PUT` routes share a per-user limit, default 4 active uploads per user per replica (`max_concurrent_uploads_per_user_per_replica`). Extra uploads get **429** with `Retry-After` (seconds). The break is embedder-only: Rust code that builds a `StorageToml` struct literal must add the field. Existing TOML files inherit the default.
- **Stalled uploads (#865):** **408** after 60 seconds without body data. Staged data is discarded, so an interrupted overwrite keeps the previous file.
- **First-request timeout (#855):** 10 seconds after connection setup, on both the ICANN HTTP and Pubky TLS listeners.
- **No upload size cap.** The 100 MiB limit and its **413** (#808) were reverted (#859) before any release. `main` documents neither. Don't code against a size limit.
- Rate-limit path globs match the decoded, normalized, owner-relative storage path (#832): `/%70ub/file`, `/pub//file`, `/pub/./file` and `/storage/<user>/pub/file` all match `/pub/file`. `list_shallow` no longer treats the folder path as a regex (#837).
- Retrying storage `PUT`s on 408 and 429 (honor `Retry-After`) is harmless today. Relying on these limits being enforced is not.

**Private event streams also close when their bearer expires (#876):** see [`/priv`](#priv-private-storage-alpha). Closing on revocation already ships.

**Other SDK changes (not breaking):** `request_timeout` on WASM and bounded body reads (#725), bounded `/account` response reads (#874), credential secrets omitted from debug output (#873), pkarr upgraded to 9 (#854).

**Embedders and tests only (#836 `!`):** the `DataDir` trait, `MockDataDir` and `HomeserverApp::start_with_mock_data_dir` are gone on `main`, replaced by an ephemeral `AppContext` constructor backed by a throwaway Postgres database. No app-facing API changes. Current call sequence: [homeserver README](https://github.com/pubky/pubky-homeserver/blob/main/pubky-homeserver/README.md). Released v0.18.0 usage: [`testing-and-testnet.md`](testing-and-testnet.md).

### Storage transport addressing is migrating

Path-addressed `GET /storage/{user-z32}/pub/example.txt` is replacing legacy `GET /pub/example.txt` with a `pubky-host` header. Homeserver v0.11.0 added it; SDK v0.12.0 (2026-09-14) was the first stable SDK release to use it.

- **Use the SDK storage APIs; never hand-build homeserver URLs.** They check `/info` for `path-addressed-storage` and fall back to legacy addressing when it is absent.
- The homeserver keeps legacy addressing and `pubky-host` during the migration. The migration doc also lists cookie auth here, but cookie auth has its own, earlier [removal date](#shipped-with-rough-edges).
- **Earliest legacy-removal review: 2027-09-14.** Upstream: *"The elapsed year does not authorize removal automatically"*. A maintainer review decides (issue #529); *"If removal is not approved, keep compatibility and record the next review date."* Source: [STORAGE_ADDRESSING_MIGRATION.md](https://github.com/pubky/pubky-homeserver/blob/main/docs/STORAGE_ADDRESSING_MIGRATION.md).

### pubky-app-specs is a v0 draft

The repository was renamed to [`pubky/pubky-social-specs`](https://github.com/pubky/pubky-social-specs); old `pubky/pubky-app-specs` URLs redirect. Two lines exist. Only the first is released.

**Released: `pubky-app-specs` 0.8.1** (crates.io and npm `latest`, 2026-09-24).

- The `main` [README](https://github.com/pubky/pubky-social-specs/blob/main/README.md) still says: *"early development phase and is evolving quickly. Expect frequent changes … Consider this a **v0 draft**."*
- Paths are unversioned (`/pub/pubky.app/profile.json`). The README shows `version = "0.8"`; pin an exact version anyway.
- Unreleased on `main`: a 1024-character cap on a tag's URI (#221). 0.8.1 from crates.io or npm does **not** enforce it. Detail: [`app-specs.md`](app-specs.md).

**Release candidate: `pubky-social-specs` 1.0.0-rc.2** (2026-11-18; rc.1 was 2026-10-26). Both are GitHub pre-releases cut from the `v1` branch, not from `main` ([releases](https://github.com/pubky/pubky-social-specs/releases)).

- New packages: crate `pubky-social-specs` (crates.io has no stable version), npm `pubky-social-specs` and `pubky-social-migrator`. Types are renamed `PubkyApp*` to `PubkySocial*`.
- **npm gotcha:** both npm packages point `latest` **and** `next` at `1.0.0-rc.2`. A bare `npm install pubky-social-specs` installs a release candidate. Pin an exact version on purpose.
- **The layout is `/pub/social/v1/…`** (for example `/pub/social/v1/profile.json`), not the `pubky.app/v1/` prefix that the `main` README names as its stability signal. Don't wait for, or generate, `pubky.app/v1/` paths.
- **It depends on alpha `/priv`.** Drafts, bookmarks, mutes and private feeds move to `/priv/social/v1/…`. All [`/priv` caveats](#priv-private-storage-alpha) apply.
- **Stable 1.0.0 is gated.** The [rc.2 README](https://github.com/pubky/pubky-social-specs/blob/v1.0.0-rc.2/README.md): *"The stable `v1.0.0` tag moves `latest`, so it waits until the rollout is done: the indexer reads both epochs, the homeserver `/priv/` tier is verified, and the app has deployed its adoption."*

**Rule:** the 0.x `pubky.app` layout (0.8.1) is the released contract, and it is still a v0 draft that the 1.0 line is replacing. Until a stable 1.0.0 ships, treat `/pub/social/v1/` as a release candidate, not a stable contract. Data contract: [`app-specs.md`](app-specs.md).

### Nexus REST API: `/v0` is frozen, `/v1` is current

Upstream changed its wording on 2026-11-18 (pubky-nexus #1129, the pubky-social-specs migration). The [README](https://github.com/pubky/pubky-nexus/blob/main/README.md#-accessing-the-api) no longer calls `/v0` "unstable". It now says:

> - **`/v1`** is the current API, read by the `social/v1` clients. Every new feature lands here.
> - **`/v0`** is **frozen**: fixes only, no new routes or fields. It serves the clients that have not moved to `/v1` yet and goes away once they all have; that date is open.

**Neither version is a stable contract.** `/v0` will be removed, with no date. `/v1` takes every new feature, and its clients follow the `social/v1` spec, which is still a [release candidate](#pubky-app-specs-is-a-v0-draft). The README promises compatibility for neither.

```js
const response = await fetch(
  "https://nexus.pubky.app/v0/stream/posts?limit=10",
);
const posts = await response.json();
```

*From the CI type-checked KB snippet ([developer-guide.ts](https://github.com/pubky/pubky-knowledge-base-v2/blob/main/snippets/js/src/developer-guide.ts), region `js_nexus_global_feed`), which still targets `/v0`. The snippet was type-checked and run read-only against live `nexus.pubky.app` (production, not a testnet) on 2026-12-01: 200 with a JSON array of 10 posts, each with `details`, `counts`, `tags`, `relationships`, `bookmark`, matching the `/v0` OpenAPI schema. `/v1/stream/posts?limit=10` also returned 200, but its items lack `bookmark`. The same route without a version segment returned **404**, as did `/v0/feeds/global`.*

- **The version segment is required.**
- **Match the API version to the spec your app uses.** `/v0` and the `/static` file routes go with clients on the released 0.x `pubky.app` layout. `/v1` goes with `social/v1` clients. Don't assume a `/v0` route or response shape exists under `/v1`: check each one in that version's OpenAPI document.
- **Version numbers don't track the API.** Production `/v0/info` and `/v1/info` report version `0.4.1` (commit `2e0b09bd`, the social-specs migration), `Cargo.toml` on `main` says 1.0.0, and the latest GitHub release is v0.3.1 (2025-02-20). Detect changes from the OpenAPI documents.
- Check every route against the spec before you use it. KB CI type-checks snippets but never runs them.
- Parse responses defensively, don't hardcode response shapes, and keep Nexus calls behind your own adapter.
- Source of truth: [nexus.pubky.app/swagger-ui](https://nexus.pubky.app/swagger-ui/) (staging: [nexus.staging.pubky.app/swagger-ui](https://nexus.staging.pubky.app/swagger-ui/)). Machine-readable specs: [`/api-docs/v0/openapi.json`](https://nexus.pubky.app/api-docs/v0/openapi.json), [`/api-docs/v1/openapi.json`](https://nexus.pubky.app/api-docs/v1/openapi.json) and [`/api-docs/static/openapi.json`](https://nexus.pubky.app/api-docs/static/openapi.json). `/api-docs/openapi.json`, without a version, is a 404. Endpoints: [`nexus-api.md`](nexus-api.md).

### The path layout below the roots is not stabilized

- **Only two storage roots exist:** `/pub/` and `/priv/` ([alpha, not for production, not encrypted from the operator](#priv-private-storage-alpha)). Reads and writes to any other root get **403**. Root access table and path rules, including the 409 file-vs-folder conflict: [`concepts.md`](concepts.md#storage-roots-and-access).
- **Paths below the roots are chosen by apps.** Domain-like folders (`/pub/my-new-app/`, `/pub/mapky.app/`, `/pub/bitkit.to/`) and cross-app protocol scopes (`/pub/paykit/`) are conventions, not a frozen contract. The social layout itself is moving from `/pub/pubky.app/` to `/pub/social/v1/` ([above](#pubky-app-specs-is-a-v0-draft)). See [`concepts.md`](concepts.md#scopes-and-data-layout).

## No private, encrypted, or guarded storage

For production, **no** private, encrypted, guarded or signed storage ships.

- The only private root is the `/priv` alpha below, and it is **access control, not encryption**.
- Scoped encryption keys (v0.16.0) deliver *keys* to apps. The homeserver still stores opaque bytes and encrypts nothing.

### `/priv` private storage (alpha)

**Released in `pubky-homeserver` v0.10.0 (2026-08-05) as a normal release, not a prerelease. It is ALPHA, NOT for production, and NOT encrypted from the operator.** The [v0.10.0 release notes](https://github.com/pubky/pubky-homeserver/releases/tag/v0.10.0) say: *"This feature is under active development and should NOT be used in any production environment. Expect private data APIs to change or disappear as we actively iterate over different solutions."* No release through v0.18.0 lifts the alpha status, and no upstream doc on `main` repeats or lifts it.

Every mention of `/priv` in code, docs or answers must carry all three caveats:

1. **Alpha.** The API may change or be removed. Don't store data you can't afford to lose. Pubky Backup v0.6.0+ can keep a local, unencrypted copy after sign-in, but nothing can restore it ([Backup](#backup-restore-and-mirroring)).
2. **Not for production.**
3. **Access-controlled, not encrypted.** Upstream: *"a homeserver administrator can read and write all tenant data, including data under `/priv/`"*, and *"The admin event stream can include private events."* Never tell a user that `/priv` data is hidden from the operator.

**Upstream builds on `/priv` anyway. That is direction, not readiness.** Parent grants request `/priv/:rwe`, the pubky-social-specs release candidates store data under `/priv/social/v1/` (and gate stable 1.0.0 on *"the homeserver `/priv/` tier is verified"*), and Pubky Backup v0.6.0 backs it up. None of these lifts the alpha status.

**Access.** Read and write both need a session for the storage owner whose capability covers the path; anonymous reads get **401**, wrong-tenant or under-scoped requests **403**. Full root table and capability syntax: [`concepts.md`](concepts.md#storage-roots-and-access) and [`auth.md`](auth.md#capabilities). Two gotchas:

- **The `e` (encryption-keys) capability grants no `/priv` access.** Request `r`/`w` on the `/priv/...` scope as well.
- `/priv/` is a separate namespace; existing `/pub/` data is not moved into it.

Details: [PRIVATE_STORAGE.md](https://github.com/pubky/pubky-homeserver/blob/main/docs/PRIVATE_STORAGE.md). Neither that doc nor the KB pages carry an alpha warning; don't infer stability from them.

**Gotcha: browsers may keep private file bodies on disk after sign-out (v0.18.0, #790).** Private file reads now carry `Cache-Control: private, no-cache`, and the homeserver sends no `Clear-Site-Data`. Upstream: *"After sign-out the copy is pure exposure on a shared machine until the browser evicts it."* Read private files with `cache: 'no-store'`, or clear the browser cache yourself. Full caching and `Vary` rules: [`concepts.md`](concepts.md#storage-roots-and-access).

**Version boundary.**

- Homeservers v0.9.x and earlier reject `/priv` writes.
- `@synonymdev/pubky` 0.9.3 and earlier type `Path` as `` `/pub/${string}` `` only, so `/priv` code won't type-check.
- From v0.10.0 through 0.18.0, `Path` is `` `/pub/${string}` | `/priv/${string}` `` and the homeserver accepts `/priv`.

**Alpha storage example.** The session needs a capability that covers `/priv/my-app/`, such as `/priv/my-app/:rw`. Upstream's only `/priv` storage snippet, verbatim from [PRIVATE_STORAGE.md L24-28](https://github.com/pubky/pubky-homeserver/blob/main/docs/PRIVATE_STORAGE.md); the repo's top-level `examples/` directory has no runnable `/priv` program:

```js
const path = "/priv/my-app/settings.json";
await session.storage.putJson(path, { theme: "dark" });
const settings = await session.storage.getJson(path);
```

*Last executed 2026-12-01 against a local testnet on `@synonymdev/pubky` 0.12.0 and 0.18.0, with a root `/:rw` session and with a scoped `/priv/my-app/:rw` grant session: both round trips returned `{"theme":"dark"}`, and an anonymous read got 401. The testnet homeserver was built from `main` at `ebc4e28` (0.18.0 plus unreleased commits), not a released v0.18.0 binary. 0.16.2 was last run on 2026-11-12. Fails to type-check on 0.9.3.*

**Gotcha: private events are silently excluded.**

- `GET /events/` returns public events only.
- `GET /events-stream` filters to `/pub/` when you omit `path`. Repeated `path` params form a union.
- A private stream needs **all** of:
  - exactly one `user`, equal to the session's own user
  - the session attached with `.session(session)` (without it: **401**)
  - an explicit `/priv/...` path
  - a read capability that covers every private path filter
- If a Bearer header is present, the homeserver ignores cookie auth. The legacy tenant-cookie fallback applies only to private, single-user streams sent directly to a homeserver.
- The cursor is `null` (start) or a **numeric event ID**. Since v0.18.0, legacy Base32 cursors get 400 ([above](#sdk-and-homeserver-0180)).

Verbatim JS example from [v0.10-migration/README.md L141-147](https://github.com/pubky/pubky-homeserver/blob/main/docs/v0.10-migration/README.md#event-stream-path-filters) (the Rust equivalent is just above it there):

```js
const stream = await pubky
  .eventStreamForUser(user, null)
  .session(session)
  .path("/priv/my-app/")
  .subscribe();
```

*Last executed 2026-12-01 against the same local testnet on `@synonymdev/pubky` 0.12.0 and 0.18.0, with `user = session.info.publicKey`, using both a root session and a scoped `/priv/my-app/:rw` session: it delivered the private `PUT` events with numeric cursors. Without `.session()` it failed with 401; with a session but no `path`, it returned 0 private events. The homeserver was built from `main` at `ebc4e28`, not a released v0.18.0 binary. `.session()` does not exist on 0.9.3.*

**Stream lifetime: revocation closes it today; bearer expiry closes it only on `main` (#876).**

- Released homeservers (since v0.10.0, #501) already close a private stream when the credential that opened it is revoked.
- On unreleased `main`, a private stream also closes when its bearer expires. It closes as a whole, public paths included, and *"ends without an error event"*. A bearer lasts at most an hour, and refreshing it does not extend an open stream, so a long-lived private subscriber must reconnect at least hourly; the session's `token_expires_at` gives the deadline.
- On a released v0.18.0 homeserver, a private stream outlives its bearer's expiry until it reconnects. Public-only and cookie streams are unaffected either way.
- Write private subscribers to treat a clean stream end as "reconnect with valid credentials and resume from the last cursor". That is correct on both behaviours.

**Sources and their status.**

- Cite the v0.10.0 release notes for `/priv` status.
- The KB [private-storage.md](https://github.com/pubky/pubky-knowledge-base-v2/blob/main/src/content/docs/private-storage.md) correctly says private storage *"controls who can access the data; it does not encrypt it"*. Neither it nor [security-model.md](https://github.com/pubky/pubky-knowledge-base-v2/blob/main/src/content/docs/security-model.md) calls it alpha.
- pubky-ai-kit still lists "private app storage roots" as planned. That list predates v0.10.0; the `/priv` alpha supersedes it.

### Still planned

None of these ships as a general or production primitive:

- **Encrypted data:** end-to-end encryption where the homeserver stores ciphertext *as a storage feature*.
- **Guarded data:** access-controlled storage as a general primitive. The `/priv` alpha is the only form of it.
- **Signed data:** data signing as a general primitive.

Source for "planned": [pubky-ai-kit `pubky-dev-context.md` L1300](https://github.com/pubky/pubky-ai-kit/blob/5654d0d272189aee00cd8e11c1ecb45dcc09a04a/pubky-dev-context.md#L1300), the only upstream source that lists these as planned primitives. The [KB security model](https://github.com/pubky/pubky-knowledge-base-v2/blob/main/src/content/docs/security-model.md) describes today's state, not a roadmap: *"`/priv/` adds access control; it does not provide encryption or key management"*, and *"Applications can encrypt content before uploading it and manage decryption keys themselves."*

### Scoped encryption keys (shipped, key delivery only)

Shipped in SDK v0.16.0 (#668). SDK usage: [`auth.md`](auth.md#scoped-encryption-keys).

- **How it works.** The app requests the `e` action on storage scopes with signed approvals: JS `"/pub/chat/:rwe"` with `approvalFormat: "signedApprovalV1"`, or Rust `.encryption_keys(...)` with `GrantApprovalFormat::SignedApprovalV1`. The signer derives keys from the user's identity secret (HKDF-SHA-256) and sends them inside an HPKE-encrypted approval.
- **What it is not.** Upstream: *"The SDK delivers keys; it doesn't encrypt content for you."* The app picks the cipher and ciphertext format, generates a **fresh nonce for every encryption**, and **binds each ciphertext to its resource** (for example, the path as AEAD associated data) so ciphertext can't be swapped between paths. The homeserver stores opaque bytes, and everything under `/pub` stays publicly readable.
- **The signer may narrow scopes or decline `e`.** Check which scopes were approved before you derive keys. `encryptionKeys` is `undefined` for bare grants.
- Request code: [Rust SDK README](https://github.com/pubky/pubky-homeserver/blob/main/pubky-sdk/README.md#request-encryption-keys), [JS SDK README](https://github.com/pubky/pubky-homeserver/blob/main/pubky-sdk/bindings/js/pkg/README.md#request-encryption-keys). The JS README uses `keys` (including `keys.free()` in `finally`) without checking for `undefined`, which throws a `TypeError` on bare grants. Add the check.

Security caveats ([scoped-encryption-keys.md](https://github.com/pubky/pubky-homeserver/blob/main/docs/scoped-encryption-keys.md)). Surface these whenever you use the feature:

- **Keys are permanent.** They derive from the identity secret, so revoking or expiring the grant doesn't take them back. There is no rotation and no forward secrecy.
- **`e` on `/` hands the app every key the user will ever have.** Request the narrowest scope.
- **`e` and `r`/`w` are independent.** `e` grants no storage access, and `r`/`w` deliver no keys.
- **Keys are symmetric and don't authenticate writers.** Anyone who holds the key can produce valid ciphertext.
- **Metadata stays public.** Filenames and directory structure are visible. Renaming a file changes its per-file key.
- **Rollout order:** older homeservers reject any grant containing `e`, so upgrade homeservers first, then signers, then apps.
- **`browserSessionStore.save()` stores the keys as plaintext in IndexedDB.** Upstream: *"IndexedDB is the trust boundary: any script on the same origin, or anyone with a copy of the browser profile, can read the saved keys."*

**Unreleased:** key delivery through a parent-grant holder, which makes that holder a key holder too. See the key-custody warning [above](#unreleased-on-main-after-v0180).

### App-side ciphertext is your own crypto

An app may store ciphertext it produced as opaque bytes. Even with keys from scoped encryption keys, this is the app's own cryptography, not a Pubky storage feature, and the app owns its security:

- **Use a vetted, audited AEAD** (for example, WebCrypto AES-GCM or an audited AEAD crate). Never hand-roll primitives or constructions.
- **Use a fresh nonce for every encryption, and bind each ciphertext to its path** via associated data.
- **Assume the ciphertext is exposed.** Under `/pub` it is world-readable; under `/priv` the operator can read it.
- **Metadata leaks.** Paths, sizes, write timing and event-stream entries stay visible, and fixed paths can be listed.

Worked example of client-side ciphertext over `/pub`, with its path-listing pitfalls: [`advanced-messaging-payments.md`](advanced-messaging-payments.md).

## Backup, restore, and mirroring

**Pubky Backup is the only shipped backup tool.** It is a desktop app (Rust core + Tauri) that keeps a **local, one-way copy** of one or more users' data, with zip snapshots. Data lives in `~/.pubky-backup` (override: `PUBKY_BACKUP_DATA_DIR`, v0.6.0+). **Latest release: v0.7.0** (2026-11-24), which only moves sign-in to the Keys page and shrinks the window. The feature release was [v0.6.0](https://github.com/pubky/pubky-backup/releases/tag/v0.6.0) (2026-11-19). v0.7.0 builds against `pubky` v0.16.1. Source: [pubky-backup](https://github.com/pubky/pubky-backup) ([releases](https://github.com/pubky/pubky-backup/releases), [core README](https://github.com/pubky/pubky-backup/blob/v0.7.0/src-tauri/pubky-backup-core/README.md)).

**What a released build backs up (v0.6.0+):**

| Key's sign-in state | Backed up |
| :-- | :-- |
| `SignedOut` (default) | `/pub` |
| `SignedIn` (Pubky Ring approved read access to `/priv`) | `/pub` and `/priv` |
| `SessionExpired` | falls back to `/pub` only |

- The sign-in request asks only for read access to `/priv`, and the key's secret never leaves the signer app. If the owner approves without that access, the sign-in fails.
- **The local `/priv` copy is plaintext.** Upstream: *"Backed-up private data is stored unencrypted under `keys/<pubky>/data/priv/` and is included in snapshots, so protect the backup directory accordingly."*
- Backing up `/priv` doesn't make `/priv` production-ready. It is still [alpha](#priv-private-storage-alpha).
- v0.6.0 has one breaking change for `pubky-backup-core` integrators: the `Stopped` key status is gone (#76). Developer mode was also removed (#68).

**Mirroring is in the v0.6.0 release notes but NOT available in released builds.**

- Both v0.6.0 and v0.7.0 ship `const MIRRORING_ENABLED: bool = false;` ([`src-tauri/src/lib.rs`](https://github.com/pubky/pubky-backup/blob/v0.7.0/src-tauri/src/lib.rs#L36-L41)), with the comment *"Off until Pubky Ring can approve mirror requests."* Turning it on means editing the source and rebuilding.
- While it is off (core default, `BackupManagerConfig::mirroring`), `start_mirror` is refused with `MirrorFailed`, and every key reports `NotMirrored`.
- Even when on, it is a **client-driven copy of one key's backup** to a second homeserver where the key already has an account. Upstream: *"The key's own homeserver in PKDNS stays the same, so mirroring never moves the key's identity."* It is not homeserver-to-homeserver mirroring and not failover.

Never tell users that Pubky Backup, or anything else, can:

- **restore** data to a homeserver,
- **mirror** one homeserver to another, or fail over,
- do **cloud** backup,
- do **two-way sync**.

The v0.7.0 READMEs mention none of restore, cloud backup or two-way sync. pubky-ai-kit lists all of them, plus homeserver mirroring, as planned ([L1296-1300](https://github.com/pubky/pubky-ai-kit/blob/5654d0d272189aee00cd8e11c1ecb45dcc09a04a/pubky-dev-context.md#L1296-L1300)).

The KB agrees:

- *"Full Homeserver mirroring and seamless failover are still planned work."* ([censorship-resistance](https://github.com/pubky/pubky-knowledge-base-v2/blob/main/src/content/docs/censorship-resistance.md))
- *"Moving to another Homeserver still requires you to restore your files manually."* ([pubky-backup](https://github.com/pubky/pubky-knowledge-base-v2/blob/main/src/content/docs/pubky-backup.md))
- In the v0.10 [grant-auth guide](https://github.com/pubky/pubky-homeserver/blob/main/docs/v0.10-migration/grant-auth.md), *"Supports the upcoming homeserver mirroring"* describes a future plan.

**Migration (credible exit) is manual.** The KB: *"Restoring those files to another Homeserver requires a manual upload."* and *"To switch providers, copy your data to the new Homeserver and update the discovery record for your identity to point to it."* ([credible-exit](https://github.com/pubky/pubky-knowledge-base-v2/blob/main/src/content/docs/credible-exit.md)). To move a user, sign up on the new homeserver, re-upload the data yourself (for example, with the SDK), then update the user's PKARR record. See [`concepts.md`](concepts.md#trust-model-and-credible-exit).

## Shipped, with rough edges

- **Event streams.** Use them for indexing, backup, sync and watchers. **Don't poll or recursively list `/pub` trees** when a stream is available. Since v0.18.0, persist cursors only as numeric event IDs ([above](#sdk-and-homeserver-0180)). See [`concepts.md`](concepts.md#homeserver-write-vs-nexus-read).
- **Static website serving (v0.17.1+, #718).**
  - Files under `/pub/website/_/` are served for Host `<user-key>`, and files under `/pub/website/<label>/` for Host `<label>.<user-key>`. Upstream: *"The files stay ordinary public storage"*, so anyone can read them.
  - Operators can turn it off with `[drive] websites = false`. `/info` lists `websites` only when the homeserver serves sites, so feature-detect before relying on it.
  - Source: [WEBSITES.md](https://github.com/pubky/pubky-homeserver/blob/main/docs/WEBSITES.md); usage: [`concepts.md`](concepts.md#static-websites).
- **PostgreSQL-backed homeservers.** PostgreSQL holds homeserver metadata only. **Apps never connect to PostgreSQL; they see only the file API.** See [`concepts.md`](concepts.md#the-homeserver-model).
- **Cookie auth is deprecated, insecure, and has a removal date.**
  - Every website in a browser shares the same homeserver cookie, and with it the same permissions ([pubky-homeserver#520](https://github.com/pubky/pubky-homeserver/issues/520)).
  - The [v0.18.0 release notes](https://github.com/pubky/pubky-homeserver/releases/tag/v0.18.0): cookie auth *"has been deprecated since v0.10.0. From this release it only gets limited security maintenance, and it will be removed in August 2027."*
  - STORAGE_ADDRESSING_MIGRATION.md still groups cookie auth with the [legacy-removal review](#storage-transport-addressing-is-migrating) (earliest 2027-09-14). Treat the release notes' **August 2027** as the deadline.
  - Write new code with **grant auth** (v0.10+), and migrate existing cookie code now. See [`auth.md`](auth.md#session-lifecycle) and [`auth.md`](auth.md#deprecated-cookie-auth).

## Upstream sources of truth

- pubky-homeserver releases: [v0.10.0](https://github.com/pubky/pubky-homeserver/releases/tag/v0.10.0) (`/priv` alpha warning, auth breaking changes) · [v0.16.0](https://github.com/pubky/pubky-homeserver/releases/tag/v0.16.0) (scoped encryption keys, breaking) · [v0.17.1](https://github.com/pubky/pubky-homeserver/releases/tag/v0.17.1) (`HEAD` 405, websites) · [v0.18.0](https://github.com/pubky/pubky-homeserver/releases/tag/v0.18.0) (cursors, plain paths, cookie removal date) · [all releases](https://github.com/pubky/pubky-homeserver/releases) · [unreleased commits](https://github.com/pubky/pubky-homeserver/compare/v0.18.0...main)
- Homeserver docs: [PRIVATE_STORAGE.md](https://github.com/pubky/pubky-homeserver/blob/main/docs/PRIVATE_STORAGE.md) · [scoped-encryption-keys.md](https://github.com/pubky/pubky-homeserver/blob/main/docs/scoped-encryption-keys.md) · [STORAGE_ADDRESSING_MIGRATION.md](https://github.com/pubky/pubky-homeserver/blob/main/docs/STORAGE_ADDRESSING_MIGRATION.md) · [WEBSITES.md](https://github.com/pubky/pubky-homeserver/blob/main/docs/WEBSITES.md) · [grant-session-lifecycle.md](https://github.com/pubky/pubky-homeserver/blob/main/docs/grant-session-lifecycle.md) · [delegated-grants.md](https://github.com/pubky/pubky-homeserver/blob/main/docs/delegated-grants.md) (unreleased) · [openapi-client.yml](https://github.com/pubky/pubky-homeserver/blob/main/pubky-homeserver/openapi-client.yml) (tracks `main`, so it includes unreleased behaviour) · [v0.10 migration guide](https://github.com/pubky/pubky-homeserver/blob/main/docs/v0.10-migration/README.md)
- [docs.rs/pubky](https://docs.rs/pubky) · [npm @synonymdev/pubky](https://www.npmjs.com/package/@synonymdev/pubky)
- Nexus: [README, accessing the API](https://github.com/pubky/pubky-nexus/blob/main/README.md#-accessing-the-api) · [swagger-ui](https://nexus.pubky.app/swagger-ui/) · OpenAPI JSON [`/v0`](https://nexus.pubky.app/api-docs/v0/openapi.json) and [`/v1`](https://nexus.pubky.app/api-docs/v1/openapi.json)
- Social specs: [`main` README](https://github.com/pubky/pubky-social-specs/blob/main/README.md) (0.x, v0 draft) · [releases](https://github.com/pubky/pubky-social-specs/releases) (watch for a stable 1.0.0)
- [KB security model](https://github.com/pubky/pubky-knowledge-base-v2/blob/main/src/content/docs/security-model.md)
- pubky-backup: [releases](https://github.com/pubky/pubky-backup/releases) · [core README](https://github.com/pubky/pubky-backup/blob/v0.7.0/src-tauri/pubky-backup-core/README.md)
