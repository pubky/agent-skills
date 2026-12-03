# Pubky Ring integration

How a mobile app gets a capability-scoped **grant** from the **Pubky Ring** authenticator without
ever holding the user's key. This page covers Ring-specific behavior: deeplinks, x-callbacks, QR and
animated migrate-frame input, scoped encryption keys, the expected signer (`spk`) and revocation.
Shared protocol lives elsewhere:

- **Grant model, relays, `pubkyauth://` intent and parameter table, authenticator side:**
  [`auth.md` § Grant auth model](../../pubky/references/auth.md#grant-auth-model),
  [§ Relays](../../pubky/references/auth.md#relays),
  [§ deep links](../../pubky/references/auth.md#pubkyauth-deep-links),
  [§ Authenticator side](../../pubky/references/auth.md#authenticator-side-approving-requests).
- **`spk` semantics and the JS/Rust API:**
  [`auth.md` § Require a specific identity](../../pubky/references/auth.md#require-a-specific-identity-spk).
  This page keeps only the Ring and React Native specifics ([below](#require-a-specific-identity-spk)).
- **`af`, `epk` and `e`:** [`auth.md` § Scoped encryption keys](../../pubky/references/auth.md#scoped-encryption-keys)
  and upstream
  [`docs/scoped-encryption-keys.md`](https://github.com/pubky/pubky-homeserver/blob/main/docs/scoped-encryption-keys.md).
- **Capability syntax, and why to avoid root `/:rw`:** [`auth.md` § Capabilities](../../pubky/references/auth.md#capabilities).
- **Identity, key string formats, homeserver model:** [`concepts.md`](../../pubky/references/concepts.md).
- **RN API surface, types, `Result`/`isErr()`, resumable-flow API table:** [`react-native.md`](./react-native.md)
  ([§ Session types](./react-native.md#session-types),
  [§ Resumable flows](./react-native.md#resumable-cancellable-and-signup-grant-flows)) and
  [`native-ffi.md`](./native-ffi.md).

**Upstream (source of truth):**
Ring [`docs/input-formats.md`](https://github.com/pubky/pubky-ring/blob/main/docs/input-formats.md)
(links, QR, clipboard, callbacks) ·
[`docs/security.md`](https://github.com/pubky/pubky-ring/blob/main/docs/security.md) ·
[`docs/development.md`](https://github.com/pubky/pubky-ring/blob/main/docs/development.md) ·
[`inputParser.ts`](https://github.com/pubky/pubky-ring/blob/main/src/utils/inputParser.ts) ·
[`expectedSigner.ts`](https://github.com/pubky/pubky-ring/blob/main/src/utils/expectedSigner.ts) ·
[`@synonymdev/react-native-pubky`](https://www.npmjs.com/package/@synonymdev/react-native-pubky)
([README](https://github.com/pubky/react-native-pubky/blob/main/README.md),
[`src/index.tsx`](https://github.com/pubky/react-native-pubky/blob/main/src/index.tsx)) ·
[pubky-homeserver `docs/AUTH.md`](https://github.com/pubky/pubky-homeserver/blob/main/docs/AUTH.md) ·
[`docs/grant-session-lifecycle.md`](https://github.com/pubky/pubky-homeserver/blob/main/docs/grant-session-lifecycle.md) ·
[grant-auth migration guide](https://github.com/pubky/pubky-homeserver/blob/main/docs/v0.10-migration/grant-auth.md).

## Versions and drift

- **Checked against Pubky Ring main `d8a0a6b` (2026-11-30).** Native version: iOS
  `MARKETING_VERSION` **2.1** (build 7), Android `versionName "2.1"` (versionCode 32).
  `package.json` says 0.0.32, so do not read the app version from it.
- **Latest release: [v2.1](https://github.com/pubky/pubky-ring/releases/tag/v2.1)** (GitHub release
  2026-11-25, APK assets; store rollout not checked). Everything here is in v2.1 unless marked
  **main only**.
  - First released in v2.1: `spk` (#400), selective encryption approval (#387), the auth flow
    redesign (#401), optional device authentication (#402), developer settings restricted to
    development builds (#393), and removal of the identity notice from auth views (#407). **v2.0 and
    older have none of these**, so users who have not updated see a different consent flow and
    ignore `spk`.
  - **Main only (7 commits after v2.1, in no release):** the QR scan gate (`2a681d2`), Authorized
    Apps ordering (`b763d80`), stable default pubky names (`d8a0a6b`) and an iOS scanner freeze fix
    (`67b5343`). The rest are a dependency bump and merge commits.
- Ring pins **`@synonymdev/react-native-pubky` 0.15.0** (still npm `latest`; no newer RN release).
  It is built from `pubky-core-ffi` (head `cecd67c`, which locks `pubky` **0.16.1**). RN ships
  prebuilt binaries and pins no FFI commit, so the exact FFI commit is an inference.
- crates.io `pubky` and npm `@synonymdev/pubky` are at **0.18.0** (2026-11-09). `spk` first ships
  there, so **RN apps do not have it yet** ([below](#require-a-specific-identity-spk)).
- **Snippet status:** `pubky-knowledge-base-v2` has no RN or Ring snippets, and
  `pubky-homeserver/examples` has only `javascript` and `rust`, so nothing here is KB-CI-verified. The
  RN snippets **type-check under strict `tsc` against the published 0.15.0 typings** and were **not
  run** (native bridge). Everything is pre-1.0. If this page disagrees with your installed typings,
  trust the typings.
- **Ring's README is user-facing only** (install links: App Store, Google Play `to.pubky.ring`,
  GitHub APKs). The integration reference is
  [`docs/input-formats.md`](https://github.com/pubky/pubky-ring/blob/main/docs/input-formats.md).
  Where that doc and Ring's code disagree, this page says so (`secret_export`, legacy direct signup,
  nested callbacks).
- **`docs/AUTH.md`** documents the x-callback params and `spk` (its `spk` section names
  `signin_grant` and the grant exchange). Otherwise it describes only the legacy
  `pubkyauth:///?relay&caps&secret` URL and legacy `AuthToken`. It does not describe the grant model,
  `cid`, `cpk`, `af`, `epk`, `e` or `parent_grant`.
- **Not released, do not use:** delegated (parent/child) grants and the `pubkyauth://parent_grant`
  link. Homeserver and SDK support are on `main` only (not in 0.18.0), and **Ring has no handling
  for them** at `d8a0a6b`. See
  [`auth.md` § Unreleased: parent and child grants](../../pubky/references/auth.md#unreleased-parent-and-child-grants).
- **Removed:** Ring `9d1a888` (2026-09-22, already absent in v2.0) deleted the
  `pubkyring://session?x-success=…` root-grant hand-off. Use the scoped grant flow.

## Two roles: pick the right one

| You are building… | Hold the user's key? | Use |
| :-- | :-- | :-- |
| **A normal app** (almost everyone) | **Never** | `startAuthFlow(caps, clientId)` then `awaitAuthApproval()`. For resumable flows, a custom relay, x-callbacks or encryption keys, use `startGrantAuthFlowWithConfig` + `pollGrantAuthFlow`. Show the URL as a QR code or open it as a deeplink. |
| **A key-holding authenticator like Ring** (rare) | Yes | `parseDeepLink(url)`, then `auth(url, secretKey)` or `authWithCapabilities(url, secretKey, approved)` ([RN § Authenticator side](./react-native.md#authenticator-side)) |

Do not ask for, import or store the user's secret key just to authenticate. The helpers that take a
secret key (`signIn`, `signUp`, `put`, `deleteFile`, `auth`) are for authenticators and key-owning
apps only.

**Authenticator only:** `authWithCapabilities` approves a subset of the request. Verbatim from the
0.15.0 README; type-checked strict against 0.15.0, not run.

```react-native
import { authWithCapabilities } from '@synonymdev/react-native-pubky';

const authRes = await authWithCapabilities(
  pubkyAuthUrl,
  secretKey,
  '/pub/example/:r'
);
```

- The approved string is comma-separated `scope:actions`. An empty string authenticates with no
  capabilities.
- The request must cover every approved scope and action. You may narrow scopes and drop actions,
  including `e`. The SDK rejects a selection outside the original request before anything reaches
  the relay.
- Client identity, relay channel and approval format stay as the link requested
  ([`scoped-encryption-keys.md` § Select capabilities](https://github.com/pubky/pubky-homeserver/blob/main/docs/scoped-encryption-keys.md#select-capabilities-on-the-signing-device)).

## Request a scoped grant via Ring (primary path)

The react-native-pubky 0.15.0 README `startAuthFlow`/`awaitAuthApproval` example with the cookie
variants removed (an authored trim, not a byte copy). Type-checked strict against 0.15.0 (inside an
async function, because of the top-level `return`); not run.

```react-native
import { startAuthFlow, awaitAuthApproval } from '@synonymdev/react-native-pubky';

const startRes = await startAuthFlow('/pub/att.app/:rw', 'my-app.example');
if (startRes.isErr()) {
  console.log(startRes.error.message);
  return;
}
console.log(startRes.value); // Auth URL to present to user

const approvalRes = await awaitAuthApproval();
if (approvalRes.isErr()) {
  console.log(approvalRes.error.message);
  return;
}
console.log(approvalRes.value);
// { homeserver, pubky, client_id, capabilities, grant_id,
//   token_expires_at, grant_expires_at, created_at, grant_secret }
```

Full signatures and types: [`react-native.md`](./react-native.md#session-types) and upstream
[`src/index.tsx`](https://github.com/pubky/react-native-pubky/blob/main/src/index.tsx). The functions
a Ring integration uses: `startAuthFlow`/`awaitAuthApproval` (aliases of
`startGrantAuthFlow`/`awaitGrantAuthApproval`), `startGrantAuthFlowWithConfig`, `saveGrantAuthFlow`,
`restoreGrantAuthFlow`, `pollGrantAuthFlow`, `awaitGrantAuthFlow`, `cancelGrantAuthFlow`, `signOut`,
`listGrants`, `revokeGrant`, `grantEncryptionKeyScopes`, `deriveGrantEncryptionKey`; for
authenticators, `parseDeepLink`, `parseAuthUrl`, `auth`, `authWithCapabilities`.

Ring-relevant type facts (0.15.0):

- `SessionInfo` is `GrantSessionInfo`. Its `homeserver`, `client_id`, `grant_id`,
  `token_expires_at`, `grant_expires_at` and `created_at` fields were added in `19b10fd` (#43) and
  released in **0.14.1**. `pubky` and `homeserver` are **bare z32**.
- `GrantInfo.capabilities` (from `listGrants`) is one comma-joined **string**, not an array.
- `GrantAuthFlowConfig` has **no** `expectedSigner` field. Setting `homeserver` selects signup.
  `approvalFormat` is `'bareGrant' | 'signedApprovalV1'`. `xSource`/`xSuccess`/`xError`/`xCancel`
  set the callbacks.
- `GrantAuthFlowState` is `{ authorizationUrl, clientKeySecret, approvalKeySecret? }`. Both secrets
  are sensitive.

Gotchas:

- **`clientId`:** see [`auth.md` § Grant auth model](../../pubky/references/auth.md#grant-auth-model).
  Ring **does not show it on the consent sheet**. It does show it in the Authorized Apps list, the
  grant detail screen and the revoke sheet, so keep it stable, human-readable and **consistently
  cased** ([ordering](#store-and-revoke-the-grant_secret)).
- **The simple helper is fixed.** `startAuthFlow`/`startGrantAuthFlow` always use the SDK default
  relay, the `signin` kind and the bare-grant format. Use `startGrantAuthFlowWithConfig` to pick a
  relay, sign up through the flow (`homeserver`/`signupToken`), request `signedApprovalV1`, attach
  x-callbacks, or supply your own client secret or key.
- **One global flow slot.** `startAuthFlow`, `startGrantAuthFlowWithConfig` and
  `restoreGrantAuthFlow` share it, so starting or restoring a flow **silently replaces** any pending
  one. `awaitAuthApproval`/`awaitGrantAuthFlow` take the flow out of the slot. With nothing pending,
  they fail with `No auth flow in progress` (legacy await) or `No Grant auth flow is in progress`
  (new APIs).
- **Do not use the `*Cookie` variants** (`startCookieAuthFlow`, `signInCookie`, …). Cookie auth is
  deprecated and insecure ([pubky-homeserver#520](https://github.com/pubky/pubky-homeserver/issues/520)).

## Require a specific identity (`spk`)

`spk` on `pubkyauth://signin_grant` names the identity that must approve. Semantics, privacy
tradeoffs and the JS/Rust API (`expectedSigner` / `.expected_signer(..)`, `pubky` and
`@synonymdev/pubky` **0.18.0+**) are canonical in
[`auth.md` § Require a specific identity](../../pubky/references/auth.md#require-a-specific-identity-spk).
In short: it is a constraint, not a hint; sign-in only; the value is the bare 52-char z32 key
(`publicKey.z32()`), never `pubky<z32>` or `pk:<z32>`; send it only when the app already knows the
user.

**Which Ring honors it:** **v2.1 and later** (`59f1163`, PR #400). **v2.0 and older ignore `spk`**
and show the picker, so the user can approve with another key. The app-side check in the 0.18.0 SDK
then rejects that approval. Always handle the mismatch with a clear "sign in as X" message.

**React Native cannot use `spk` yet.** react-native-pubky 0.15.0 wraps `pubky` 0.16.1 and has no
`expectedSigner`. **Do not hand-append `&spk=` to an RN flow URL.** Ring v2.1 would honor it, but the
0.16.1 flow would not reject an approval from another key, so the app-side guarantee is missing.
Instead, after approval compare `session.pubky` (bare z32) with the expected identity in **z32
form**, and on a mismatch discard the grant (`signOut` it).

**What Ring v2.1+ does with `spk`** (code reading):

- Ring reads `spk` only on `signin_grant`. An empty, malformed (not
  `/^[ybndrfg8ejkmcpqxot1uwisza345h769]{51}[yo]$/`) or repeated `spk` makes the whole link
  **Unknown**.
- Ring reads `spk` from the still-encoded query, and it must equal the `spk` in the fully decoded URL
  that Ring signs. An `spk` hidden inside an encoded callback (`%26spk%3D`) invalidates the request.
- Ring opens that pubky directly, with no picker, even when it holds several. If Ring lacks it, the
  toast is "Pubky not in this Ring". If Ring holds it but cannot authorize with it, the toast is
  "Pubky not set up". The toast does not auto-hide. **No fallback to another pubky and no
  x-callback** in either case, so set your own timeout. This also lets an app probe whether Ring
  holds a key (an accepted upstream tradeoff).
- The per-pubky scanner, the picker and Auto Auth refuse to sign a request for another pubky ("This
  request is for {pubky}. Approve it with that pubky.").
- AUTH.md says the approval screen should show that the app chose the identity. Ring removed that
  notice (`f2f8c2d`, #407). Its consent shows only the identity row (name plus key).
- For `signup_grant`, Ring never carries `spk` into the rebuilt `signin_grant`.

## Resumable flows (survive an app kill)

The OS may kill your app while the user is in Ring. Save the flow state and **poll instead of
awaiting**. API table and semantics:
[`react-native.md` § Resumable flows](./react-native.md#resumable-cancellable-and-signup-grant-flows);
Rust/JS: [`auth.md` § Resume](../../pubky/references/auth.md#resume-after-reload-or-restart).
What matters for Ring:

- **Save and cancel work only while you drive the flow with `pollGrantAuthFlow`.** A pending
  `awaitGrantAuthFlow` owns the native flow, so it can no longer be saved or cancelled. The README
  says: "Use polling when an application needs resumability or cancellation."
- `cancelGrantAuthFlow` only clears the local slot. `saveGrantAuthFlow` fails with `Grant flow does
  not use an exportable local signer` when the flow has no local key.
  `startGrantAuthFlowWithConfig` already returns the state.
- **`GrantAuthFlowState` holds secrets** (`clientKeySecret` = PoP key, `approvalKeySecret` = HPKE
  recipient key). Store it only in the Keychain or Keystore, delete it when the flow completes, fails
  or is cancelled, and never log it.
- `restoreGrantAuthFlow` checks that the saved key matches the URL's `cpk`. After an SDK upgrade, a
  saved signed-approval flow whose URL has `secret` but no `epk` cannot be resumed. Restart it.
- **Keep polling after an `x-cancel` or after no callback**
  ([Cancellation does not recall a grant](#cancellation-does-not-recall-a-grant)).

**AUTHORED** (no upstream source). Type-checked strict against 0.15.0; not run. `secureStore` is a
placeholder for Keychain/Keystore storage.

```react-native
import {
  startGrantAuthFlowWithConfig,
  restoreGrantAuthFlow,
  pollGrantAuthFlow,
  cancelGrantAuthFlow,
  type GrantAuthFlowState,
} from '@synonymdev/react-native-pubky';

// Start: persist the state BEFORE handing the URL to Ring.
const startRes = await startGrantAuthFlowWithConfig({
  capabilities: '/pub/my-app.example/:rw',
  clientId: 'my-app.example',
  xSource: 'My App',
  xSuccess: 'myapp://auth/done',
  xCancel: 'myapp://auth/cancel',
});
if (startRes.isErr()) return;
await secureStore.set('pendingFlow', JSON.stringify(startRes.value));
// Linking.openURL(startRes.value.authorizationUrl) or render it as a QR code

// On launch / foreground: restore if needed, then poll.
const saved = await secureStore.get('pendingFlow');
if (saved) {
  const restoreRes = await restoreGrantAuthFlow(JSON.parse(saved) as GrantAuthFlowState);
  if (restoreRes.isErr()) { await secureStore.delete('pendingFlow'); return; }
}
const pollRes = await pollGrantAuthFlow();
if (pollRes.isErr()) {
  // Retry transient (network) errors; on a terminal error or past your deadline:
  await cancelGrantAuthFlow();
  await secureStore.delete('pendingFlow');
} else if (pollRes.value) {
  await secureStore.set('grantSecret', pollRes.value.grant_secret);
  await secureStore.delete('pendingFlow');
}
// pollRes.value === null: still pending, poll again later.
```

Poll on a timer with your own deadline. When the deadline passes, call `cancelGrantAuthFlow()` and
delete `pendingFlow`, so stale PoP and HPKE secrets do not stay in storage.

## Scoped encryption keys (`e`, `pubky` 0.16+)

Model, risks, permanence (revocation does not take keys back; `e` on a directory covers every file
below it) and the rollout order (homeservers, then signers, then apps; no fallback to a bare grant)
are canonical in [`auth.md` § Scoped encryption keys](../../pubky/references/auth.md#scoped-encryption-keys)
and upstream
[`docs/scoped-encryption-keys.md`](https://github.com/pubky/pubky-homeserver/blob/main/docs/scoped-encryption-keys.md);
RN API: [`react-native.md`](./react-native.md#custom-grant-proofs-and-scoped-encryption-keys).
Request the narrowest scope. For a Ring integration:

- Request `e` on a scope (for example `/pub/chat/:rwe`) **and** set
  `approvalFormat: 'signedApprovalV1'`. Without it, `startGrantAuthFlowWithConfig` fails with
  `encryption key permission requires af=v1` and produces no link. Ring v2.0 and older cannot open
  `af=v1` links.
- After approval, `grantEncryptionKeyScopes(grant_secret)` returns `null` for a bare grant and `[]`
  for a signed approval with no keys. `deriveGrantEncryptionKey(grant_secret, path)` returns a
  32-byte base64 key for an approved **file** path and `null` for a bare grant. For an unapproved or
  directory path it fails with a validation error whose message is `no bundled key covers requested
  path …` or `file content keys require a file path, got directory …` (from `pubky-common` 0.16.1).
  Branch on `isErr()`. The Rust variant names (`OutsideScope`, `DirectoryPath`) do not reach RN, so
  do not match on them.
- **Ring (v2.1+) has one "Allow access to encrypted data" switch for the whole request, default ON,
  and it renders only in the "Show Details" view** (setting `alwaysShowAuthDetails`, default off). A
  user who swipes from the default summary **approves the full request, including `e`, without
  seeing the switch**. Declining strips `e` from **every** scope, keeps `r`/`w`, and drops scopes
  left with no actions. **Handle `[]`.** The details-view warning ("Make sure you trust the service,
  browser, and device… Removing access later won’t take back shared encryption keys.") is not shown
  on the default summary.
- **Silent hang:** if the approval exceeds the relay body limit, the relay returns HTTP 413 to the
  signer. The app receives neither the approval nor the error, so its flow waits until it expires or
  is cancelled. The upstream guide gives a 2 KiB default body limit for `http-relay` 0.7 and
  `pubky-testnet`, so many `e` scopes can hit it in local testing. Poll with your own timeout. Do
  not use an unbounded await.
- Encrypting data with these keys is **your own crypto**. Encrypted storage is not a shipped
  primitive. See
  [`shipped-vs-planned.md` § App-side ciphertext](../../pubky/references/shipped-vs-planned.md#app-side-ciphertext-is-your-own-crypto).

## Store and revoke the `grant_secret`

- **`grant_secret` is a bearer credential** until the grant is revoked or expires. Store it only in
  the Keychain (iOS) or Keystore (Android). **Never** put it in AsyncStorage, Redux, logs or
  analytics.
- **If the grant carries `e`, the secret stays sensitive after revocation or expiry.** A
  signed-approval `grant_secret` embeds the permanent encryption keys, which
  `grantEncryptionKeyScopes`/`deriveGrantEncryptionKey` read offline. Delete it after `signOut` or
  expiry.
- `putWithSession`, `deleteWithSession`, the `session*` storage APIs, `signOut`,
  `revalidateSession`, `listGrants` and `revokeGrant` restore a session from the secret. They accept a
  `grant_secret` or a legacy cookie `session_secret`.
- **One grant, one client.** Restoring a session exchanges the grant for a fresh bearer, so two
  clients holding copies of one `grant_secret` invalidate each other's bearers. Run a separate flow
  for each app or device
  ([`grant-session-lifecycle.md`](https://github.com/pubky/pubky-homeserver/blob/main/docs/grant-session-lifecycle.md)).
- **To revoke your own grant,** call `signOut(grant_secret)`, then delete your stored copy.
- **Listing or revoking other grants** (`listGrants`, `revokeGrant`) needs a **root-capability**
  session. A non-root session gets `403`, so a normal scoped app cannot do it. Skip your own
  `grant_id`, or you revoke the management session. Typed snippet:
  [`react-native.md` § List and revoke grants](./react-native.md#list-and-revoke-grants). Shared
  semantics: [`auth.md` § List and revoke grants](../../pubky/references/auth.md#list-and-revoke-grants).
  The README's sample output shows a `/priv/example/:rw` capability. `/priv` is **alpha, not for
  production, and not encrypted from the operator**
  ([`shipped-vs-planned.md` § `/priv`](../../pubky/references/shipped-vs-planned.md#priv-private-storage-alpha)).

How revocation reaches your app through Ring:

- **Users revoke your app in Ring's Authorized Apps list.** It lists third-party grants (`client_id`,
  issue date, expiry or "Never expires", permissions) and hides grants belonging to Ring's own stored
  sessions and its management session. **Expect your grant to disappear.**
- **List order (main only, `b763d80`; v2.1 shows the homeserver's undefined order).** Grants are
  grouped by `client_id` in **case-sensitive code-unit order** (not alphabetical), newest first
  within a client, then by `grant_id`
  ([`grantOrder.ts`](https://github.com/pubky/pubky-ring/blob/d8a0a6b682388d8574c3a03829918b360c63712d/src/utils/grantOrder.ts#L5-L17)).
  Several grants under one `clientId` show as adjacent rows. Client ids that differ only by case
  sort apart, so never vary the casing.
- **No parent/child grouping.** Ring groups by `client_id` only. The `kind`/`parent_id` listing
  fields are unreleased
  ([`auth.md` § Unreleased](../../pubky/references/auth.md#unreleased-parent-and-child-grants)).
- **Signing Ring out of a homeserver does not revoke your grant.** It revokes only Ring's own grants
  (through a temporary management grant, also revoked). The public mapping, server data and other
  apps' access stay. Switching homeservers in Ring does not move app data
  ([`development.md` § Homeserver setup behavior](https://github.com/pubky/pubky-ring/blob/main/docs/development.md#homeserver-setup-behavior)).
- **Exception:** grant management requires `signedUp && !sourceApp`. Pubkys adopted from Bitkit show
  no grant list.
- **Tell revoked apart from out-of-scope:**
  - `401`, or `revalidateSession` failing with `Session is no longer valid`: the grant was revoked or
    expired. Delete the stored secret and start a new flow. (Full `revalidateSession` error handling:
    [`react-native.md`](./react-native.md#grant-auth-via-ring-no-secret-key).)
  - `403`: your capability does not cover that path or action. **Keep the secret** and fix the
    request, or ask for a wider grant.
  - Keep a sign-out option in your own app as well.

## Deeplink schemes and intents

Ring registers both `pubkyauth://` and `pubkyring://` on iOS and Android. The SDK marks `pubkyring`
deprecated but still parses it. **Emit `pubkyauth://` for auth and signup links.** `migrate`,
`invite` and Ring's `secret_export` use `pubkyring://`. Full link list:
[`input-formats.md` § Links](https://github.com/pubky/pubky-ring/blob/main/docs/input-formats.md#links),
which also says: "Prefer SDK-generated auth links to manually assembled URLs."

The intent is the URL **host**; an empty host (`pubkyauth:///?…`) means `signin`. Parameters per
intent: [`auth.md` § deep links](../../pubky/references/auth.md#pubkyauth-deep-links). What Ring
`d8a0a6b` does with each:

| Intent (host) | What Ring does |
| :-- | :-- |
| `signin_grant` | Shows auth consent. With `spk`, see [above](#require-a-specific-identity-spk). |
| `signup_grant` | Creates a key, signs up, then shows consent. `spk` is ignored. |
| `signin` (legacy cookie; also `pubkyauth:///?`) | Shows auth consent. |
| `signup` (legacy cookie) | Signs up, then shows consent. |
| `direct_signup` | Creates an account with no app authorization. **Use this for account-only links.** |
| `secret_export` | Routes to Import, which **fails** (code reading, not run). |
| `parent_grant` | **Unreleased. Do not emit.** Not handled; ends as **Unknown** (`pubky` 0.16.1 rejects the unknown host; inference from code, not run). |

- **`secret` in an auth link is the relay transport secret, not the user's key.** Secret-export and
  migration links do carry identity recovery material.
- **`hs`, `cpk` and `spk` must be the bare z-base-32 key (`publicKey.z32()`), not the `pubky<z32>`
  display string.**
- **`parent_grant` ("Accounts to Ring") exists only on homeserver/SDK `main`.** Upstream's rollout
  order is homeservers, then SDK and native bindings, then Ring. Details:
  [`auth.md` § Unreleased](../../pubky/references/auth.md#unreleased-parent-and-child-grants) and
  [`docs/delegated-grants.md`](https://github.com/pubky/pubky-homeserver/blob/main/docs/delegated-grants.md).
- **`secret_export` conflicts with Ring's docs.** `input-formats.md` describes it as working. In code,
  Ring imports `details.secret` as-is: the FFI re-encodes it as base64url without padding, and Ring's
  key derivation hex-decodes
  ([`keypair.rs`](https://github.com/pubky/pubky-core-ffi/blob/cecd67c/src/keypair.rs#L7-L11)), so
  import fails with "Failed to get public key from secret key". Do not rely on it.
- **Legacy direct signup (`pubkyauth://signup?hs=..[&st=..]`):** `input-formats.md` says Ring treats
  it as direct signup, but `pubky` 0.16.1 (inside RN 0.15.0) requires `caps`, `relay` and `secret` on
  `signup`, so native parsing fails first. Ring's unit test mocks the parser. **Emit
  `direct_signup`.**

**Ring's transport check is stricter than the SDK parser.** A grant link counts only if it has
`relay` **and** either `secret` **or** both `approval_format === 'signed_approval_v1'` and
`ephemeral_public_key` (so `epk` without `af=v1`, which `pubky` 0.16.1 accepts, is rejected). A link
that fails falls through: a signin-type link becomes **Unknown**; a signup-type link with `hs` is
**downgraded to DirectSignup**, so Ring creates the account but does no app authorization and your
flow never completes.

**Never build grant links by hand.** Use the URL your flow returns, because `cpk` (and `epk`) must
match keys the flow holds. A recognition example is in
[`auth.md` § deep links](../../pubky/references/auth.md#pubkyauth-deep-links).

Parsing notes for authenticators:

- In 0.15.0, `PubkyAuthDetails` and `PubkyDeepLinkDetails` have `approval_format`
  (`'bare_grant' | 'signed_approval_v1'`) and `ephemeral_public_key`, and `secret` is optional on
  both. Do not assume `secret` is present.
- Before parsing, Ring normalizes malformed input (stray `pubkyring://` prefixes, `pubkyauth///`,
  `pubkyring://signin|signup|direct_signup`, `pubkyauth://<route>/?`). **Do not rely on this. Emit
  well-formed URLs.**

## x-callback return to your app

Set callbacks with the `xSource`/`xSuccess`/`xError`/`xCancel` fields of
`startGrantAuthFlowWithConfig`. The SDK encodes each value once and never emits the legacy `callback`
key. Parameter semantics:
[`AUTH.md`](https://github.com/pubky/pubky-homeserver/blob/main/docs/AUTH.md).

| Param | What Ring does with it |
| :-- | :-- |
| `x-source` | Parsed but **not displayed**. The consent title is always "Authorize". |
| `x-success` | Opened unchanged after success. |
| `x-error` | Opened with `errorCode` and `errorMessage` query params appended (`?` or `&` as needed, URL-encoded), for non-device-auth failures. |
| `x-cancel` | Opened unchanged after a deny, the 60 s consent timeout, or closing/back-navigating the consent sheet. Only the consent sheet opens it. |

**`x-error` can be followed by `x-cancel`.** After an `AUTH_FAILED` x-error, the consent sheet stays
open (the request is not marked finished), so the 60 s timer later also opens `x-cancel` (code
reading). Treat both as hints only.

**When Ring sends no callback at all** (not exhaustive; anything that stops before the consent sheet
sends none):

- The `spk` pubky is missing or not set up (toast only).
- Without `spk`, Ring has no authorizable pubky (toast only), or the user dismisses the pubky picker.
  (Ring uses a single authorizable pubky directly and shows the picker only when it holds several.)
- Building the consent payload fails (toast only).
- The user cancels the device-auth prompt (silent). Other device-auth errors (unavailable, busy,
  failed) show a toast but do **not** open `x-error`. You may hear nothing until the 60 s timeout
  opens `x-cancel` (code reading, not run).
- Your scheme is not registered. `Linking.openURL` fails, Ring only logs a warning, and the user
  stays in Ring.

Other rules:

- **Do not put nested queries containing `&` in callbacks on auth or signup links.** From code
  reading, not a run, and it **contradicts both `input-formats.md`** (encode the nested URL as one
  value and it survives) **and `AUTH.md`** (authenticators decode exactly once). Ring decodes the
  **whole** input with `decodeURIComponent` up to 3 times, then the native parser splits the query
  on `&`. So `x-cancel=bitkit%3A%2F%2Fcb%3Fnonce%3Dabc%26reason%3Duser` is cut to
  `bitkit://cb?nonce=abc`. Only invite links use Ring's decode-once parser on the still-encoded
  query.
- `callback` is still parsed as a fallback for `x-success`. Emit `x-success`.
- Callbacks are **untrusted navigation hints**, not proof of approval. Put a nonce in them and check
  it. Only a session returned by `awaitAuthApproval`/`pollGrantAuthFlow` proves approval.
- Error codes Ring sends: `AUTH_FAILED`, `AUTH_ERROR`, `SIGNUP_FAILED`, `SIGNUP_ERROR`, `OFFLINE`,
  `INVITE_FAILED`, `INVITE_ERROR`.

### Cancellation does not recall a grant

From Ring's [`security.md`](https://github.com/pubky/pubky-ring/blob/main/docs/security.md): "A native
authorization already submitted to the SDK cannot currently be recalled. Cancellation suppresses
subsequent steps and UI/callback success, but does not undo a grant already issued by the server."
Ring aborts `performAuth` when it goes to the background (unless an OS prompt is active), and the
60 s timer or a sheet dismissal can open `x-cancel` while authorization is in flight. **Your app can
get `x-cancel`, or no callback, and still receive an approval over the relay.** Treat the relay result
as authoritative. Do not cancel the flow because `x-cancel` arrived; keep polling until your own
deadline.

## What Ring does when a link arrives (predicting UX and timeouts)

Ring internals at `d8a0a6b` (v2.1+ unless marked); they can change without notice.

- **Consent sheet (default summary).**
  - Pubky selection: with `spk`, that pubky; otherwise the only authorizable pubky, or a picker when
    there are several.
  - The title is always "Authorize" ("Authorized" after success). `cid` and `x-source` are not shown.
    The identity row shows the pubky's **stored name** (long names truncated to the first and last 8
    characters) and key. Unnamed pubkys show `pubky #N`. On v2.1 that label comes from list position
    and changes when pubkys are reordered or deleted; on main (`d8a0a6b`) it is stored once and stays
    stable. Bitkit-adopted pubkys show `pubky #N (Bitkit)`. Do not key anything on this name.
  - The summary reads "A service is requesting permission to {read|edit|read and edit|access} your
    <scope> data[, including encrypted data]." The scope label is the `/pub/<seg>/` path segment, so
    **name your `/pub` scope folder meaningfully**. (`/priv/<seg>/` is labeled the same way, but
    `/priv` is alpha and not for production; see
    [`shipped-vs-planned.md` § `/priv`](../../pubky/references/shipped-vs-planned.md#priv-private-storage-alpha).)
    Other paths show raw. If any scope is `/`, the summary reads "all your data".
  - An identity-only request (no actions) reads "A service wants to verify your pubky identity."
  - **Approval is swipe-to-authorize** ("Swipe To Authorize"), not a tap.
- **"Show Details" view** (opt-in, or always when `alwaysShowAuthDetails` is on; default off). It
  lists each scope as Folder/Permissions, shows the identity-only card ("Identity verification",
  "Prove you control this pubky"), and holds the single encrypted-data switch. **The user can decline
  only `e`, and only here.** There is no UI to narrow `r`/`w` or drop scopes.
- **After 60 s with no action, Ring denies automatically** and opens `x-cancel`. The sheet shows a
  draining circular countdown. The timer is cleared only once authorization succeeds, so it keeps
  running while an authorization is in flight.
- **Device authentication (optional, off by default, including on upgrade).** When on, every
  authorization requires an OS user-presence check (iOS LocalAuthentication; Android BiometricPrompt
  with credential fallback). Cancellation, unavailability or lockout never approves. It also disables
  Auto Auth. It does not revoke existing remote grants. See
  [`security.md` § Optional device authentication](https://github.com/pubky/pubky-ring/blob/main/docs/security.md#optional-device-authentication).
- **Auto Auth is development-only.** It requires `__DEV__`, device auth off and the setting on, so
  **release builds always show the consent sheet**. With Auto Auth active, Ring calls
  `auth(url, secretKey)` with no subset, approving the full request **including `e`**; failures send
  `AUTH_FAILED`.
- **Approval call.** If the request contains `e`, Ring calls `authWithCapabilities(url, secretKey,
  approved)` (with `e` stripped everywhere if declined). Otherwise it calls `auth(url, secretKey)`,
  which approves everything requested.
- **`performAuth` order:** device-auth challenge (if enabled); a **20 s** network deadline starting
  after that challenge; network check and key load; homeserver signup if the pubky is not signed up;
  then `auth` or `authWithCapabilities`. On failure it signs in again (a **new root session under
  Ring's client id**) and retries once. Afterwards it republishes the homeserver record in the
  background if signup did not already.
- **Ring's client id** is its bundle/application id: iOS `app.pubkyring`, Android `to.pubky.ring` on
  `main`. Ring also ships a legacy-sunset flow toward a replacement Play Store build with id
  `app.pubkyring`, so on Android the client id may be either.
- **Signup and direct signup.**
  - Without network, Ring returns `OFFLINE`.
  - Ring reuses a pubky already tied to the same `st`, and skips signup if that pubky is already
    signed up. Otherwise it generates a mnemonic and keypair and signs up.
  - If signup fails and other signed-up pubkys exist, Ring falls back to auth consent.
  - For `signup_grant`, Ring then rebuilds
    `pubkyauth://signin_grant?relay&[secret]&caps&cid&cpk[&af=v1][&epk]`. The x-callbacks travel
    separately, and `spk` is never carried.
  - `direct_signup` stops after the account is created.
- **Ring's own session storage is a pattern worth copying.** Redux holds only non-secret metadata
  (`{id, grant_id, capabilities, created_at}`, plus optional `homeserver`/`cleanupOnly`). The secrets
  live in the Keychain, keyed by a uuid v5 of `grant_secret`.
- **Ring ↔ Bitkit shared keys are not an integration surface.** They use a native store gated by
  signing key and team. Adopted pubkys can authorize, but Ring refuses homeserver signup for them,
  hides their grant management and skips them in migrate export.

## QR and clipboard input

Ring has **no general scanner**. One parser
([`inputParser.ts`](https://github.com/pubky/pubky-ring/blob/main/src/utils/inputParser.ts) `parseInput`,
documented in [`input-formats.md`](https://github.com/pubky/pubky-ring/blob/main/docs/input-formats.md))
handles camera QR, paste and gallery images. It recognizes a deeplink, a 12-word BIP39 phrase, a
secret key, an invite (`XXXX-XXXX-XXXX` or `pubkyring://invite/XXXX-XXXX-XXXX`) and animated migrate
frames, in this order:

1. Trim and decode (the whole input, up to 3 `decodeURIComponent` passes).
2. Migration frames.
3. Native SDK parse of auth, signup, direct-signup, grant and secret-export links.
4. An invite in a URL path, then a standalone invite.
5. A recovery phrase or secret key, including a lowercased 12-word retry.
6. Unknown.

Each screen then applies its own allow-list (`d8a0a6b`):

| Scanner / input | Accepts |
| :-- | :-- |
| A pubky's **Authorize** scanner (`AuthScanner`, opened from a pubky card or detail) | Everything; routes each action |
| Add Pubky → **Scan QR** (`AddPubkyScanner`, signup mode) | Signup, DirectSignup, Invite. Rejects auth links (invalid-invite toast). |
| Add Pubky → **Import** | Import (phrase or secret key), Migrate |
| Settings → **Migrate** (`MigrateScanner`) | Migrate frames only |
| Setup (homeserver invite) scanner and paste (`homeserverSignupInput`) | Direct-signup links, invites and, for custom non-Synonym servers, opaque plain tokens. Rejects signup and auth links. A `direct_signup` link here only fills a draft (server plus invite) for the current pubky. |

Consequences:

- **A `signin_grant` QR must be scanned from a pubky's Authorize scanner or arrive as a deeplink.**
  The Add Pubky scanner rejects it.
- **New-key onboarding** (`direct_signup`, `signup_grant`) works by deeplink, the Add Pubky scanner
  or the Authorize scanner.
- The scanner's gallery button decodes a QR from a **photo-library image** (first decoded value only;
  not mentioned in `input-formats.md`).
- **Encrypted `.pkarr` recovery files** are imported through Ring's file-import flow with a
  passphrase. Do not paste them.

**Rescanning your auth QR after a failed scan** (offline, invalid link):

- **v2.1 and older:** the scanner ignores a code identical to the last one read until it is closed.
  The user must close and reopen the scanner to retry the same QR.
- **Main only (`2a681d2`,
  [`scanGate.ts`](https://github.com/pubky/pubky-ring/blob/d8a0a6b682388d8574c3a03829918b360c63712d/src/components/Camera/scanGate.ts)):**
  a per-scanner gate ignores every read until the previous handler settles, and ignores a handled
  value until it has been out of view for **2 s** (a code held in view is handled once). Any other
  value is handled at once. The user retries by pointing away for about 2 s and back. Closing the
  scanner resets the gate. Gallery picks skip the cooldown; a pick made while a scan is still
  running is refused with "Still handling the last scan".
- **Do not rotate or regenerate your QR quickly to work around this.** A new flow URL per rotation
  replaces the pending flow ([one global slot](#request-a-scoped-grant-via-ring-primary-path)).

## Key migration: animated QR (`pubkyring://migrate`)

Ring shows one frame per key and cycles them with `AnimatedQR`. Verbatim from Ring `d8a0a6b`
[`MigrateQRCode.tsx`](https://github.com/pubky/pubky-ring/blob/d8a0a6b682388d8574c3a03829918b360c63712d/src/screens/MigrateQRCode.tsx#L132-L165)
(L132-136 and L159-165; whitespace-normalised, JSX collapsed into one comment line; file unchanged
since `f2f8c2d`). Type-checked strict inside a component; generated frames round-tripped through
Ring's own migrate parsing code.

```react-native
const migrateFormattedData = useMemo(() => {
  return keyValues.map((value, index) => ({
    value: `pubkyring://migrate?index=${index}&total=${keyValues.length}&key=${encodeURIComponent(value)}`,
  }));
}, [keyValues]);

// <AnimatedQR data={isRevealed ? migrateFormattedData : placeholderData} startCycleInterval={200} cycleInterval={600} transitionDuration={60000} size={qrSize} />
```

- **Frames are plaintext secrets.** With backup preference `encryptedFile`, `key` is the **raw,
  unencrypted secret key** (the preference label encrypts nothing). Otherwise it is the mnemonic, or
  the secret key if there is no mnemonic. Anyone who captures the frames owns the identity.
- **Ring's precautions:** secrets load only on "Tap to reveal", after device auth if enabled. Key
  values are cleared when hidden, and unreadable keys are reported. A privacy cover hides the screen
  when the app goes inactive on iOS; Android uses `FLAG_SECURE`. Adopted pubkys are skipped. If you
  produce or consume these frames, take the same precautions and never log them.
- **What Ring accepts on receive:** `pubkyring://migrate?` (or `migrate/?`) with integer `index`
  (zero-based) and `total` and a non-empty `key`. The camera stays open across frames, and imports
  are deduplicated by frame index. Each key is tried as a lowercased mnemonic first, then as a secret
  key. Because Ring decodes the whole input first, a `key` containing `&` or `+` is cut or altered
  (`a&b+c` parses as `a`). Real mnemonics and hex secrets round-trip.
- **Frame timing:** Ring shows each frame for 200 ms, easing to 600 ms over 60 s. On main (scan
  gate), a frame already handled is ignored while it keeps reappearing within 2 s, and a frame that
  arrives while another is being handled is accepted on a later appearance. The gate remembers at
  most 32 handled values.
- **A gallery image carries one frame only** (one value is read per pick), so a multi-key migration
  needs the live camera or one pick per frame (untested).
- **`AnimatedQR` props:** `data: {value}[]`; `cycleInterval` (default 600 ms); optional
  `startCycleInterval`, easing to `cycleInterval` over `transitionDuration` (default 5000 ms); `size`
  (default 250).

Backup *restore* and cloud backup are **not shipped**
([`shipped-vs-planned.md`](../../pubky/references/shipped-vs-planned.md)). Ring's README line "Back
up and restore keys using recovery phrases or password-protected files" means **local key import**
in Ring, not homeserver data restore: "A key backup protects your identity; it does not back up the
data stored by your apps." Migrate moves keys between devices. It is not a backup service.
