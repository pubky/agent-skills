# Reference apps & starter templates

> Starting a new app? Read [new-project.md](./new-project.md) first. It owns intake, network choice and the version check. This file has the detail it links to.

Four open-source codebases show how real Pubky code is built, and two app-layer products (Locks, Pubky Market) show what gets built on top. **Start new web apps from `basic-pubky-app`.** pubky.app is also grant-only, but it is a large Next.js app with a local cache, an indexer dependency and a data model in mid-migration, so don't start from it. Explorer and workshop pin SDK 0.6.0, so check [version drift](#version-drift-check-before-copying-any-call) before you copy from them.

| Codebase | What it is | Architecture | SDK pin |
| :-- | :-- | :-- | :-- |
| [pubky-app-templates](https://github.com/pubky/pubky-app-templates) · [live previews](https://templates.pubky.org/) | `basic-pubky-app` (Vite + TS: Ring sign-in, shared browser sessions, `/pub` + `/priv` (alpha) storage, on-demand encryption authorization, optional account inspection, file locks, uploads, optional encrypted uploads with local key recovery, custom proofs, events) and `vite-starter` (no Pubky code) | Client ↔ homeserver, authenticated | `^0.18.0` |
| [pubky-app](https://github.com/pubky/pubky-app) (pubky.app) | The main social web app (Next.js) | Shared aggregator (Nexus) + local cache | `0.18.0` exact |
| [pubky-explorer](https://github.com/pubky/pubky-explorer) · <https://explorer.pubky.app> | Read-only browser for any user's `/pub` tree (Solid.js) | Client ↔ homeserver, unauthenticated | `^0.6.0` |
| [workshop](https://github.com/pubky/workshop) | Spanish teaching CLI, "De cero a Pubky" | Client ↔ homeserver, authenticated | `0.6.0` exact |

Shared concepts live elsewhere; link, don't restate:
- Identity, `pubky://` addressing, PKARR, write-vs-read split: [`./concepts.md`](./concepts.md).
- Data contract: [`./app-specs.md`](./app-specs.md). What has shipped: [`./shipped-vs-planned.md`](./shipped-vs-planned.md).
- Auth: [`./auth.md`](./auth.md). JS API: [`./sdk-js.md`](./sdk-js.md). Nexus reads: [`./nexus-api.md`](./nexus-api.md). Local testnet: [`./testing-and-testnet.md`](./testing-and-testnet.md).

> **Scope.** Many patterns below are **app choices, not protocol guarantees**: the Dexie cache, write compensation and retries, the `AppError` taxonomy, the template's encryption envelope, its grant-replacement rules and its error heuristics. The `/pub` path layout is not stabilized, the Nexus REST API is unstable, and pubky-app-specs is v0.x. **basic-pubky-app and pubky.app write `/priv`.** `/priv` is **alpha and not for production**: access-controlled, **not encrypted** (the homeserver operator can read it), no backup. See [`/priv` private storage (alpha)](./shipped-vs-planned.md#priv-private-storage-alpha). The template's encrypted uploads are the app's own crypto on top of scoped-key delivery, **not encrypted storage**, which is still [planned](./shipped-vs-planned.md#still-planned). Locks and Pubky Market are **application products**, not protocol primitives.

## Version drift: check before copying any call

Snapshot from 2026-12-01. Run `npm view @synonymdev/pubky dist-tags` yourself, as [new-project.md](./new-project.md#3-check-the-sdk-version-first) says.
- `@synonymdev/pubky`: `latest` = **0.18.0** (2026-11-09); nothing newer exists. Never install `alpha` (0.10.0-alpha.0) or `next` (0.6.0-rc.7); both are older than `latest`.
- Releases after 0.16.2: **0.17.1** (2026-10-26) and **0.18.0**. There is no 0.17.0 on npm.
- **SDK pins at the synced commits:**

| Codebase | `@synonymdev/pubky` |
| :-- | :-- |
| basic-pubky-app | `^0.18.0` (for a 0.x version npm's caret locks the minor, so `npm update` stays on 0.18.x) |
| pubky.app | `0.18.0` exact |
| KB snippets (CI type-check) | `0.18.0` exact |
| pubky-explorer | `^0.6.0` |
| workshop | `0.6.0` exact |

- To upgrade, read the [homeserver release notes](https://github.com/pubky/pubky-homeserver/releases), then edit the version in `package.json`. The templates repo has its own upgrade procedure in `.agents/skills/pubky-sdk-upgrade/SKILL.md` ([AGENTS.md](https://github.com/pubky/pubky-app-templates/blob/a9afa8e3d7ff/AGENTS.md)).
- **Upgrade all apps on one origin together.** Template README: *"Signed approvals use V2 browser records that older SDKs cannot safely share: upgrade every app sharing the origin and reload its open tabs together."* pubky.app and its embedded Shop share an origin and a saved grant record ([Pubky Market](#pubky-market-an-app-layer-example)).
- **Data-model packages:** `pubky-app-specs` `latest` = **0.8.1**; it is the contract this skill documents ([`./app-specs.md`](./app-specs.md)). `pubky-social-specs` has `latest` = `next` = **1.0.0-rc.2** (2026-11-18): a **release candidate** tagged `latest`, which pubky.app now uses ([details](#data-model-pubky-social-specs-1x-release-candidate)). `@synonymdev/locks-sdk` `latest` = 0.1.0.
- **0.17.1, for apps** ([notes](https://github.com/pubky/pubky-homeserver/releases/tag/v0.17.1)):
  - Automatic grant-refresh failures are typed as `CredentialRefreshError` (#698).
  - `RequestError` exposes a category in `data.reason` (#717); see [Errors and uncertain writes](#errors-and-uncertain-writes).
  - `session.storage.putBlob(path, blob)` uploads a `Blob`/`File` without WASM copies (#667); `putBlobLocked(lock, body)` is its locked twin.
  - **Breaking:** `HEAD` now returns 405 on `/signup_tokens/{token}`, admin `/generate_signup_token` and both `/events-stream` endpoints. Use `GET`.
- **0.18.0 breaking changes, re-check copied code** ([notes](https://github.com/pubky/pubky-homeserver/releases/tag/v0.18.0)):
  - Legacy Base32 timestamp cursors are removed from `/events` and `/events-stream`; a non-numeric cursor gets 400. Discard any persisted legacy cursor.
  - **Storage paths are plain names.** JS `resource.path`, `toPubkyUrl()`, `list()` entries and `event.resource.path` are plain. Pass plain paths such as `/pub/app/My File 100%.txt`, never URL-encoded; the SDK encodes only the HTTP request ([KB `sdk.md`, "Storage paths"](https://github.com/pubky/pubky-knowledge-base-v2/blob/9b6ee9de312d/src/content/docs/sdk.md)). Files written by SDK 0.6–0.17 under names that HTTP escapes (e.g. `pub/my file.txt`) were stored as `pub/my%20file.txt` and must be read at that exact stored name. The template at `a9afa8e` is written for plain names ([uploads](#uploads-downloads-and-the-public-reader)).
  - New: `GET /account`, exposed in JS as `session.grant.account()` (`GrantSession` only; `Session` has no `account()`). It needs a root `/:r` scope, so a path-scoped session gets 403. The template shows it as an [opt-in example](#account-usage-and-quotas-opt-in-root-read).
  - New: grant links can require an expected identity (`expectedSigner`, link parameter `spk`): [`./auth.md`](./auth.md#require-a-specific-identity-spk). Both the template and pubky.app use it.
- Typings: [`pubky.d.ts` @ 0.18.0](https://unpkg.com/@synonymdev/pubky@0.18.0/pubky.d.ts) · [TypeDoc](https://pubky.github.io/pubky-homeserver/js-sdk-typedoc/).

| Legacy call (still in 0.18.0, `@deprecated`) | Use instead |
| :-- | :-- |
| `startCookieAuthFlow` | `startGrantAuthFlow` |
| `resumeCookieAuthFlow` | `resumeGrantAuthFlow` (or `resumeDelegatedGrantAuthFlow`) |
| `signinCookie()` / `signinCookieBlocking()` | `signin(clientId)` / `signinBlocking(clientId)` |
| `session.export()` | `GrantSession.exportLocalSecret()`, or `browserSessionStore` for delegated sessions |

- **Cookie auth is deprecated and has a removal date.** Don't use it in new code: [`./auth.md`](./auth.md#deprecated-cookie-auth).
- **`signin` / `signinBlocking` require a `clientId` string** (since 0.10.0). A 0.6.0-style call with no argument fails in strict TypeScript.
- **`signup()` returns `void` on 0.10+.** Call `signin(clientId)` after it; never use its result as a session.
- SDK error names: [`./sdk-js.md`](./sdk-js.md#error-handling).
- **The KB is current with 0.18.0.** Its snippets are type-checked against `@synonymdev/pubky` 0.18.0, and [KB `sdk.md`](https://github.com/pubky/pubky-knowledge-base-v2/blob/9b6ee9de312d/src/content/docs/sdk.md) documents the JS lock helpers (`SessionStorage.lock`), plain storage paths, direct `Blob`/`File` uploads, and the rule that *"A timed-out write may already have committed, so check retry safety before repeating it."*

**Don't ship the React `PubkyProvider` from [pubky-ai-kit](https://github.com/pubky/pubky-ai-kit/blob/5654d0d27218/pubky-dev-context.md).** It is pre-0.10 code that holds the user's keys:
- It calls `pubky.signer(keypair).signin()` with no `clientId` (L1184).
- It saves the deprecated `next.export()` to `localStorage` under `pubky_session` (L1157, L1185).
- It hardcodes `Pubky.testnet()` (L1160).
- Its `usePubkySpecs` / `PostCreator` example (L593-640) uses `PubkyAppPostKind.Short` without importing it.

Use basic-pubky-app's grant flow (SDK 0.18.0) with `browserSessionStore` instead.

## Architecture: which codebase to copy

Source: [KB App Architectures](https://github.com/pubky/pubky-knowledge-base-v2/blob/9b6ee9de312d/src/content/docs/app-architectures.md) and [Indexing & Aggregation](https://github.com/pubky/pubky-knowledge-base-v2/blob/9b6ee9de312d/src/content/docs/indexing-and-aggregation.md). Concept: [`./concepts.md`](./concepts.md#homeserver-write-vs-nexus-read).

| Approach | Use when | Copy |
| :-- | :-- | :-- |
| Client ↔ homeserver | The app already knows which users and paths it needs (e.g. a personal bookmark tool) | basic-pubky-app; Explorer for public reads; workshop |
| Custom backend | The app needs search, feeds or relationships across many users. You must collect records, maintain indexes and serve queries yourself | None of these codebases. [Pubky Market](#pubky-market-an-app-layer-example) shows the shape: its own index plus a transaction service |
| Shared aggregator | Several clients need the same indexed data. Pick a service whose coverage and filtering policies suit the app | pubky.app (Nexus, [`./nexus-api.md`](./nexus-api.md)) |

- **Writes always go to the user's homeserver**, whichever read approach you pick. You can combine approaches, optionally with a local cache as pubky.app does.
- **An index is a derived view.** It doesn't replace the homeserver records, and an instance returns only data within its coverage and policies. Aggregation, indexing and an API are responsibilities, not a required set of services.
- **Indexed results lag behind writes.** Decide per screen whether that lag is acceptable, especially right after the user publishes.

## pubky-app-templates

Pick one template; both commands write to `my-pubky-app`, so running both in one directory makes the second abort (*"destination directory is not empty"*).

```bash
npx tiged pubky/pubky-app-templates/basic-pubky-app my-pubky-app
# or, for the empty Vite shell:
npx tiged pubky/pubky-app-templates/vite-starter my-pubky-app
```

<sub>Source: [root README, "Templates"](https://github.com/pubky/pubky-app-templates/blob/a9afa8e3d7ff/README.md#templates). Then `cd my-pubky-app && npm install && npm run dev`. Executed with tiged 2.12.8: each command scaffolds a tree identical to `a9afa8e`, and `npm ci` succeeds in the basic app.</sub>

- Pinned at [`a9afa8e`](https://github.com/pubky/pubky-app-templates/commit/a9afa8e3d7ff) (2026-11-24). The SDK adoption commit is `325dbd1`, "Adopt Pubky SDK 0.18 with on-demand encryption authorization (#74)".
- Both templates need Node `^20.19.0 || >=22.12.0` and use `typescript ~7.0.2`, `vite ^8.3.8`.
- **Live previews are at <https://templates.pubky.org/>**: [mainnet](https://templates.pubky.org/mainnet/basic-pubky-app/), [testnet](https://templates.pubky.org/testnet/basic-pubky-app/) and [vite-starter](https://templates.pubky.org/vite-starter/). The old `pubky.github.io/pubky-app-templates` URLs return 404. Both basic-app previews are production builds, so they offer **Pubky Ring sign-in only**; the testnet build connects to a testnet on the visitor's machine.
- The KB [Developer Guide](https://pubky.org/developer-guide/) is the tutorial. The old `/explore/pubkycore/getting-started/` URL (still linked from the template README) redirects there.
- Upstream intent ([AGENTS.md](https://github.com/pubky/pubky-app-templates/blob/a9afa8e3d7ff/AGENTS.md)): the templates demonstrate SDK usage through reusable functions. Copy functions, not the vanilla UI.

### vite-starter

A plain Vite + TypeScript shell with **no Pubky SDK**. `src/main.ts` only sets the text of `#app` to `'Vite Starter'`. The Developer Guide clones it, runs `npm install && npm install @synonymdev/pubky`, and replaces that line with the hello world below.

#### Hello world on vite-starter

```ts
import { Keypair, Pubky, PublicKey, setLogLevel } from "@synonymdev/pubky";

try {
  setLogLevel("info");
} catch (error) {
  console.warn(
    "Pubky log level must be set only once, before creating the client.",
    error,
  );
}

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
document.querySelector<HTMLDivElement>("#app")!.textContent = JSON.stringify(
  data,
  null,
  2,
);
```

<sub>Source: KB [`snippets/js/src/developer-guide.ts` L4-13, L16-50](https://github.com/pubky/pubky-knowledge-base-v2/blob/9b6ee9de312d/snippets/js/src/developer-guide.ts#L4-L50). KB CI type-checks it against SDK 0.18.0. Run against a local testnet on SDK 0.18.0 and 0.12.0 (signup, `signin`, `putJson`, `getJson` and a public read-back). **One change from upstream:** upstream logs `signer.publicKey.z32()`, but human-facing output should use `toString()` (`pubky<z32>`); see [key formats](./concepts.md#public-key-string-formats). The homeserver key is the fixed local-testnet key.</sub>

- **`setLogLevel` works only once, and only before the client is created.**
- **Local testnet.** The Developer Guide starts one with [Pubky Docker](https://github.com/pubky/pubky-docker): `docker compose up homeserver -d`. Ports: `15411` PKARR relay, `15412` HTTP relay, `6286` homeserver ICANN HTTP, `6287` PubkyTLS, `6288` admin. Setup choices: [new-project.md](./new-project.md#5-get-the-network-running-and-the-user-an-account) and [`./testing-and-testnet.md`](./testing-and-testnet.md#standalone-local-testnet).
- **Creating an identity and signing up inside the app are dev-only shortcuts.** Real apps assume the user already has a homeserver account; send new users to separate onboarding (e.g. <https://pubky.app/onboarding/human>).
- On first signup the console may show a 404 for `http://localhost:15411/<user-public-key>`: the SDK checking for an existing PKARR record. If signup continues, ignore it.
- For production, replace `Pubky.testnet()` with `new Pubky()`. It resolves PKARR through the Mainline DHT and relays, and uses a public HTTP relay for auth.
- **Storage layout (KB):** put each independently edited record in its own file (e.g. `/pub/myapp/posts/001.json`). A write replaces everything at one path, so separate files mean smaller updates, lazy loading via listing, and fewer write conflicts.

### basic-pubky-app

A standalone app that uses homeservers directly as its data layer: Ring sign-in, shared browser sessions, public and private (alpha) storage, on-demand encryption authorization for the same identity, optional account usage and quota inspection, file locks, uploads, optional encrypted uploads with local key recovery, custom grant proofs, and event history with live updates.

**Not included:** key or recovery-phrase management (delegated to Pubky Ring), homeserver admin tools, and any aggregator or indexer.

- **Local testnet is the default.** `npm run dev` targets it; set `VITE_PUBKY_TESTNET=false` for mainnet.
- `npm test` (`node --test tests/*.test.js`) covers session persistence and cancellation, same-identity grant replacement, partial approvals, capability boundaries, account inspection, locks and storage, encryption and proof validation, plain filename handling, public resource validation and events. It needs no homeserver. One account-UI test asserts `en_US` number formatting, so run it with `LC_ALL=en_US.UTF-8` on other locales. `npm run build` runs `tsc && vite build`.

**File map**, for pruning ([README: "Keeping Only the Examples You Need"](https://github.com/pubky/pubky-app-templates/blob/a9afa8e3d7ff/basic-pubky-app/README.md#keeping-only-the-examples-you-need)):

| File | Role |
| :-- | :-- |
| `src/config.ts` | All app settings |
| `src/client.ts` | The SDK facade that every module shares |
| `src/pubky.ts` | Ring sign-in, permission requests, session save/replace/cleanup (`startRingAuthFlow`, `replaceSession`, `getPendingPermissionAuth`, `retrySessionCleanup`, `hasPendingSessionCleanup`, `discardSession`, type `PermissionRequest`) |
| `src/access.ts` | Capability and key checks (`hasStorageAccess`, `hasCapability`, `hasAccountAccess`, `encryptionScopes`, `hasEncryptionAccess`) |
| `src/storage.ts` | Note files and locks |
| `src/storage-tools-data.ts` | Uploads (plain and encrypted) and the public reader |
| `src/upload-filename.ts` | Plain upload-name validation and truncation, shared by uploads, listing and encryption path checks |
| `src/encryption.ts` | Template encryption envelope over scoped keys |
| `src/encryption-recovery.ts` (+ `-ui.ts`) | Offline decryption of a ciphertext download with saved keys |
| `src/account.ts` (+ `account-ui.ts`) | Optional account usage and quota inspection (Tools page) |
| `src/proofs.ts` (+ `proofs-ui.ts`) | Custom grant proofs: sign and verify |
| `src/events.ts` | Event history and live stream |
| `src/navigation.ts` | Links between the pages |
| `index.html` (input `app`), `public-reader.html` (`reader`), `tools.html` (`tools`) | The three rolldown inputs in `vite.config.js`. Tools holds message signing, encrypted-download recovery and account inspection. |

- **Keep only the public reader:** delete `index.html`, `tools.html`, `src/main.ts`, `src/tools.ts`, `src/app.ts` and `tests/browser-cache.test.js`; rename `public-reader.html` to `index.html`; in `vite.config.js` remove the `app` and `tools` inputs and set `reader: resolve(import.meta.dirname, 'index.html')`; remove the **Your files** and **Tools** entries from `src/navigation.ts`.
- **Remove the reader:** delete its files, its `vite.config.js` input **and** its entry in `src/navigation.ts`.
- **Remove an account-page example:** remove its panel, imports and event handlers together.

#### Config: `src/config.ts`

**Change `APP_CLIENT_ID` first.** The paths and capabilities derive from it. Capability syntax: [`./auth.md`](./auth.md#capabilities).

```ts
import { validateCapabilities } from '@synonymdev/pubky'
import type { Capabilities } from '@synonymdev/pubky'

export const APP_CLIENT_ID = 'template' as const
export type StorageSpace = 'public' | 'private'
export const APP_PATHS = {
  public: `/pub/${APP_CLIENT_ID}/`,
  private: `/priv/${APP_CLIENT_ID}/`,
} as const
export const APP_CAPABILITIES = validateCapabilities(
  `${APP_PATHS.public}:rw,${APP_PATHS.private}:rw`,
) as Capabilities

// Events contain resource metadata, not file contents. Bound incoming SSE payloads.
export const MAX_EVENT_BYTES = 8 * 1024

export const IS_TESTNET = import.meta.env.VITE_PUBKY_TESTNET !== 'false'
export const TESTNET_HOST = import.meta.env.VITE_PUBKY_TESTNET_HOST || undefined
export const HTTP_RELAY =
  import.meta.env.VITE_PUBKY_HTTP_RELAY?.trim() ||
  (IS_TESTNET ? `http://${TESTNET_HOST ?? 'localhost'}:15412/inbox/` : undefined)
export const STORAGE_NAMESPACE = import.meta.env.VITE_PUBKY_STORAGE_NAMESPACE?.trim() || undefined

export const SHOW_DEVELOPMENT_SIGNUP =
  import.meta.env.DEV && IS_TESTNET && import.meta.env.VITE_SHOW_DEVELOPMENT_SIGNUP !== 'false'

// Fixed homeserver public key used by Pubky's local testnet.
export const DEVELOPMENT_SIGNUP_HOMESERVER =
  'pubky8pinxxgqs41n4aididenw5apqp1urfmzdztr8jt4abrkdn435ewo'
```

<sub>Source: [`basic-pubky-app/src/config.ts` L1-29](https://github.com/pubky/pubky-app-templates/blob/a9afa8e3d7ff/basic-pubky-app/src/config.ts#L1-L29). Type-checked against SDK 0.18.0; needs Vite's `import.meta.env` types.</sub>

- **Initial sign-in requests only `rw` on the two app folders.** `e` (encryption keys, per space on `${APP_PATHS[space]}attachments/`) and root `/:r` (account inspection) are requested later, on demand, by replacing the grant: see [On-demand permissions](#on-demand-permissions-same-identity-grant-replacement). `e` and `r`/`w` are independent: [scoped encryption keys](./shipped-vs-planned.md#scoped-encryption-keys-shipped-key-delivery-only), [`./auth.md`](./auth.md#scoped-encryption-keys).
- **Every sign-in is a signed approval.** The flow always passes `approvalFormat: 'signedApprovalV1'`, even when the request has no `e` scope. So plain sign-in also needs a signer and homeserver that support signed approvals, and is subject to the [relay body limit](#relay-config). Signer support: [approval format](./auth.md#approval-format-bare-grant-or-signed-approval). Omitting `approvalFormat` (or passing `bareGrant`) selects a grant without an approval envelope, which cannot deliver `e` keys: if you drop it, drop the encrypted-upload example too.
- **The template requests `/priv` by default.** Before shipping to production, remove the `private` space and its capability: `/priv` is [alpha](./shipped-vs-planned.md#priv-private-storage-alpha). README: *"Private storage is access-controlled. Notes and ordinary uploads remain unencrypted, so the Homeserver operator can read them."* `/priv` can't be shared with selected people. The README carries no alpha warning.
- **`/priv` files can stay in the browser cache.** Homeserver 0.18 permits private-file browser caching with authorization and ETag revalidation (`private, no-cache`). Cached bytes may remain on disk after sign-out.
- Deleting a public file doesn't remove copies others already downloaded.
- `MAX_EVENT_BYTES` (8 KiB) bounds event payloads: an oversized payload stops the stream with an error.
- **Set `VITE_PUBKY_STORAGE_NAMESPACE` when several builds share one origin**, so their saved sessions stay separate.

```ts
import { Pubky } from '@synonymdev/pubky'
import { IS_TESTNET, TESTNET_HOST } from './config'

export const pubky = IS_TESTNET ? Pubky.testnet(TESTNET_HOST) : new Pubky()
```

<sub>Source: [`src/client.ts` L1-4](https://github.com/pubky/pubky-app-templates/blob/a9afa8e3d7ff/basic-pubky-app/src/client.ts#L1-L4). Type-checked against SDK 0.18.0. Create one facade per app.</sub>

#### Relay config

**Testnet is the default.** Mainnet is selected only by the exact string `VITE_PUBKY_TESTNET=false`, because the check is `!== 'false'`.

| Condition | HTTP (auth) relay passed as `relay` to `startGrantAuthFlow` |
| :-- | :-- |
| `VITE_PUBKY_HTTP_RELAY` is set (non-empty after trimming) | That URL |
| otherwise, testnet | `http://${VITE_PUBKY_TESTNET_HOST ?? 'localhost'}:15412/inbox/` |
| otherwise, mainnet | `undefined`, so the SDK's default HTTP relay applies |

- `VITE_PUBKY_TESTNET_HOST` feeds both `Pubky.testnet(host)` and the testnet relay URL, so setting a LAN host changes both.
- **Sign-in can silently stall on a local testnet.** Local testnet relays cap approval bodies at **2 KiB** by default. A signed approval can get **HTTP 413 at the signer** while the app keeps waiting. Every sign-in in the template is a signed approval, so this affects plain sign-in too. Run a relay with a larger limit (the README's test procedure says at least 16 KiB), point `VITE_PUBKY_HTTP_RELAY` at its inbox URL, and point the app and the signer at the same relay and network. An app can't change a remote relay's limit. Details: [`./auth.md`](./auth.md#relays), [homeserver relay limits](https://github.com/pubky/pubky-homeserver/blob/v0.18.0/docs/scoped-encryption-keys.md#relay-limits).

```bash
http-relay --max-body-size 16384
```

<sub>Source: [template README, "Quick Start"](https://github.com/pubky/pubky-app-templates/blob/a9afa8e3d7ff/basic-pubky-app/README.md#quick-start). Install with `cargo install http-relay` (0.8.1). Executed: the relay accepts a 16384-byte body and returns 413 at 16385; without the flag the default is 2048. **It listens on `127.0.0.1:8080`, not the testnet's 15412**, so set `VITE_PUBKY_HTTP_RELAY=http://127.0.0.1:8080/inbox/` and point the signer at the same relay.</sub>

- **The HTTP relay (auth) and the PKARR relays (identity resolution) are separate settings.** The template sets no PKARR relays, so `new Pubky()` uses the defaults. To set them yourself, as pubky.app does:

```ts
  const client = new Client({
    pkarr: {
      relays: ["https://pkarr.pubky.org"],
    },
  });

  const pubky = Pubky.withClient(client);
```

<sub>Source: KB [`developer-guide.ts` L68-74](https://github.com/pubky/pubky-knowledge-base-v2/blob/9b6ee9de312d/snippets/js/src/developer-guide.ts#L66-L76). Type-checked against 0.18.0 (KB CI and this sync); constructs on 0.6.0, 0.12.0 and 0.18.0. A custom HTTP relay is the grant flow's `relay` option, shown in KB [L53-63](https://github.com/pubky/pubky-knowledge-base-v2/blob/9b6ee9de312d/snippets/js/src/developer-guide.ts#L52-L64).</sub>

#### Sign-in with Pubky Ring (grant flow)

`startRingAuthFlow(options)` first builds a request `context` (see [On-demand permissions](#on-demand-permissions-same-identity-grant-replacement); for a first sign-in it is `{ purpose: 'signin', capabilities: APP_CAPABILITIES }`), then checks `pubky.browserSessionStore.isAvailable()` (needs a secure context, IndexedDB and Web Locks), then resumes a matching pending flow from `sessionStorage` if one exists. Otherwise it starts a new flow:

```ts
  const flow = await pubky.startGrantAuthFlow(
    context.capabilities as Capabilities,
    AuthFlowKind.signin(),
    {
      clientId: APP_CLIENT_ID,
      relay: HTTP_RELAY,
      approvalFormat: 'signedApprovalV1',
      ...(context.expectedSigner ? { expectedSigner: context.expectedSigner } : {}),
    },
  )
  let saved: string
  try {
    if (!isCurrent()) throw ringAuthCanceledError()
    try {
      saved = JSON.stringify({ mode: 'delegated', state: flow.saveDelegated(), context })
    } catch (error) {
      if (!isErrorNamed(error, 'ClientStateError') || !errorText(error).includes('not delegated'))
        throw error
      saved = JSON.stringify({ mode: 'local', state: flow.saveLocal(), context })
    }
    // Contains a relay secret (and a PoP secret for the local fallback). Keep it
    // tab-scoped and never log it or copy it into permanent application storage.
    sessionStorage.setItem(PENDING_AUTH_KEY, saved)
  } catch (error) {
    flow.free()
    throw error
  }
  return awaitRingApproval(flow, saved)
```

<sub>Excerpt: [`src/pubky.ts` L127-154](https://github.com/pubky/pubky-app-templates/blob/a9afa8e3d7ff/basic-pubky-app/src/pubky.ts#L127-L154). Type-checked against SDK 0.18.0; not run against a signer. `PENDING_AUTH_KEY` is `${SESSION_KEY}:pending-auth`. Why delegated first, then local: [`./auth.md`](./auth.md#resume-after-reload-or-restart). Show `flow.authorizationUrl` as a QR code, a clickable link and a **Copy link** button. URL format: [`./auth.md`](./auth.md#pubkyauth-deep-links).</sub>

- **Fall back to `saveLocal()` only on `ClientStateError` containing "not delegated".** Re-throw everything else.
- **`expectedSigner` is set only for permission upgrades**, never for a first sign-in.
- **Expect a narrowed grant.** The signer may approve fewer folders or actions. A read-only grant allows listing, downloads and events with editing disabled. Gate every action on the session's actual capabilities ([capability checks](#capability-and-key-checks)).

**Resume and cleanup rules:**
- **The pending record is `{ mode: 'delegated' | 'local', state, context }`.** Resume it only if the saved `context` matches the current request on `purpose`, `capabilities`, `sessionId`, `expectedSigner`, `encryptionSpace` and `account`. A record with no `context` (older template versions) matches only a first sign-in. On a mismatch, clear the record and start fresh. Source comment: *"A first sign-in and an account-bound permission request must never resume one another."*
- **Resume:** for `mode === 'delegated'`, `await pubky.resumeDelegatedGrantAuthFlow(state)` (async). For `'local'`, `pubky.resumeGrantAuthFlow(state)` (sync). `options.fresh` deletes the pending record first.
- **After a failed resume, clear the pending record only for a `SyntaxError`, an invalid-saved-session error or an expired-auth error.** Re-throw transient storage and network errors so the link stays resumable.
- **Keep pending state only in tab-scoped `sessionStorage`.** Never in `localStorage` or logs: it holds the relay secret, and for local flows the PoP secret too.
- **Cancel and suspend reject immediately.** `awaitApproval` is `Promise.race([approval, cancellation]).finally(release)`. `cancel()` abandons the flow and deletes the pending link. `suspend()` stops this page's waiter but keeps the resumable state. If an abandoned flow is approved late, its session is discarded, which revokes the unused approval.
- **Detect expiry by the exact message.** A proxy's 504 is not expiry, so the authorization can still be resumed:

```ts
function isExpiredAuthError(error: unknown) {
  // The SDK reports relay expiry as AuthenticationError. Request errors such as
  // a proxy's 504 Gateway Timeout leave the pending authorization resumable.
  return (
    isErrorNamed(error, 'AuthenticationError') &&
    errorText(error).toLowerCase().includes('auth request has expired or was cancelled')
  )
}
```

<sub>Source: [`src/pubky.ts` L596-603](https://github.com/pubky/pubky-app-templates/blob/a9afa8e3d7ff/basic-pubky-app/src/pubky.ts#L596-L603). Type-checked against 0.18.0; the matched string is present in the 0.18.0 SDK binary. pubky.app matches the same string exactly: `Authentication error: The provided auth request has expired or was cancelled.` Message matching can break between SDK versions: re-check it on every SDK bump.</sub>

**Testing without a phone** ([KB Developer Guide](https://github.com/pubky/pubky-knowledge-base-v2/blob/9b6ee9de312d/src/content/docs/developer-guide.md)): use the [Pubky Ring Simulator](https://simulator.pubkyring.app).
1. In the template, click **Copy link**.
2. In the simulator, choose **Shortcut** mode and paste the link into *Auth link*. It creates an identity, signs it up on the local homeserver and approves the request.
3. The template is already polling, so it signs in on its own.

**Regular** mode lets you create or pick identities yourself; use it to test same-identity reauthorization. The hosted simulator connects to `localhost`, so your browser may ask for local-network access. If the app keeps waiting after approval, suspect the [2 KiB relay limit](#relay-config).

#### On-demand permissions (same-identity grant replacement)

The template never widens a session in place. To add a permission it runs a second signed grant flow bound to the current identity, validates the result, selects the new session and then revokes the old grant. API and link semantics: [require a specific identity (`spk`)](./auth.md#require-a-specific-identity-spk).

| `PermissionRequest` | UI action | Adds to the request |
| :-- | :-- | :-- |
| `{}` | **Request missing storage access** (inside *Granted permissions*, shown only when an app folder lacks `rw`) | Nothing new: asks again for `APP_CAPABILITIES` |
| `{ encryptionSpace }` | **Authorize encrypted uploads** (when *Encrypt this upload* is ticked and the folder has no keys) | `${APP_PATHS[space]}attachments/:e` |
| `{ account: true }` | **Authorize account inspection** (Tools page) | Root `/:r` |

```ts
function authContext(options: RingAuthOptions): PendingAuthContext {
  const { session, encryptionSpace, account } = options
  if (!session && (encryptionSpace || account))
    throw new Error('Sign in before requesting additional permissions.')
  if (!session) return { purpose: 'signin', capabilities: APP_CAPABILITIES }
  const sessionId = getSessionId(session)
  if (!sessionId || getSavedSessionId() !== sessionId) throw ringAuthCanceledError()
  const additions = [...APP_CAPABILITIES.split(','), ...session.info.capabilities]
  if (encryptionSpace) additions.push(`${APP_PATHS[encryptionSpace]}attachments/:e`)
  if (account) additions.push('/:r')
  const capabilities = validateCapabilities([...new Set(additions)].sort().join(','))
  return {
    purpose: 'permissions',
    capabilities,
    sessionId,
    expectedSigner: session.info.publicKey.z32(),
    ...(encryptionSpace ? { encryptionSpace } : {}),
    ...(account ? { account: true } : {}),
  }
}
```

<sub>Source: [`src/pubky.ts` L157-176](https://github.com/pubky/pubky-app-templates/blob/a9afa8e3d7ff/basic-pubky-app/src/pubky.ts#L157-L176). Type-checked against 0.18.0; the template's mocked-SDK tests (201) pass.</sub>

- **Request the union, not the delta.** The new request carries `APP_CAPABILITIES`, everything the session already holds, and the addition; then it is deduplicated, sorted and re-validated. A replacement that omits an existing permission is rejected below.
- **`expectedSigner` takes the raw z32 (`publicKey.z32()`) or `pubky<z32>`.** Set it only when the app already knows the user. Signers approve with that key or refuse, and the flow rejects an approval from any other key. Sign-up flows reject it; switching accounts needs a flow without it.
- **Accept the replacement only if every check passes** (`replaceSession` → `validateReplacement`, [L287-355](https://github.com/pubky/pubky-app-templates/blob/a9afa8e3d7ff/basic-pubky-app/src/pubky.ts#L287-L355)). Otherwise `discardSession(candidate)` revokes the unused approval, and the error ends *"Your current session was kept."*
  1. Same identity: `candidate.info.publicKey.z32() === previous.info.publicKey.z32()`.
  2. Every previous capability is still covered (`hasCapability`).
  3. Every previous encryption scope is still covered by an equal scope or a `/`-terminated prefix scope.
  4. If `encryptionSpace` was requested: keys for that space's `attachments/` folder **and** `rw` on the space.
  5. If `account` was requested: root read (`hasAccountAccess`).
  6. For a plain storage request: `rw` on every `APP_PATHS` folder.
- **Order on success: save and select the new session, then revoke the old grant.** The old record is marked for revocation *before* the pointer switches (*"A lost tab must not leave the old grant silently authorized"*). A failed cleanup stays tracked across reloads, can be retried (`retrySessionCleanup`), and doesn't undo the new authorization.
- **A replacement must be a new grant.** If the SDK returns the same record id as the session being replaced, the template throws *"Authorize a new grant to change permissions. Your current session was kept."*
- **Never fall back.** Ring can decline or approve less; then the app keeps the previous session. Ordinary storage stays usable while waiting or after canceling. README: *"No plaintext is uploaded as a fallback."*
- **Reload behavior.** `getPendingPermissionAuth(session)` resumes a permission flow after a reload only when it is bound to the exact saved account and grant. The selected upload and note draft survive a successful authorization within the page; a full reload can't restore the browser's selected file.
- **Sign-out cancels any in-flight permission flow first**, so a late approval never replaces a session being signed out.

**Test it locally** ([README procedure](https://github.com/pubky/pubky-app-templates/blob/a9afa8e3d7ff/basic-pubky-app/README.md#test-the-new-authorization-flow-locally)). You need a disposable Ring-managed identity on a local testnet whose homeserver, SDK and signer support signed approvals and scoped encryption keys, and a relay with the [larger body limit](#relay-config).

```bash
npm ci
VITE_SHOW_DEVELOPMENT_SIGNUP=false npm run dev -- --host 127.0.0.1 --port 4321
```

<sub>Source: template README, "Test the New Authorization Flow Locally". Executed on a fresh scaffold: the dev server serves `http://127.0.0.1:4321/` and the env var reaches `import.meta.env`. The Ring steps below were not exercised.</sub>

1. Open `http://127.0.0.1:4321/` and sign in through Ring or the Ring Simulator. *Granted permissions* should show the two `rw` scopes, without `e` or root access.
2. Pick a file named `café 100%.txt`, tick **Encrypt this upload**, choose **Authorize encrypted uploads**, and approve with the same identity.
3. Expected: a different identity is rejected; canceling or declining `e` keeps the existing access and the selected file; a reload while pending resumes the authorization, but the file must be reselected.

#### Session persistence and sign-out

Browser store API: [`./auth.md`](./auth.md#persist-and-restore) and [`./sdk-js.md`](./sdk-js.md#session). The store needs HTTPS or localhost.

- **Save the session before making authenticated requests, and store only the opaque `stored.id` in `localStorage`** (from `browserSessionStore.save(session)`). The key is `SESSION_KEY` = `${STORAGE_NAMESPACE}:${APP_CLIENT_ID}:session`, or `${APP_CLIENT_ID}:session` with no namespace. The app remembers one session per namespace.
- **Select a session under a Web Lock:** ``navigator.locks.request(`${SESSION_KEY}:selection`)``, calling `browserSessionStore.restore(stored.id)` again before writing the pointer. The template wraps the lock callback's result in `{ok, value | error}` because Firefox can report a rejected lock callback as uncaught even when `request()` is caught.
- **Track pending revocations** as `${SESSION_KEY}:pending-revocation:<id>` keys. A replaced grant gets the value `'replaced'`; any other abandoned approval gets `'1'`. `restoreSavedSession` retries cleanup first, but tolerates a failure when a session is selected and every pending marker is `'replaced'`: a stuck old grant must not block the new one.
- **Sign-ins superseded by another tab are revoked**; if that cleanup fails, the same recovery action retries it without replacing the selected session.
- `.free()` each `StoredSessionInfo` handle.
- **Sign-out:** `await session.signout()`, then delete the `localStorage` pointer. **If remote sign-out fails, keep the SDK record:** it holds the pending-revocation marker and blocks authenticated requests until a retry succeeds. **Deleting a local session record alone does not revoke a grant.**
- **Sign-out also deletes saved encryption keys** for that record; a ciphertext download is not a key backup (see [Encrypted uploads](#encrypted-uploads-app-side-crypto)).
- **Cross-tab sync:** listen for the window `pubky-session-changed` `CustomEvent` (`detail.action` is `'removed'` with a string `id`, or `'cleared'` with `id: null`), and for `storage` events on `SESSION_KEY`. Treat `pubky-session-changed` as an SDK implementation detail and re-check it on every SDK bump. Tabs: [`./auth.md`](./auth.md#multiple-browser-tabs-0150).

**Choose which restore errors mean "forget the saved session":**

```ts
function isInvalidSavedSessionError(error: unknown) {
  // SDK 0.15 also wraps browser coordination failures as AuthenticationError.
  // Keep those records for retry; revoked sessions are reported explicitly as
  // ClientStateError ("Browser session is no longer valid.").
  return (
    isErrorNamed(error, 'InvalidInput') ||
    (isErrorNamed(error, 'ClientStateError') &&
      /Stored Pubky session not found:|Invalid stored session record:|Browser session was signed out\.|Browser session is no longer valid\.|Stored session identity does not match its grant\.|Delegated grant key public key does not match saved (session|flow)\./.test(
        errorText(error),
      ))
  )
}
```

<sub>Source: [`src/pubky.ts` L605-616](https://github.com/pubky/pubky-app-templates/blob/a9afa8e3d7ff/basic-pubky-app/src/pubky.ts#L605-L616). Type-checked against 0.18.0. Every alternative except `Invalid stored session record:` appears in the 0.18.0 SDK binary; that one never matches on 0.18.0, so don't rely on it. **Don't** forget a session on a bare `AuthenticationError`. For comparison, pubky.app on SDK 0.18 treats exactly these `ClientStateError` messages as terminal: `Browser session was signed out.`, `Browser session is no longer valid.`, `Unsupported stored session version.`, `/^Delegated grant key not found: .+$/` and ``Stored Pubky session not found: ${id}``; other `ClientStateError`s include retryable storage failures.</sub>

#### Capability and key checks

**Check the session's capabilities before every storage call.** Writes need `rw`; reads (listing, downloads) need only `r`:

```ts
export function hasStorageAccess(session: Session, space: StorageSpace, actions = 'rw') {
  return hasCapability(session, APP_PATHS[space], actions)
}

/** Test an approved capability without widening a file scope into a directory. */
export function hasCapability(session: Session, path: string, actions: string) {
  const capabilities = session.info.capabilities
  return [...actions].every((action) =>
    capabilities.some((capability) => {
      const separator = capability.lastIndexOf(':')
      const scope = capability.slice(0, separator)
      const actions = capability.slice(separator + 1)
      return (
        separator > 0 &&
        actions.includes(action) &&
        (scope.endsWith('/') ? path.startsWith(scope) : path === scope)
      )
    }),
  )
}

export function hasAccountAccess(session: Session) {
  return hasCapability(session, '/', 'r')
}
```

<sub>Source: [`src/access.ts` L4-27](https://github.com/pubky/pubky-app-templates/blob/a9afa8e3d7ff/basic-pubky-app/src/access.ts#L4-L27). Type-checked against 0.18.0. A scope ending in `/` matches by prefix; any other scope must match exactly. Every requested action letter must be granted by some capability.</sub>

**An `e` capability string does not prove keys were delivered.** Read the actual key scopes from the grant, and free both WASM handles:

```ts
/** A storage capability alone does not deliver encryption keys. */
export function encryptionScopes(session: Session) {
  const grant = session.grant
  let keys: EncryptionKeys | undefined
  try {
    keys = grant?.encryptionKeys
    return keys ? [...keys.scopes] : []
  } finally {
    keys?.free()
    grant?.free()
  }
}

export function hasEncryptionAccess(session: Session, space: StorageSpace) {
  const path = `${APP_PATHS[space]}attachments/`
  return encryptionScopes(session).some((scope) => scope.endsWith('/') && path.startsWith(scope))
}
```

<sub>Source: [`src/access.ts` L29-45](https://github.com/pubky/pubky-app-templates/blob/a9afa8e3d7ff/basic-pubky-app/src/access.ts#L29-L45). Type-checked against 0.18.0.</sub>

#### Dev-only identity shortcut

```ts
export async function signupDevelopmentUser(homeserver: string) {
  if (!SHOW_DEVELOPMENT_SIGNUP) {
    throw new Error('Development identity creation is available only in development on testnet.')
  }
  const signer = pubky.signer(Keypair.random())
  const homeserverKey = PublicKey.from(homeserver.trim())

  try {
    await signer.signup(homeserverKey, null)
  } catch (error) {
    throw closedSignupError(error)
  }

  return signer.signin(APP_CLIENT_ID)
}
```

<sub>Source: [`src/pubky.ts` L58-72](https://github.com/pubky/pubky-app-templates/blob/a9afa8e3d7ff/basic-pubky-app/src/pubky.ts#L58-L72). Run against a local testnet on SDK 0.18.0 and 0.12.0: signup with a `null` token, then `signin(APP_CLIENT_ID)` returns a working root (`/:rw`) session; the flag gate throws when false.</sub>

- The **New identity** button appears only under `vite dev` on testnet. `VITE_SHOW_DEVELOPMENT_SIGNUP=false` hides it, and the function checks the same flag itself.
- It needs a homeserver with open signup (`signup_mode = "open"`).
- **It supplies no grant and no encryption keys, and its key is not in Ring.** So encrypted uploads, custom proofs and same-identity reauthorization all need a Ring-managed identity.
- **It holds a raw keypair in the browser. Never ship it.**
- **`isClosedSignupError` is a heuristic.** It returns true for any HTTP 400, for a 401 or 403 whose text matches `/signup|token|invite/`, for any `AuthenticationError`, and for text containing `signup token required`, `signup_mode` or `token required`. On a match the template throws a friendly `Error` with `cause` set to the original.

#### Note files and listing

```ts
async function listFileUrls(session: Session, space: StorageSpace) {
  try {
    const urls: string[] = []
    let cursor: string | null = null

    // The last listed URL is the next cursor; session.storage.list does not return a separate cursor field.
    while (true) {
      const batch = await session.storage.list(
        `${APP_PATHS[space]}files/` as Path,
        cursor,
        true,
        LIST_PAGE_SIZE,
        true,
      )
      if (batch.length === 0) break

      const nextCursor = batch[batch.length - 1]
      if (!nextCursor || nextCursor === cursor) break

      urls.push(...batch)
      if (batch.length < LIST_PAGE_SIZE) break
      cursor = nextCursor
    }

    return urls
  } catch (error) {
    if (isNotFound(error)) return []
    throw error
  }
}
```

<sub>Source: [`src/storage.ts` L64-93](https://github.com/pubky/pubky-app-templates/blob/a9afa8e3d7ff/basic-pubky-app/src/storage.ts#L62-L93). `LIST_PAGE_SIZE` is 50 (L62). Argument order: `list(path, cursor, reverse, limit, shallow)`. Run against a local testnet on SDK 0.18.0 and 0.12.0: a missing folder returns `[]`; 8 entries list without duplicates over 3 pages at page size 3, and a shallow listing includes a `sub/` directory entry. General pagination: [`./sdk-js.md`](./sdk-js.md#listing-and-pagination).</sub>

- **Use the last URL as the cursor.** Stop on an empty page, an unchanged cursor or a short page. **Always pass a finite limit.** A 404 means the folder doesn't exist yet: treat it as empty.
- **Validate every listed URL.** Parse it with `PubkyResource.parse`, then require `owner.z32()` to equal the session's z32 and `path` to equal `${dir}${id}.json` exactly. Otherwise throw "The homeserver returned a file outside the selected folder."
- **Take the ID from the filename, never from the JSON body.** File content must never decide which path you write or delete. IDs come from `crypto.randomUUID()` and must match `/^[a-zA-Z0-9_-]+$/`.
- `saveFile` writes `{id, title, body, updatedAt}` to `${APP_PATHS[space]}files/${id}.json`. New files use `session.storage.putJson`. **Editing an existing file needs a lock** and uses `putTextLocked(lock, JSON.stringify(file))`; there is no `putJsonLocked`.
- `readFile` runs `getJson` and `stats(path)` in parallel. If `stats` fails, the file stays in the list with a **Metadata unavailable** notice. `stats`: [`./sdk-js.md`](./sdk-js.md#metadata-exists-and-stats).

#### File locks (SDK 0.15+)

WebDAV file locks: the lock API, status codes (423, 412, 409, 405, 400), the 60 s cap, the bearer-token rule and the "`lock()` rejected without a status but may still hold" case are in [`./concepts.md`](./concepts.md#storage-locks). Full JS API: [KB `sdk.md`, "Storage Locking"](https://github.com/pubky/pubky-knowledge-base-v2/blob/9b6ee9de312d/src/content/docs/sdk.md), [`pubky.d.ts`](https://unpkg.com/@synonymdev/pubky@0.18.0/pubky.d.ts). Two gotchas not covered there:

- **On a locked write, 409 means the file changed after the write was prepared** (the homeserver's publish conflict, SDK and homeserver 0.16.2+), not that the lock was lost. Read again before retrying.
- `timeoutSeconds` on a `StorageLock` is the lifetime the server granted, counted from when the call resolved, not the time remaining.

**Template workflow** ([README, "File Locks"](https://github.com/pubky/pubky-app-templates/blob/a9afa8e3d7ff/basic-pubky-app/README.md#file-locks)):
1. `lock(path, 60)`. Locks last up to 60 seconds.
2. **Read the file again under the lock.** The copy on screen may be stale.
3. Renew with `refreshLock(lock, 60)` and set `expiresAt = now + timeoutSeconds * 1000`.
4. Save with the lock, then release it.

- **Delete** takes its own lock if none is held and releases it in `finally`, ignoring unlock errors. On release the template ignores 409 and 412 from `unlock`, and `sdkLock.free()` always runs.
- **Locks block competing writes; they don't merge edits.** If the re-read file differs from the baseline your draft started from, keep the draft on screen and block saving as a conflict.
- **Report contention, expired locks and unsupported homeservers. Never silently write without a lock.**
- Keep the SDK lock inside `storage.ts` (the template uses a `WeakMap`); the UI sees only `{id, space, expiresAt}`. A 412 during a locked operation also marks the local lock inactive.

```ts
function lockError(error: unknown) {
  switch (statusCode(error)) {
    case 423:
      return new Error('Another editor holds this file lock. Try again after it is released.')
    case 405:
      return new Error('This homeserver does not support file locks. Upgrade it to edit safely.')
    case 412:
      return new Error(
        'The file lock was lost. Lock and reopen the file to read its latest contents.',
      )
    default:
      return error
  }
}
```

<sub>Source: [`src/storage.ts` L244-257](https://github.com/pubky/pubky-app-templates/blob/a9afa8e3d7ff/basic-pubky-app/src/storage.ts#L244-L257). Verified on SDK 0.17.1 in the previous sync (a real 423 and a real 412 map to these messages; the 405 branch was not exercised); type-checked against 0.18.0 in this one. `statusCode` reads `error.data.statusCode` and returns `undefined` for `CredentialRefreshError`, so a refresh endpoint's status is never mistaken for a storage response. Not to be confused with pubky.app's paid-content [Locks](#locks-paid-content-an-app-product-not-a-protocol-primitive).</sub>

#### Uploads, downloads and the public reader

**On SDK 0.18, names are plain.** SDK paths, list entries and event paths are plain names: never encode or decode them by hand. The template keeps spaces, Unicode and literal `%` in upload names and validates them with one shared helper:

```ts
/** Plain, single-file names; percent sequences are literal, never URL-decoded. */
export function isUploadFilename(name: string) {
  return isPlainFilename(name) && new TextEncoder().encode(name).byteLength <= 180
}

/** Leave room for the UUID and encryption suffix without splitting a Unicode character. */
export function filenameForUpload(name: string) {
  if (!isPlainFilename(name)) throw new Error('Invalid uploaded filename.')
  let filename = ''
  let bytes = 0
  for (const character of name) {
    bytes += new TextEncoder().encode(character).byteLength
    if (bytes > 100) break
    filename += character
  }
  return filename
}

function isPlainFilename(name: string) {
  return name.length > 0 && name !== '.' && name !== '..' && !/[/\\\p{Cc}\p{Cs}]/u.test(name)
}
```

<sub>Source: [`src/upload-filename.ts` L1-21](https://github.com/pubky/pubky-app-templates/blob/a9afa8e3d7ff/basic-pubky-app/src/upload-filename.ts#L1-L21). Executed with 23 assertions (pure functions, no network). A stored name must be non-empty, not `.` or `..`, free of `/`, `\`, control characters and lone surrogates, and at most 180 UTF-8 bytes; `%2e%2e%2fsecret` is accepted as a literal name. The user-supplied part is cut at 100 UTF-8 bytes without splitting a character. Path rules: [`./concepts.md`](./concepts.md#path-rules).</sub>

```ts
export async function uploadFileBytes(
  session: Session,
  space: StorageSpace,
  file: File,
  isCurrent: () => boolean = () => true,
  encrypt = false,
) {
  requireStorageAccess(session, space)
  checkByteLength(file.size + (encrypt ? ENCRYPTION_OVERHEAD_BYTES : 0))
  const filename = filenameForUpload(file.name || 'file')
  const suffix = encrypt
    ? ENCRYPTED_FILE_SUFFIX
    : filename.endsWith(ENCRYPTED_FILE_SUFFIX)
      ? '.raw'
      : ''
  const name = `${crypto.randomUUID()}-${filename}${suffix}`
  const path = uploadedFilePath(space, name)
  requireCurrent(isCurrent)
  if (encrypt) {
    const bytes = new Uint8Array(await file.arrayBuffer())
    try {
      checkByteLength(bytes.byteLength + ENCRYPTION_OVERHEAD_BYTES)
      const encrypted = await encryptUpload(session, path, bytes, isCurrent)
      requireCurrent(isCurrent)
      await session.storage.putBytes(path, encrypted)
    } finally {
      bytes.fill(0)
    }
  } else {
    // The SDK accepts the native File without materializing another JS byte copy.
    await session.storage.putBlob(path, file)
  }
  requireCurrent(isCurrent)
  return name
}
```

<sub>Source: [`src/storage-tools-data.ts` L80-114](https://github.com/pubky/pubky-app-templates/blob/a9afa8e3d7ff/basic-pubky-app/src/storage-tools-data.ts#L80-L114). Type-checked against 0.18.0. `checkByteLength` enforces a 5 MiB limit (`MAX_FILE_BYTES`) that **includes the 36-byte encryption envelope**. The UUID prefix keeps earlier uploads addressable. Uploads go under `${APP_PATHS[space]}attachments/`, a template convention, not an SDK storage type.</sub>

- **Upload plain files with `putBlob`, not `putBytes(await file.arrayBuffer())`.** `putBlob(path, blob)` needs SDK 0.17.1+.
- **Suffix rules:** encrypted uploads get `.pubkyenc`; a plaintext file whose name already ends in `.pubkyenc` gets `.raw` appended, so it is never mistaken for ciphertext.
- **Files stored by older SDKs** may carry an encoded name literally (e.g. `my%20file.txt`). Request that exact stored name to read them.
- **Listing uploads (`listUploadedFiles`):** parse each listed URL with `PubkyResource.parse`; require `owner.z32()` to equal the session's z32 and the path to be a direct child of the attachments folder; skip child directories; keep only names that pass `isUploadFilename`. Listing and reading need only `r`.
- **Build share links with the raw z32:** `` `pubky://${session.info.publicKey.z32()}${path}` ``. The `pubky://` URI takes z32, not the `pubky`-prefixed display form ([key formats](./concepts.md#public-key-string-formats)).
- **Never render uploaded content in your app's origin.** Download it as an attachment, and escape text previews:

```ts
/** Download as an attachment; never render uploaded HTML/SVG in the app origin. */
export function downloadBytes(bytes: Uint8Array, filename: string) {
  const blob = new Blob([new Uint8Array(bytes)], { type: 'application/octet-stream' })
  const url = URL.createObjectURL(blob)
  const link = document.createElement('a')
  link.href = url
  const safeName = filename.replace(/[/\\\p{Cc}\p{Cs}]/gu, '_')
  // Preserve the original ciphertext name: offline recovery derives its key from that path.
  link.download = !safeName || safeName === '.' || safeName === '..' ? 'download' : safeName
  document.body.append(link)
  link.click()
  link.remove()
  window.setTimeout(() => URL.revokeObjectURL(url), 1000)
}
```

<sub>Source: [`src/storage-download.ts` L1-14](https://github.com/pubky/pubky-app-templates/blob/a9afa8e3d7ff/basic-pubky-app/src/storage-download.ts#L1-L14). Type-checked (DOM only). Text previews appear only for `text/*` or JSON content types, escaped with `escapeHtml` inside a `<pre>` and cut at 4000 bytes. **Fetch untrusted bytes with a size cap:** the public reader and uploaded-file reads use `storage.get()` plus `readLimitedResponse` (5 MiB cap). Only note downloads (`downloadFile` in `storage.ts`) use the uncapped `getBytes`; don't copy that for other users' content.</sub>

**Anonymous public reader** (`public-reader.html`, no sign-in) reads another user's `/pub` file safely:

```ts
export async function readPublicFile(
  storage: PublicStorage,
  input: string,
  isCurrent: () => boolean = () => true,
) {
  const { address, filename } = parsePublicAddress(input)
  const metadata = await storage.stats(address)
  if (!metadata) throw new Error('No public file exists at that address.')
  if (metadata.contentLength !== undefined) checkByteLength(metadata.contentLength)
  requireCurrent(isCurrent)
  // Bound the stream even if Content-Length is missing or incorrect.
  const response = await storage.get(address)
  const bytes = await readLimitedResponse(response, isCurrent)
  return { address, filename, metadata, bytes }
}
```

<sub>Source: [`src/storage-tools-data.ts` L177-191](https://github.com/pubky/pubky-app-templates/blob/a9afa8e3d7ff/basic-pubky-app/src/storage-tools-data.ts#L148-L191); `parsePublicAddress` is L149-175. Type-checked against 0.18.0. Own data vs. another user's data: [`./concepts.md`](./concepts.md#own-data-vs-another-users-data).</sub>

- **`parsePublicAddress` accepts only `pubky` resources under `/pub/`, never arbitrary HTTP URLs.** It rejects input that doesn't start with `pubky` or that contains `\`, control characters or lone surrogates; then, after `PubkyResource.parse`, a path that doesn't start with `/pub/`, ends with `/`, or has an empty, `.` or `..` segment. It does not reject `?`, `#` or whitespace, because names are plain.
- **Pass the original string as the `Address`.** Source comment: *"SDK addresses and paths contain plain names; the SDK encodes only HTTP requests."*
- `stats()` returns `undefined` when the file doesn't exist.
- **Cap the response stream yourself. Don't trust `Content-Length`.**
- The reader doesn't grant access to private resources or provide selected-recipient sharing.

#### Encrypted uploads (app-side crypto)

This is **the app's own cryptography over shipped scoped-key delivery**, not encrypted storage. Read the canonical caveats first: [scoped encryption keys](./shipped-vs-planned.md#scoped-encryption-keys-shipped-key-delivery-only), [app-side ciphertext](./shipped-vs-planned.md#app-side-ciphertext-is-your-own-crypto), [`./auth.md`](./auth.md#scoped-encryption-keys), and the homeserver [scoped encryption guide](https://github.com/pubky/pubky-homeserver/blob/v0.18.0/docs/scoped-encryption-keys.md).

Keys arrive only through a Ring authorization that approves the attachments folder's `e` capability: the [on-demand flow](#on-demand-permissions-same-identity-grant-replacement). Derive a non-extractable WebCrypto key per path from the grant, and free both handles:

```ts
async function deriveUploadKey(session: Session, path: Path) {
  validateUploadPath(path)
  const grant = session.grant
  let keys: EncryptionKeys | undefined
  try {
    keys = grant?.encryptionKeys
    if (!keys?.scopes.length) {
      throw new Error(
        'No encryption keys were approved. Sign out and authorize encryption in Pubky Ring again.',
      )
    }
    return await keys.deriveCryptoKeyForPath(path)
  } finally {
    keys?.free()
    grant?.free()
  }
}
```

<sub>Source: [`src/encryption.ts` L116-132](https://github.com/pubky/pubky-app-templates/blob/a9afa8e3d7ff/basic-pubky-app/src/encryption.ts#L116-L132). Type-checked against 0.18.0; real key derivation (needs a signed approval with `e` scopes) was not exercised. `encryptionKeys` is `undefined` for bare grants, hence the guarded `keys?.free()`. **Missing or narrowed keys throw; never fall back to a plaintext upload.**</sub>

- **Template envelope v1** (a template convention, not an SDK or protocol format): 8-byte magic `PUBKYEN\x01` + a **fresh random 12-byte IV per encryption** + AES-GCM ciphertext with a 128-bit tag. `ENCRYPTION_OVERHEAD_BYTES` = 8 + 12 + 16 = 36.
- **AAD binds ciphertext to account and path:** UTF-8 JSON `['pubky-template-upload-v1', ownerZ32, path]`. Moving or renaming the stored resource changes its encryption path and breaks decryption.
- Encryption is allowed only under `${APP_PATHS.*}attachments/` with a name that passes `isUploadFilename`. Plaintext buffers are zeroed (`fill(0)`) after use.
- **Template limits:** public encrypted files stay downloadable by anyone as ciphertext; file names, sizes and other metadata stay visible to the homeserver; no key distribution to other recipients.
- **Plan recovery before you ship.** README: *"Scoped keys remain usable after grant expiry or revocation and have no rotation mechanism. The SDK stores key recovery material as plaintext in IndexedDB, accessible to scripts on the same origin."* Sign-out removes that browser record, and a ciphertext download alone is not a key backup. A production app needs an explicit recovery design.

**Offline recovery of a ciphertext download** (Tools page, [`src/encryption-recovery.ts` L7-37](https://github.com/pubky/pubky-app-templates/blob/a9afa8e3d7ff/basic-pubky-app/src/encryption-recovery.ts#L7-L37)):
- Signature: `recoverEncryptedUpload(store, recordId, expectedOwner, file, isCurrent = () => true, space = 'private', originalStoredFilename = file.name)`.
- `await store.restoreEncryptionKeys(recordId)` returns the saved key bundle, or `undefined` if the record has none. It restores no authenticated session and makes no network request during decryption. **`free()` the bundle** in `finally`.
- **Derive the path from the original stored filename, not the downloaded file's name.** Browsers may rename downloads (Firefox replaces `%` with `_`), and the AAD and key depend on the stored path. Keep the exact stored name shown in the Files list; the user also picks the original storage space.

#### Account usage and quotas (opt-in root read)

SDK 0.18.0 and homeserver 0.18+ only. API, `AccountInfo` fields and rate limits: [`./auth.md`](./auth.md#account-usage-and-quota); concept: [`./concepts.md`](./concepts.md#your-own-account-and-quota).

```ts
/** Account inspection is separate from the template's normal folder-scoped access. */
export async function getAccountInfo(session: Session): Promise<AppAccountInfo> {
  if (!hasAccountAccess(session)) {
    throw new Error(
      'Account inspection requires read access to /, approved explicitly in Pubky Ring.',
    )
  }
  const grant = session.grant
  if (!grant)
    throw new Error('Account inspection requires a grant session authorized in Pubky Ring.')
  try {
    const account = await grant.account()
    try {
      // Return an ordinary snapshot; callers do not own any SDK/WASM handles.
      return {
        usedBytes: account.usedBytes,
        createdAt: account.createdAt,
        disabled: account.disabled,
        quota: structuredClone(account.quota),
      }
    } finally {
      account.free()
    }
  } finally {
    grant.free()
  }
}
```

<sub>Source: [`src/account.ts` L11-37](https://github.com/pubky/pubky-app-templates/blob/a9afa8e3d7ff/basic-pubky-app/src/account.ts#L11-L37). Type-checked against 0.18.0; `GET /account` was not exercised (needs a grant with `/:r`).</sub>

- **Root `/:r` also allows reading every public and private folder on the account.** Never put it in an app's default capabilities. The template requests it only after the user chooses **Authorize account inspection**; default sign-in and encrypted-upload authorization never ask for root access.
- A path-scoped session gets the homeserver's 403 as a standard request error.
- **Free the `AccountInfo` and `GrantSession` handles**, and return a plain snapshot.
- Account reads are explicit user actions, not background requests.

#### Custom grant proofs

Sign app data with the session's delegated client key (no network request). Contract and API: [`./auth.md`](./auth.md#custom-grant-proofs), [CUSTOM_POP.md](https://github.com/pubky/pubky-homeserver/blob/v0.18.0/docs/CUSTOM_POP.md).

```ts
export async function createAppProof(
  session: Session,
  message: string,
  audience: string,
  challenge: string,
): Promise<CustomPop> {
  checkMessage(message)
  const grant = session.grant
  if (!grant) throw new Error('Custom proofs require a grant session. Sign in with Pubky Ring.')
  try {
    return await grant.createCustomPop({ audience, purpose: PROOF_PURPOSE, challenge, message })
  } finally {
    grant.free()
  }
}
```

<sub>Source: [`src/proofs.ts` L27-41](https://github.com/pubky/pubky-app-templates/blob/a9afa8e3d7ff/basic-pubky-app/src/proofs.ts#L27-L41). Verified on SDK 0.17.1 in the previous sync (the proof passed the template's `verifyAppProof` on a local testnet); type-checked against 0.18.0 in this one. `checkMessage` caps the message at 4 KiB; `PROOF_PURPOSE` is `'template-proof-demo'`.</sub>

**`verifyCustomGrantPop` only checks the identity chain. The verifier must enforce the app contract itself.** `verifyAppProof` ([L47-90](https://github.com/pubky/pubky-app-templates/blob/a9afa8e3d7ff/basic-pubky-app/src/proofs.ts#L47-L90)):
1. Bound the `{grant, pop}` bundle (32 KiB), then call `verifyCustomGrantPop(credentials, { clockSkewSeconds: 30 })`.
2. Require `identity` to equal the expected user and `grantClaims.client_id` to equal `APP_CLIENT_ID`.
3. Require `data` to have exactly four keys: `audience`, `purpose`, `challenge` (all equal to expected values) and a string `message`.
4. **Enforce freshness yourself:** `iat` no older than 60 s and no more than 30 s in the future. The SDK enforces no max proof age.
5. **Reject replays yourself:** record `${identity}:${grantClaims.jti}:${nonce}` until `grantClaims.exp`. The SDK keeps no replay state.

- The template's replay map lives only while the panel is mounted. **A real service needs durable, atomic challenge and replay state.**
- Offline verification can't check current revocation, and storage capabilities don't authorize service actions. Enforce your service's own permissions.

#### Event history and live updates

```ts
function eventBuilder(session: Session, space: StorageSpace, cursor: string | null) {
  const builder = pubky
    .eventStreamForUser(session.info.publicKey, cursor)
    .path(APP_PATHS[space])
    .maxEventBytes(MAX_EVENT_BYTES) // optional; SSE payload sizes are uncapped by default.

  // Public events work without a session. Private events require owner authorization.
  return space === 'private' ? builder.session(session) : builder
}
```

<sub>Source: [`src/events.ts` L73-81](https://github.com/pubky/pubky-app-templates/blob/a9afa8e3d7ff/basic-pubky-app/src/events.ts#L73-L81). Verified on SDK 0.17.1 in the previous sync (public, and private with `.session()`, on a local testnet); type-checked against 0.18.0 in this one. `maxEventBytes` needs SDK 0.15+. An event larger than `maxEventBytes` makes the SDK cancel the response and the stream errors. A `/priv` stream without `.session()` gets a 401. Concept: [`./concepts.md`](./concepts.md#event-streams).</sub>

- **History:** `reverse().limit(12)` (`EVENT_HISTORY_LIMIT`). **You can't combine `reverse()` with `live()`.**
- **Live stream with resume:**
  1. With no cursor, subscribe to `reverse().limit(1)` (not live) to get the newest event's cursor.
  2. Subscribe with `.live()` from that cursor.
  3. On restart, resume after the last delivered cursor. Cursors are stored per space and cleared on sign-out. From 0.18.0, a persisted legacy Base32 cursor gets 400.
- **`subscribe()` can't be aborted.** `stop()` sets a flag, and the reader is cancelled once it exists. Call `reader.cancel()` in `finally` so it runs even if validation or the consumer throws. `.free()` any event that arrives after stop.
- **Session-bound (`/priv`) streams behind a buffering proxy.** On SDK 0.18.0 a session-bound stream holds the shared session Web Lock until its response headers arrive, with no timeout. Without a proxy the headers arrive in milliseconds; a proxy that withholds headers can stall every bearer refresh. [pubky-homeserver#798](https://github.com/pubky/pubky-homeserver/issues/798) is closed as not planned, so this is how the SDK works, not a pending fix. The template still uses `.session(session)` for private streams; if you copy that, test it behind your real proxy. pubky.app avoids it by streaming public paths only and polling private files ([below](#listing-event-streams-and-errors)).
- **Validate every event.** `owner.z32()` must equal the session's z32, and `resource.path` must be inside the space's prefix; otherwise throw. Free the `owner`, `resource` and event WASM handles in `finally`. Each event maps to `{type: eventType, path: resource.path, cursor, contentHash}`. **Events carry metadata, not file contents.**

#### Errors and uncertain writes

Format SDK errors by category (SDK 0.17.1+). Error names: [`./sdk-js.md`](./sdk-js.md#error-handling).

```ts
export function formatError(error: unknown) {
  if (error instanceof Error) {
    if (error.name === 'CredentialRefreshError') {
      return `Session credentials could not be refreshed. ${error.message} Sign out and authorize again if access was revoked or expired.`
    }
    if (error.name === 'RequestError' && 'data' in error) {
      const data = error.data
      if (typeof data === 'object' && data !== null && 'reason' in data) {
        if (['Timeout', 'Connection', 'Body'].includes(String(data.reason))) {
          return `${error.message} The operation's result may be unknown; check the file before repeating a write.`
        }
        if (data.reason === 'Decode')
          return `${error.message} The server response could not be decoded.`
        if (data.reason === 'InvalidRequest')
          return `${error.message} Check the request parameters.`
      }
    }
    return error.message
  }
  return String(error)
}
```

<sub>Source: [`src/html.ts` L31-51](https://github.com/pubky/pubky-app-templates/blob/a9afa8e3d7ff/basic-pubky-app/src/html.ts#L31-L51). Verified on SDK 0.17.1 in the previous sync (a real 404 gives `data.reason: 'Http'`, `statusCode: 404`; a synthetic `Timeout`); type-checked against 0.18.0 in this one, and the names it branches on exist in the 0.18.0 SDK.</sub>

- **`CredentialRefreshError`** = automatic grant refresh failed (often revoked or expired access). Don't read its HTTP status as a storage response.
- **`RequestError` with `data.reason` `Timeout`, `Connection` or `Body` = outcome unknown.** The write may have reached the homeserver.
- **The template never retries writes automatically.** Check the file before repeating an uncertain operation. pubky.app instead [retries a fixed set of statuses](#writes-compensate-the-local-row-retry-only-what-is-safe); neither retries an unknown-outcome write blindly.
- **Report a failed follow-up separately.** If a save, upload or delete succeeds but the list refresh fails, keep the success message and show the refresh error on its own; the completed operation doesn't need repeating.

#### UI lifecycle and hygiene

- **Run every action through `run(label, task)`.** It sets the busy state, uses a `Symbol` token so only the latest operation updates the UI, and shows `error.message`. Ring sign-in refreshes use `Symbol('ring-signin')` tokens, and stale flows are `cancel()`ed.
- **Handle the back/forward cache:**
  - On `pagehide` with `event.persisted`, pause the Ring waiter. On any other `pagehide`, cancel the waiter and call `flow.suspend()`.
  - Also on `pagehide`, stop event streams and release held editor locks.
  - On `pageshow` with `persisted`, validate the saved session, then resume or re-initialize.
- **Escape every interpolated HTML string with `escapeHtml` (`& < > " '`)**, including homeserver data and the authorization URL.
- **CI** ([`ci.yml`](https://github.com/pubky/pubky-app-templates/blob/a9afa8e3d7ff/.github/workflows/ci.yml), Node 22):
  - Repo root: `npm ci`, `npm run audit`, `npm run check`, `npm run test:deployment`.
  - Each template: `npm ci`, `npm run audit`, `npm test --if-present` and a build. The basic app is built for testnet (`VITE_PUBKY_TESTNET=true VITE_PUBKY_STORAGE_NAMESPACE=testnet`) and for mainnet (`VITE_PUBKY_TESTNET=false`).
  - Playwright browser tests on Chromium and Firefox (`npm run test:browser` from the repo root): loopback-only, controlled SDK responses, no homeserver; an unexpected external HTTP request fails the test. They complement, not replace, live testnet checks.

## pubky.app

**Repo facts** (at `b5630c01f5f7`, 2026-12-01, default branch `dev`): package `franky` v1.15.0, built with `next build --webpack`. Dependencies: `@synonymdev/pubky` 0.18.0 (exact), `pubky-social-specs` 1.0.0-rc.2, `pubky-social-migrator` 1.0.0-rc.2, next 16.4.3, react 19.3.1, dexie 4.4.7, zustand 5.0.16, zod 4.6.7, `@tanstack/react-query` 5.105.0, `@synonymdev/locks-sdk` 0.1.0. `pubky-app-specs` and `bip39` are no longer dependencies. The whole app type-checks against SDK 0.18.0; every pubky.app snippet below is **internal app code**, type-checked in place but not executed.

**Data flow** ([KB pubky.app](https://github.com/pubky/pubky-knowledge-base-v2/blob/9b6ee9de312d/src/content/docs/pubky-app.md); concept: [`./concepts.md`](./concepts.md#homeserver-write-vs-nexus-read)):
1. The frontend keeps data locally in a browser database.
2. Users publish to their homeservers through the SDK.
3. Nexus follows the homeservers' event feeds, then fetches and indexes the public records.
4. The frontend refreshes its local cache from Nexus.

Local changes and indexed views don't update at the same moment. **The KB page lags the code:** it still says the records follow pubky-app-specs and that bookmarks are public. At `b5630c01` neither is true; see the next section.

**The network defaults point at staging.** Only dev and test, which parse the config leniently, use `NETWORK_RUNTIME_DEFAULTS` ([schema L432-442](https://github.com/pubky/pubky-app/blob/b5630c01f5f7/src/libs/runtime-config/runtime-config.schema.ts#L432-L442)). Deployed containers must set every required `PUBKY_RUNTIME_*` value.
- Nexus: `https://nexus.staging.pubky.app` (CDN: `https://nexus.staging.pubky.app/static`).
- Homeserver: `ufibwbmed6jeq9k4p583go95wofakh9fwpp4k734trq79pd9u1uy`, at the explicit URL `https://homeserver.staging.pubky.app`, because that pubkey's PKARR record has no resolvable HTTPS endpoint.
- Homegate: `https://homegate.staging.pubky.app`.
- HTTP relay: `https://httprelay.staging.pubky.app/inbox`.
- PKARR relays: `https://pkarr.pubky.app`, `https://pkarr.pubky.org`.
- `testnet: false`, `deployEnv: 'staging'`.

### Data model: pubky-social-specs 1.x (release candidate)

> **Guardrail.** This skill's data contract is [`./app-specs.md`](./app-specs.md) (pubky-app-specs 0.x) with the stability caveats in [`./shipped-vs-planned.md`](./shipped-vs-planned.md#pubky-app-specs-is-a-v0-draft). pubky.app has moved off it. This section records **what pubky.app does**, not a contract to build against: `pubky-social-specs` is **1.0.0-rc.2** (npm `latest` is a release candidate), its paths and the Nexus `/v1` API can still change, and its models are deliberately not documented here. Read the [package repo](https://github.com/pubky/pubky-social-specs) and pubky.app's [migration doc](https://github.com/pubky/pubky-app/blob/b5630c01f5f7/docs/migrations/social-v1.md) before depending on it.

- **Paths** ([README, "Data model"](https://github.com/pubky/pubky-app/blob/b5630c01f5f7/README.md#data-model)): the app reads and writes the social data model under `/pub/social/v1/` and `/priv/social/v1/`, and its own files under `/priv/app.pubky/v1/`. All `/priv` paths are [alpha](./shipped-vs-planned.md#priv-private-storage-alpha).
- **Forced migration.** An account that still holds the 0.x layout (`/pub/pubky.app/`) is migrated once at sign-in by `pubky-social-migrator`, through a blocking, resumable screen; the done flag is `/priv/social/v1/_migrated.json`. Landed as #3140 (2026-11-19), shipped in v1.15.0. The migration doc calls `pubky-app-specs` 0.8.1 "deprecated and no longer used by the app"; npm sets no `deprecated` flag on it.
- **Consequence for other apps:** new pubky.app content is written in the v1 layout, not under `/pub/pubky.app/`. The 0.x copy of a migrated post is never rewritten. While the 0.x tree exists a post has two spellings, `pubky://{owner}/pub/social/v1/posts/{id}` and `pubky://{owner}/pub/pubky.app/posts/{id}`; pubky.app matches both and writes every new reference in the v1 spelling.
- **Nexus `/v1`.** pubky.app builds every Nexus call for `/v1` (`NEXUS_API_VERSION = 'v1'`, [`src/config/nexus.ts`](https://github.com/pubky/pubky-app/blob/b5630c01f5f7/src/config/nexus.ts#L7-L31)). Its config comment: `/v1` serves the stored kind names (`note`, `article`), no bookmark fields, no file details and no tag `relationship`; *"`/v0` is frozen and still served"*. One call stays on `/v0`: `POST files/by_ids`, for the file details of 0.x attachments. [`./nexus-api.md`](./nexus-api.md) documents `/v0`. **`/v1` is deploy-coupled:** *"a `/v1` app against a `main` Nexus gets 404s"*, and the `/v1/static` prefix *"is staged ... and may still move"*. Treat both versions as [unstable](./shipped-vs-planned.md#nexus-rest-api-v0-is-frozen-v1-is-current).
- **Writes use plain builder functions**, not the old `PubkySpecsBuilder` singleton (`src/core/pipes/pipes.builder.ts` is gone). A builder such as `buildPost` returns `{ url, body, object }`, and the app PUTs `body` as-is at `url`. `HomeserverService` is the only homeserver write path (gate-tested). Reads are `list` + `getBytes` + `decodeObject`.
- **Bookmarks live in `/priv` and are locally owned** ([ADR-0028](https://github.com/pubky/pubky-app/blob/b5630c01f5f7/docs/adr/0028-private-locally-owned-bookmarks.md), Accepted): they live under `/priv/social/v1/bookmarks/`, so Nexus never sees them and the local `bookmarks` table is the source of truth. "Private" here means access-controlled, not confidential: `/priv` is [alpha and readable by the homeserver operator](./shipped-vs-planned.md#priv-private-storage-alpha). A bookmark made on another device shows at the next sign-in or local DB reset, not live.
- **App files** under `/priv/app.pubky/v1/`: `settings.json`, `last_read.json`, `locks/unlocked/<lockId>/`, `locks/purchases/<lockId>/<bundleId>.json`. Legacy `/pub/pubky.app/settings.json` and `/pub/pubky.app/last_read` are read only while the v1 file is absent.
- **Post kinds:** the app keeps its local vocabulary `short`/`long` and converts Nexus `note`/`article` at the read boundary.
- **Nexus limits the app records** (app constants, check the live API): 50 per post-stream request, 20 for `/v1/stream/users/ids`, 100 ids for users-by-ids, 100 URIs for files-by-ids.

### Auth: grant-only, no root key

- **pubky.app uses grant auth only, and no longer signs up or signs in with a root key** ([ADR-0024](https://github.com/pubky/pubky-app/blob/b5630c01f5f7/docs/adr/0024-grant-authentication.md); #3142, #3147). `src` has no non-test call to `pubky.signer(...)`, `signer.signup`, `signer.signin`, `signinBlocking` or `publishHomeserverForce`. Root grants saved by the earlier flows still restore through the session store. The ADR's status line still says "Proposed for merge in PR #2614"; the code is the source of truth.
- **Sign-up goes through the grant flow itself** ([`./auth.md`](./auth.md#sign-up-through-the-flow)):

```ts
        const kind =
          request.purpose === 'signup'
            ? AuthFlowKind.signup(PublicKey.from(getHomeserver()), request.inviteCode)
            : AuthFlowKind.signin();
        flow = await sdk.startGrantAuthFlow(request.capabilities, kind, {
          clientId: getAuthClientId(),
          relay: getDefaultHttpRelay(),
          xCallback: request.xCallback,
          expectedSigner: request.expectedSigner,
        });
        assertCurrent();
        try {
          serialized = flow.saveDelegated();
          mode = 'delegated';
        } catch {
          serialized = flow.saveLocal();
          mode = 'local';
        }
```

<sub>Source: [`src/core/services/homeserver/grant-flow.ts` L281-298](https://github.com/pubky/pubky-app/blob/b5630c01f5f7/src/core/services/homeserver/grant-flow.ts#L281-L298).</sub>

- **It requests bare grants:** no `approvalFormat`, and `src` uses neither `encryptionKeys` nor `createCustomPop`. For those features, copy the template.
- **`expectedSigner`** names the signed-in pubky in upgrade and reauthorization links, so Ring opens that identity instead of its picker. Source doc: *"Only for links shown to Ring or Bitkit: Pubky Passport rejects unknown link parameters."* If the relay delivers another key's approval, the SDK refuses it and the app discards the pending request.
- Its delegated-to-local fallback is a bare `try/catch`. **Prefer the template's version**, which falls back only on `ClientStateError` "not delegated" and re-throws everything else.
- **`clientId`:** `config.authClientId ?? (deployEnv === 'production' ? 'pubky.app' : 'staging.pubky.app')`. A session is accepted on save only if `session.grant` exists and its `sessionInfo().clientId` equals that value.
- **Capabilities.** Every grant requests `APP_CAPABILITIES` + `SOCIAL_V1_APP_CAPABILITIES` + `LOCKS_CAPABILITIES`. The 0.x scope `/pub/pubky.app/:rw` is kept only for deleting migrated objects and for the migrator. Every `/priv` scope is [alpha](./shipped-vs-planned.md#priv-private-storage-alpha).

```ts
export const APP_CAPABILITIES = '/pub/pubky.app/:rw' satisfies Capabilities;

export const SOCIAL_V1_APP_CAPABILITIES = [
  '/pub/social/v1/:rw',
  '/priv/social/v1/:rw',
  '/priv/app.pubky/v1/:rw',
] as const satisfies readonly Capabilities[];

export const LOCKS_CAPABILITIES = [
  '/priv/social/:rw',
  `${LOCKS_GUARDED_CONTENT_PATH}:r`,
] as const satisfies readonly Capabilities[];

export const LOCKS_READER_COPY_CAPABILITIES = [
  '/priv/social/:r',
  '/priv/app.pubky/v1/:rw',
] as const satisfies readonly Capabilities[];

/** Shared App/Shop storage. Encryption-key permissions are a separate feature. */
export const SHOP_CAPABILITIES = [
  APP_CAPABILITIES,
  '/pub/paykit/:rw',
  '/priv/pubky.app/:rw',
  '/pub/chat/v0/:rw',
  '/priv/chat/v0/:rw',
] as const satisfies readonly Capabilities[];
```

<sub>Source: [`src/config/auth.ts` L10-49](https://github.com/pubky/pubky-app/blob/b5630c01f5f7/src/config/auth.ts#L10-L49), JSDoc blocks omitted (code identical). `LOCKS_GUARDED_CONTENT_PATH` is `'/priv/app.locks/content/'`.</sub>

- **Pending flows** ([`grant-flow.ts` L21-57](https://github.com/pubky/pubky-app/blob/b5630c01f5f7/src/core/services/homeserver/grant-flow.ts#L21-L57)):
  - A tab record lives in `sessionStorage` under `pubky-app-pending-grant-v1`, validated with zod: `{ id, context, createdAt, mode: 'local' | 'delegated', saved }`.
  - **Resume is refused unless the whole request context matches** and the record is younger than the resume window. The context holds `purpose` (`'signin' | 'signup' | 'upgrade'`), `xCallback`, `capabilities`, `expectedPubky`, `expectedSigner`, `generation`, `clientId`, `homeserver`, `environment`, `testnet`, `relay` and a SHA-256 `inviteHash`.
  - Only delegated sign-in without `xCallback` is durable: it is also stored in the app's own IndexedDB store with a Web Lock per attempt, because Safari can kill the process. Local-key, popup, signup and upgrade attempts stay tab-scoped.
  - A resume failure is terminal only for `InvalidInput` or a `ClientStateError` matching `/^Delegated grant key not found: .+$/`.
  - On iOS WebKit, the flow is released while the page is hidden.
- **ADR-0024 security note:** the delegated serialization holds relay and HPKE secrets, and IndexedDB stores them unencrypted. **Never log it or put it in URLs or telemetry.**
- **The only remaining `Keypair` use is a legacy backup prompt** (`Keypair.fromSecret` in `src/libs/identity/identity.ts`), for browser keys created before #3142. Don't copy it. **Third-party apps must not hold keys or republish records.**
- **Staging guard** ([`homeserver.ts` L236-300](https://github.com/pubky/pubky-app/blob/b5630c01f5f7/src/core/services/homeserver/homeserver.ts#L236-L300)): on a staging deploy the app resolves the key's homeserver with `getHomeserverOf(publicKey)` and rejects with `WRONG_ENVIRONMENT_HOMESERVER` unless it equals the configured one. `null` means provably absent and is rejected like a mismatch. A failed lookup is not a mismatch: it throws a retryable error (Network for the SDK's `PkarrError`, Server otherwise). The old force-republish path is gone.
- **Signup-token check:** `GET ${homeserverUrl}/signup_tokens/${encodeURIComponent(token)}` through `pubkySdk.client.fetch` with `credentials: 'omit'`.
  - A 404 means `invalid`; otherwise the JSON body is `{status: 'valid' | 'used'}`, and any other payload counts as `invalid`.
  - A network failure throws, so it can't be mistaken for a verification result.
  - Token model: [`./auth.md`](./auth.md#signup-tokens).
- **Logout on SDK 0.18:** call `await session.signout()` directly. Source comment: *"SDK 0.18 coordinates logout and can use a grant proof after bearer expiry. Do not send a storage request first: a pending logout intentionally rejects it."* Legacy cookie sessions are restored only to revoke them.

### SDK facade

Build the facade once as a singleton, and set PKARR relays explicitly when not on testnet:

```ts
  private static getPubkySdk(): Pubky {
    if (!this.pubkySdk) {
      if (getTestnet()) {
        this.pubkySdk = Pubky.testnet();
      } else {
        const client = new Client({ pkarr: { relays: getPkarrRelays() } });
        this.pubkySdk = Pubky.withClient(client);
      }
    }
    return this.pubkySdk;
  }
```

<sub>Source: [`src/core/services/homeserver/homeserver.ts` L219-229](https://github.com/pubky/pubky-app/blob/b5630c01f5f7/src/core/services/homeserver/homeserver.ts#L219-L229).</sub>

### Writes: compensate the local row, retry only what is safe

Copy the code, not the generic write flow in [`docs/local-first.md`](https://github.com/pubky/pubky-app/blob/b5630c01f5f7/docs/local-first.md), which still says "Sync to homeserver in background" and that rollback is optional. **`commitCreate` waits for the homeserver PUT and compensates the local row on failure:**
1. Upload files first, outside the lock. `FileApplication.commitCreate` uploads with `Promise.allSettled`, then throws the first failure.
2. Take a per-post Web Lock (``pubky-post-write:${owner}:${postId}``, exclusive, shared by every tab). Create, edit and delete of one post all hold it.
3. Inside the lock: write the Dexie row, then **await** the PUT of the built object's bytes at the URL the data model named.
4. If the PUT fails: delete the local row and re-throw.
5. After the lock is released: call `onPostSynced`, then create tags.

```ts
  static async commitCreate({
    compositePostId,
    post,
    fileAttachments,
    tags,
    isCurrent,
    onPostSynced,
  }: TCreatePostInput) {
    if (fileAttachments != null && fileAttachments.length > 0) {
      await FileApplication.commitCreate({ fileAttachments });
    }

    const { pubky: owner, id: postId } = parseCompositeId(compositePostId);
    await withSyncLock(postWriteLock(owner, postId), 'exclusive', async () => {
      await LocalPostService.create({ compositePostId, post });

      try {
        await HomeserverService.putBlob({ url: post.url, blob: post.body });
      } catch (error) {
        try {
          await LocalPostService.delete({ compositePostId });
        } catch (rollbackError) {
          Logger.error('[PostApplication.commitCreate] Failed to rollback local post create', {
            compositePostId,
            rollbackError,
          });
        }
        throw error;
      }
    });
    onPostSynced?.();

    if (tags && tags.length > 0) {
      await TagApplication.commitCreate({ tagList: tags, isCurrent });
    }
  }
```

<sub>Source: [`src/core/application/post/post.ts` L250-285](https://github.com/pubky/pubky-app/blob/b5630c01f5f7/src/core/application/post/post.ts#L250-L285).</sub>

- **Uploaded files are not rolled back.** Only the local row is compensated. Source comment: *"A failed create leaves what it uploaded in place: content-addressed media may already be used by another pending or published post, and a retry PUTs the same bytes to the same address"* ([ADR-0027](https://github.com/pubky/pubky-app/blob/b5630c01f5f7/docs/adr/0027-social-v1-versioned-edits-and-data-model.md)). The cost, listed upstream: media of an abandoned post stays on the homeserver, public and unused. This is an app choice tied to content-addressed media, not a protocol guarantee.
- **Why the lock:** it keeps a delete that starts during the PUT (a 429 back-off can hold it for 30 s) from tombstoning the row.
- **Edits are a read-check-write of versioned objects.** The Dexie row takes the change first; then, inside a write fence, the app reads the published head version (`listAll` the post's directory, pick the head, `getBytes`, `decodeObject`), rebuilds the next version from it and writes it with `putBlob`. A retried status re-runs the read; a failure rolls the row back.
- **Counter-example by design:** bookmark writes are local-first *without* rollback. A failed sync is re-thrown with the local write left in place, and the next bootstrap listing reconciles it.

**Homeserver write retries** ([`docs/error-handling.md` L96-111](https://github.com/pubky/pubky-app/blob/b5630c01f5f7/docs/error-handling.md#L96-L111)). Every PUT and DELETE goes through `HomeserverService` (`request`, `putBlob`, `delete`), which wraps it in `retryHomeserverWrite`; `write-call-sites.gate.test.ts` fails on any write that bypasses it.

| Response | Action |
| :-- | :-- |
| 429, 500, 503 | Retry, up to 3 attempts, jittered exponential backoff (250 ms base, 4 s cap). A 429's `Retry-After` is honored up to 30 s. |
| 409 whose body is exactly `The file changed before the change was published; read it again and retry` | Retry. Nothing was written, so replaying is safe. This is the GCS publish conflict (homeserver 0.16.2+). The SDK carries the body in its error message, which is where the policy reads it; a contract test pins that on the installed SDK. |
| Any other 409 (path collision, unknown lock token, 409 without that body), 412, 423 | A real conflict. **Never retry.** |
| Logout begins, or the session or account changes | Stop: fail with `SESSION_EXPIRED`. |

- **Never replay a body built by read-check-write.** Take a fence from `HomeserverService.createWriteFence()` and wrap the read and the write in `retryHomeserverWriteAfterReread(fence, …)`, so each retry reads again. A fenced write makes one attempt.
- **Serialize writes to the same file**, retries included, so an older retry never lands after a newer write.
- The social v1 migrator owns the one retry set outside this policy.
- Homeserver v0.15.0+ returns 429 when its storage backend rate-limits a request.

**Cross-Application calls ([ADR-0009](https://github.com/pubky/pubky-app/blob/b5630c01f5f7/docs/adr/0009-application-cross-domain-orchestration.md)).** Only a few orchestrating Applications may call other Applications, and call chains have a depth limit. Read the ADR before adding a cross-domain call.

### Local-first reads: `useLocalFirstQuery` (ADR-0011)

```ts
export function usePostDetails(
  compositeId: string | null | undefined,
  options?: UsePostDetailsOptions,
): UsePostDetailsResult {
  const enabled = isLocalFirstQueryEnabled(compositeId, options?.enabled);

  const { data, isLoading } = useLocalFirstQuery<EnrichedPostDetails>({
    queryFn: () => PostController.getDetails({ compositeId: compositeId! }),
    fetchFn: () => PostController.fetch({ compositeId: compositeId! }),
    deps: [compositeId, enabled],
    enabled,
  });

  return {
    postDetails: data,
    isLoading,
  };
}
```

<sub>Source: [`src/hooks/usePostDetails/usePostDetails.tsx` L16-33](https://github.com/pubky/pubky-app/blob/b5630c01f5f7/src/hooks/usePostDetails/usePostDetails.tsx#L16-L33).</sub>

- **`queryFn`** runs inside Dexie's `useLiveQuery`. If it throws, the error is logged and the result counts as `null` (a cache miss).
- **`fetchFn`** runs in `useEffect`, only on a cache miss.
- **Each change to `deps` or `enabled` gets a new query identity**, so a stale hit or miss is never used.
- `isLoading = data === undefined || (enabled && data === null && (isFetching || settledQuery !== query))`.
- **Errors are not exposed.** The hook returns only `{data, isLoading}`, so treat a settled `null` as "missing". Source: [`useLocalFirstQuery.ts`](https://github.com/pubky/pubky-app/blob/b5630c01f5f7/src/hooks/useLocalFirstQuery/useLocalFirstQuery.ts#L148-L159).
- **TTL defaults:** `ttlPostMs` 300 000, `ttlUserMs` 600 000, `ttlBatchIntervalMs` 5 000, `ttlPostMaxBatchSize` 20, `ttlUserMaxBatchSize` 20, `ttlRetryDelayMs` 60 000. TTL refresh also runs for signed-out visitors.
- **Stamp `*_ttl.lastUpdatedAt` on every local write.** Otherwise a stale refresh from Nexus can overwrite a newer local write.
- **Pending tag operations are compensated even after a 401.** For tag writes, a write the homeserver rejected, or one an ended session never sent, is still rolled back after 401 handling ended the session, because the undo is bound to the operation ([`docs/local-first.md`](https://github.com/pubky/pubky-app/blob/b5630c01f5f7/docs/local-first.md) L353, tag-mutation paragraph).
- **A version mismatch recreates the local Dexie database** ([ADR-0019](https://github.com/pubky/pubky-app/blob/b5630c01f5f7/docs/adr/0019-dexie-recreate-on-version-mismatch.md)); `DB_VERSION` went 3 → 4 for the social v1 port. Synced data comes back on the next sync. The only non-derived local state is the user's unblur choice.
- **Don't treat a *Proposed* ADR as current behavior** ([ADR index](https://github.com/pubky/pubky-app/tree/b5630c01f5f7/docs/adr)); check the code.
  - Proposed: 0020 local-first tag cache, 0024 grant-only auth (already merged in code), 0025 same-origin shop session, 0029 cross-device `last_read` sync.
  - Accepted: 0009, 0011, 0019, 0021, 0022 Locks creator publishing, 0023 article inline media slots, 0026 social v1 migration gate, 0027 social v1 versioned edits and data model, 0028 private locally owned bookmarks, 0030 bounded IndexedDB connection recovery (amends decision 2 of ADR-0011).

### Listing, event streams and errors

- **`list()` picks the client by who owns the path** ([`homeserver.ts` L748-815](https://github.com/pubky/pubky-app/blob/b5630c01f5f7/src/core/services/homeserver/homeserver.ts#L748-L815)). Owned paths go through `session.storage.list(dirPath, cursor ?? null, reverse, limit, false)`; everything else through `publicStorage.list(..., false)`. Both are deep (`shallow = false`). A 404 returns `[]`. Passing an explicit `session` for a path it doesn't own throws an auth `UNAUTHORIZED` error.
- **`listAll` must use a finite limit** (`LIST_DEFAULT_LIMIT = 500`). Source comment: non-finite values (e.g. `Infinity`) *"coerce to 0 at the SDK's WASM boundary and silently return an empty page."* The last URL is the cursor, and listing stops only on a short page.
- **Live events don't use the SDK's `subscribe()`.** `HomeserverService.subscribeUserEventStream({userZ32, cursor, paths, signal})` ([L1145-1212](https://github.com/pubky/pubky-app/blob/b5630c01f5f7/src/core/services/homeserver/homeserver.ts#L1145-L1212)) resolves the homeserver with `getHomeserverOf`, builds the `/events-stream` URL itself, fetches it with `pubkySdk.client.fetch(url, { method: 'GET', credentials: 'omit', signal })` and decodes the SSE itself.
  - **Why:** *"SDK 0.18.0's `subscribe()` takes no `AbortSignal` and its WASM transport has no timeout: a request waiting for response headers could not be ended."*
  - **Public paths only.** A path under the private prefix throws a client `BAD_REQUEST`, because a session-bound stream holds the SDK session lock until its response headers arrive; behind a buffering proxy that stalls every bearer refresh. [pubky-homeserver#798](https://github.com/pubky/pubky-homeserver/issues/798), which reported it, is closed as not planned.
  - **Private files are polled instead.** The mute list (`/priv/social/v1/mutes/`) and notification `last_read` (`/priv/app.pubky/v1/last_read.json`) are polled every 30 s with a 500 ms debounce while the tab is visible, so a change on another device appears within the poll interval or on focus, not live ([ADR-0029](https://github.com/pubky/pubky-app/blob/b5630c01f5f7/docs/adr/0029-cross-device-last-read-sync.md), Proposed).
  - **One stream per tab for all paths.** The homeserver is HTTP/1.1 and the browser's per-host connections are shared by every tab.
  - **Prefer the SDK builder** (as in the [template](#event-history-and-live-updates)) unless you must abort a request still waiting for headers. This workaround hand-builds a homeserver URL, so it bypasses SDK addressing changes; re-check it on every SDK and homeserver bump.
- **Mapping SDK errors to `AppError` by `error.name`** ([`docs/error-handling.md` L82](https://github.com/pubky/pubky-app/blob/b5630c01f5f7/docs/error-handling.md#L82)):

| SDK error | `AppError` |
| :-- | :-- |
| `InvalidInput` | Validation |
| `AuthenticationError`, or HTTP 401 | Auth, `SESSION_EXPIRED` |
| `PkarrError` (lookup failed; absence not proven) | Network, `CONNECTION_FAILED` (retryable) |
| anything else | `httpStatusCodeToError` |
| `pubky-social-specs` `ValidationError` / `ArgumentError` (from `buildPost`, `editPost`, `buildUri`, `encodeObject`, …) | Validation, `INVALID_INPUT`, with the package's structured `code`, `field` and `limit`. A post body is never put in the error context. |

Helpers in `src/libs/error/error.utils.ts`: `isRetryable`, `requiresLogin`, `isNotFound`, `hasHttpStatus`, `getRetryAfter`. Catch `AppError` in the UI and decide there what to do:

```ts
import { toast } from '@/molecules/Toaster/toast';

try {
  await PostController.commitCreate({ authorId, content, isArticle, tags, attachments });
} catch (error) {
  if (error instanceof AppError) {
    if (requiresLogin(error)) {
      router.push('/login');
      return;
    }
    toast({ variant: 'error', description: getErrorMessage(error) });
  }
}
```

<sub>Source: [`docs/error-handling.md` L153-165](https://github.com/pubky/pubky-app/blob/b5630c01f5f7/docs/error-handling.md#L152-L166). A doc fragment: the bare `return` needs an enclosing handler function, and upstream leaves out the imports for `PostController` (`@/controllers/post/post`), `AppError` (`@/libs/error/error`), `requiresLogin` and `getErrorMessage` (`@/libs/error/error.utils`) and `router` (`next/navigation`). Type-checks against the real app once wrapped in a handler.</sub>

### Locks: paid content (an app product, not a protocol primitive)

[Pubky Locks](https://pubky.org/pubky-locks/) ([KB source](https://github.com/pubky/pubky-knowledge-base-v2/blob/9b6ee9de312d/src/content/docs/pubky-locks.md), [service repo](https://github.com/pubky/locks)) is an **application service** for paid posts and articles. A public content lock describes the access criteria, and a separate Lock Server checks whether a viewer satisfies them before serving the guarded content. **Don't present it as shipped "guarded/encrypted data"**: that is still [planned](./shipped-vs-planned.md#still-planned). It is also unrelated to the homeserver's WebDAV [file locks](#file-locks-sdk-015).

**Flow:**
1. The creator publishes. Guarded content stays on the creator's homeserver; a public content lock records the price (BTC or USD).
2. Everyone sees a public teaser: an announcement post whose `lock` field points at the public lock file ([`./app-specs.md`](./app-specs.md#lock-optional-since-060), [`./nexus-api.md`](./nexus-api.md#locked-posts-locked)). Nexus indexes the announcement, not the lock.
3. The viewer pays from a Paykit-enabled wallet (e.g. Bitkit); a Paykit Server checks the payment.
4. The Lock Server stores an entitlement record on the creator's homeserver.
5. The viewer gets a temporary access credential and reads through the Lock Server. pubky.app then saves a private copy on the viewer's own homeserver.

**Where the data lives** ([`docs/locks.md`](https://github.com/pubky/pubky-app/blob/b5630c01f5f7/docs/locks.md#where-the-data-lives)). All `/priv` paths are [alpha](./shipped-vs-planned.md#priv-private-storage-alpha) and readable by the homeserver operator.

| Homeserver path | What | Who reads it |
| :-- | :-- | :-- |
| Creator `/priv/app.locks/content/` | The locked post and attachments | The creator; readers only through the Lock Server with a credential |
| Creator `/pub/app.locks/<lockId>.json` | The public lock contract | Anyone |
| Reader `/priv/app.pubky/v1/locks/unlocked/<lockId>/` | The reader's replica, written on unlock | That reader |
| Reader `/priv/app.pubky/v1/locks/purchases/<lockId>/<bundleId>.json` | One purchase record per bundle, written **before** the proof is submitted | That reader |

- **Trust:** *"The Lock Server acts with authority granted by the creator and can read the content it serves. Choosing a Lock Server therefore means trusting its operator with the authorized content."*
- **Deleting the original lock doesn't remove copies a viewer already obtained.**
- The Lock Server has its own session, separate from the pubky.app session. pubky.app requests the guarded content path read-only and, per its docs, holds no keys and no money.
- Availability of paid unlocks depends on the deployment and the viewer's region.
- App limits (not protocol limits): up to 9 files of 10,000,000 bytes each; the announcement can't be an article or a collection; a locked SVG shows as a PNG after unlock.
- Details: [`docs/locks/creator-flow.md`](https://github.com/pubky/pubky-app/blob/b5630c01f5f7/docs/locks/creator-flow.md), [ADR-0022](https://github.com/pubky/pubky-app/blob/b5630c01f5f7/docs/adr/0022-locks-creator-publishing.md), `@synonymdev/locks-sdk` 0.1.0.

## Pubky Market: an app-layer example

[Pubky Market](https://pubky.org/pubky-market/) ([KB source](https://github.com/pubky/pubky-knowledge-base-v2/blob/9b6ee9de312d/src/content/docs/pubky-market.md)) adds shops and product listings on top of Pubky, with buyers paying sellers directly: physical and digital goods, fixed-price listings, auctions and timed "drops". It is an **application**, not a protocol primitive. Use it as a worked example of where homeserver storage stops and a service must take over.

| Concern | Where it lives |
| :-- | :-- |
| Shop and listings | Public records on the **seller's homeserver**. Reviews and related commerce records use shared formats ([pubky-market-specs](https://github.com/pubky/pubky-market-specs)) so other clients and indexers can read them. |
| Browse and search | A **dedicated marketplace Nexus** indexes those records. Its catalog is derived data; the seller's homeserver records remain the source. |
| Reserving stock, accepting an offer, closing an auction, advancing an order | A **transaction service**. |
| Payments | Paykit coordinates payment discovery and requests ([`./advanced-messaging-payments.md`](./advanced-messaging-payments.md)); payments go to the seller. Pubky Market doesn't custody funds or send refunds from a platform balance. |
| Access to purchased digital content | [Pubky Locks](#locks-paid-content-an-app-product-not-a-protocol-primitive). |

- **Publishing a record and making a shared decision are separate actions.** KB: *"A cached listing or a Homeserver write cannot establish that a buyer reserved the last item or paid for it."* If your app needs a decision that several users must agree on (inventory, ordering, uniqueness), you need a service with that authority. Paykit and Locks don't replace it.
- **How pubky.app hosts it** ([`docs/shop-embedding.md`](https://github.com/pubky/pubky-app/blob/b5630c01f5f7/docs/shop-embedding.md)): <https://shop.pubky.app/> redirects to `https://pubky.app/shop-embed/marketplace`. The app's `/shop` route embeds a separately deployed Shop in an iframe under the relative `/shop-embed` prefix. *"Both apps must appear on the same scheme, hostname and port so the SDK can restore App's exact saved grant record"* ([ADR-0025](https://github.com/pubky/pubky-app/blob/b5630c01f5f7/docs/adr/0025-same-origin-shop-session.md), still Proposed).
- **Shared-origin SDK coupling.** The App pins SDK 0.18.0 while the Shop repo's master pinned 0.16.2 (upstream check dated 2026-11-19). Coordinate SDK upgrades across both, because they share one browser session record.
- The Shop's storage scopes are `SHOP_CAPABILITIES` in the [capabilities snippet](#auth-grant-only-no-root-key).
- Build links: [transaction-authority ADR](https://github.com/pubky/pubky-marketplace/blob/master/docs/adr/0019-marketplace-transaction-authority.md) · [seller automation API](https://github.com/pubky/pubky-marketplace-service/blob/main/docs/api.md).

## Pubky Explorer: the read pattern

Explorer uses **only the unauthenticated `pubky.publicStorage`**: no signer, no session, no Nexus. Copy its read pattern for any viewer of public data, but not its cursor handling (see below).
- **Use it to tell a storage problem from an indexing problem.** Explorer shows the files actually stored, while Nexus builds indexed views. A file can exist on a homeserver before it appears in an app's indexed view ([KB Explorer](https://github.com/pubky/pubky-knowledge-base-v2/blob/9b6ee9de312d/src/content/docs/pubky-explorer.md)).
- Enter a public key or a Pubky URI to browse public directories and inspect files.
- Own data vs. another user's data: [`./concepts.md`](./concepts.md#own-data-vs-another-users-data).

**Running it** (main at `1bd73540a76a`; `@synonymdev/pubky ^0.6.0`, solid-js `^1.9.11`):

```bash
npm run build:site     # mainnet -> dist, local testnet -> dist/testnet
npm run preview:site   # http://localhost:4173 and http://localhost:4173/testnet/

docker build -t pubky-explorer .
docker run --rm -p 8080:8080 pubky-explorer
```

<sub>Source: [Explorer README](https://github.com/pubky/pubky-explorer/blob/1bd73540a76a/README.md#deployment). Executed: both builds succeed, `preview:site` serves `/` and `/testnet/`, and the container serves mainnet at `/` and local testnet at `/testnet/` on port 8080. `build:site` / `preview:site` replace the old `build:pages` / `preview:pages` and the `_site` output directory.</sub>

- **Testnet Explorer:** <https://explorer.pubky.app/testnet/>. It connects to a testnet on your machine: start the local PKARR relay on port `15411` and at least one homeserver first ([`./testing-and-testnet.md`](./testing-and-testnet.md#standalone-local-testnet)). The hosted app connects to `localhost`, so allow local-network access if asked.
- Hosting moved from GitHub Pages to Cloud Run; the public URLs are unchanged.

```ts
import { Pubky } from "@synonymdev/pubky";
import type { Address } from "@synonymdev/pubky";

export const IS_TESTNET = import.meta.env.VITE_TESTNET === "true";
export const pubky = IS_TESTNET ? Pubky.testnet() : new Pubky();
const publicStorage = pubky.publicStorage;

function listDirectory(
  path: string,
  cursor: string | null,
  limit: number,
): Promise<string[]> {
  const address = toAddress(`pubky://${path}`);
  return publicStorage.list(address, cursor, false, limit, store.shallow);
}

function toAddress(value: string): Address {
  return value as Address;
}
```

<sub>Source: [`src/state.ts` L1-2, L5-7, L404-415](https://github.com/pubky/pubky-explorer/blob/1bd73540a76a/src/state.ts#L404-L415) (stitched excerpt; `store.shallow` is Explorer state you supply). Run against a local testnet on SDK 0.6.0, 0.12.0 and 0.18.0: shallow and deep listings and cursor paging with limit 2 return the expected `pubky://<z32>/pub/...` URLs. `Address` is a template-literal type, so a plain `string` needs a cast. The testnet flag is inverted relative to the template's: Explorer is on mainnet unless `VITE_TESTNET === 'true'`.</sub>

- **The page size is `Math.ceil(window.innerHeight / 40)`.** Always pass a finite limit.
- **Don't copy Explorer's cursor handling.** Its `loadMore` (state.ts L126-127) takes the cursor from the last item of `store.list`, which `sortItems` has re-sorted (directories first by default via `store.dirsFirst`, then name ascending or descending, L457-465). Use the **last URL of the raw `list()` result** as the cursor, as basic-pubky-app does.
- **Cache:** `sessionStorage` under `pkx-cache-v1`.
- **Weak key check:** `PUBKEY_RE = /^[a-z0-9]{52}$/i` ignores case and doesn't check the z-base-32 alphabet. Don't copy it as a validator.
- **Treat all homeserver content as untrusted** when you preview it.

**Errors from public reads.** Check `name` and `data.statusCode` first; fall back to message regexes only after that:

```ts
function normalizeError(e: any): string {
  if (!e) return "Unknown error";
  if (typeof e === "string") {
    if (e.toLowerCase().includes("error sending request"))
      return "Network error or PK not found";
    return e;
  }
  const name = e?.name;
  const statusCode =
    e?.data && typeof e.data === "object" && "statusCode" in e.data
      ? (e.data as { statusCode?: number }).statusCode
      : undefined;
  if (name === "RequestError" && typeof statusCode === "number") {
    if (statusCode === 404) return "Not found";
    if (statusCode === 403) return "Forbidden";
    return `Request failed (${statusCode})`;
  }
  if (name === "InvalidInput") return "Invalid input";
  const msg = e.message || "Unknown error";
  if (/abort/i.test(msg)) return "Request canceled";
  if (/404/.test(msg)) return "Not found";
  if (/403/.test(msg)) return "Forbidden";
  if (/timeout/i.test(msg)) return "Request timeout";
  return msg;
}
```

<sub>Source: [`src/state.ts` L497-521](https://github.com/pubky/pubky-explorer/blob/1bd73540a76a/src/state.ts#L497-L521). Type-checked under Explorer's strict tsconfig (SDK 0.6.0). On 0.17.1+, also check `data.reason` for transport failures (see [Errors and uncertain writes](#errors-and-uncertain-writes)). Error names: [`./sdk-js.md`](./sdk-js.md#error-handling).</sub>

## workshop: the end-to-end flow

**Setup** (pinned at `b952363b519a` on the default branch `spanish`): SDK pinned to exactly `0.6.0`; `engines` requires Node `>=20`. Run: `npm run workshop -- --homeserver pubky<z32> --invite INVITE-123`.

**Flow in `workshop.mjs`** ([L110-270](https://github.com/pubky/workshop/blob/b952363b519a/workshop.mjs#L110-L270)):
1. `setLogLevel(level)`, only when `--log` is passed, and **before any Pubky object is created**.
2. `new Pubky()`.
3. Load the keypair: `Keypair.fromRecoveryFile(bytes, passphrase)` reads `./pubky.recovery`. With no file, it calls `Keypair.random()` and writes `createRecoveryFile(passphrase)`.
4. `pubky.signer(keypair)`.
5. `signer.pkdns.getHomeserver()`. If a homeserver is already published, skip signup.
6. `signer.signup(homeserver, invite || null)`, treating the result as a session and reading `.info.publicKey`. **Breaks on 0.10+**, where `signup` returns `void`.
7. `signer.signinBlocking()` with no `clientId`, which creates the real session. **Breaks on 0.10+.** Pass a `clientId`, as in the [hello world](#hello-world-on-vite-starter).
8. `session.storage.putJson('/pub/pubky-workshop/hello.json', payload)`.
9. Read it back publicly with `pubky.publicStorage.getJson`.
10. Read another user's resource with `publicStorage.getText(other)`.

```js
  await session.storage.putJson(DEFAULT_WRITE_PATH, payload);

  // PublicStorage uses addressed URIs: pubky<user>/pub/...
  const selfAddress = `${session.info.publicKey.toString()}${DEFAULT_WRITE_PATH}`;
  const roundtrip = await pubky.publicStorage.getJson(selfAddress);
```

<sub>Excerpt: [`workshop.mjs` L242-250](https://github.com/pubky/workshop/blob/b952363b519a/workshop.mjs#L242-L250) (comment translated from Spanish; three logging lines elided). Run against a local testnet on SDK 0.6.0, 0.12.0 and 0.18.0: the `pubky<z32>/pub/...` address round-trips. In strict TypeScript, cast `selfAddress as Address`, or the call fails with TS2345.</sub>

**Inspection links.** PKDNS Digger takes the **raw z32** key. Explorer's `#p=` takes the `pubky`-prefixed display form or a resource path.

```js
export function pkdnsUrl(publicKeyZ32) {
  return `https://pkdns.net/?id=${publicKeyZ32}`;
}

export function explorerUrl(pubkyOrResource, path = "") {
  if (path) {
    const id = pubkyOrResource.split("/")[0];
    const suffix = path.startsWith("/") ? path : `/${path}`;
    return `https://explorer.pubky.app/#p=${encodeURIComponent(`${id}${suffix}`)}`;
  }
  return `https://explorer.pubky.app/#p=${encodeURIComponent(pubkyOrResource)}`;
}
```

<sub>Source: [`utils.mjs` L15-26](https://github.com/pubky/workshop/blob/b952363b519a/utils.mjs#L15-L26). Executed in Node: outputs of both `explorerUrl` branches and `pkdnsUrl` asserted and identical to upstream.</sub>

## Upstream

- Templates: [README](https://github.com/pubky/pubky-app-templates/blob/a9afa8e3d7ff/README.md) · [basic-pubky-app README](https://github.com/pubky/pubky-app-templates/blob/a9afa8e3d7ff/basic-pubky-app/README.md) · [AGENTS.md](https://github.com/pubky/pubky-app-templates/blob/a9afa8e3d7ff/AGENTS.md) · [live previews](https://templates.pubky.org/) · [Pubky Ring Simulator](https://simulator.pubkyring.app)
- Homeserver docs @ v0.18.0: [scoped encryption keys](https://github.com/pubky/pubky-homeserver/blob/v0.18.0/docs/scoped-encryption-keys.md) · [custom grant proofs](https://github.com/pubky/pubky-homeserver/blob/v0.18.0/docs/CUSTOM_POP.md) · releases [v0.17.1](https://github.com/pubky/pubky-homeserver/releases/tag/v0.17.1), [v0.18.0](https://github.com/pubky/pubky-homeserver/releases/tag/v0.18.0)
- KB: [Developer Guide](https://pubky.org/developer-guide/) ([source](https://github.com/pubky/pubky-knowledge-base-v2/blob/9b6ee9de312d/src/content/docs/developer-guide.md)) · [app architectures](https://github.com/pubky/pubky-knowledge-base-v2/blob/9b6ee9de312d/src/content/docs/app-architectures.md) · [indexing & aggregation](https://github.com/pubky/pubky-knowledge-base-v2/blob/9b6ee9de312d/src/content/docs/indexing-and-aggregation.md) · [pubky.app](https://github.com/pubky/pubky-knowledge-base-v2/blob/9b6ee9de312d/src/content/docs/pubky-app.md) · [Pubky Locks](https://pubky.org/pubky-locks/) · [Pubky Market](https://pubky.org/pubky-market/) · [Explorer](https://github.com/pubky/pubky-knowledge-base-v2/blob/9b6ee9de312d/src/content/docs/pubky-explorer.md) · [SDK](https://github.com/pubky/pubky-knowledge-base-v2/blob/9b6ee9de312d/src/content/docs/sdk.md) · [snippets](https://github.com/pubky/pubky-knowledge-base-v2/blob/9b6ee9de312d/snippets/js/src/developer-guide.ts)
- pubky.app: [README](https://github.com/pubky/pubky-app/blob/b5630c01f5f7/README.md) · [`docs/migrations/social-v1.md`](https://github.com/pubky/pubky-app/blob/b5630c01f5f7/docs/migrations/social-v1.md) · [`docs/error-handling.md`](https://github.com/pubky/pubky-app/blob/b5630c01f5f7/docs/error-handling.md) · [`docs/local-first.md`](https://github.com/pubky/pubky-app/blob/b5630c01f5f7/docs/local-first.md) · [`docs/locks.md`](https://github.com/pubky/pubky-app/blob/b5630c01f5f7/docs/locks.md) · [`docs/shop-embedding.md`](https://github.com/pubky/pubky-app/blob/b5630c01f5f7/docs/shop-embedding.md) · [ADRs](https://github.com/pubky/pubky-app/tree/b5630c01f5f7/docs/adr)
- Explorer: [README](https://github.com/pubky/pubky-explorer/blob/1bd73540a76a/README.md) · [`src/state.ts`](https://github.com/pubky/pubky-explorer/blob/1bd73540a76a/src/state.ts) · workshop: [README](https://github.com/pubky/workshop/blob/b952363b519a/README.md)
- SDK: [npm](https://www.npmjs.com/package/@synonymdev/pubky) · [`pubky.d.ts` @ 0.18.0](https://unpkg.com/@synonymdev/pubky@0.18.0/pubky.d.ts) · [TypeDoc](https://pubky.github.io/pubky-homeserver/js-sdk-typedoc/) · [homeserver releases](https://github.com/pubky/pubky-homeserver/releases) · [`pubky-social-specs` on npm](https://www.npmjs.com/package/pubky-social-specs)
- Help: post on pubky.app with the tag `pubky-support`, or ask in [Telegram](https://t.me/pubkychat).
