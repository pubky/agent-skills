# Nexus read API (`/v1` and `/v0`)

Nexus is the hosted **read aggregator** for the Pubky social graph. `nexus-watcher` indexes
homeserver events into the graph (Neo4j) and the cache (Redis). `nexus-webapi` serves REST reads.
**Never write to Nexus.** Write to the author's homeserver through the SDK, and Nexus indexes it.
[`./concepts.md`](./concepts.md#homeserver-write-vs-nexus-read) defines the write/read split and
the event streams behind it. This file covers only the HTTP read surface.

**Which tool to use:**
- **App features** (a feed, a profile, a follower list, search): use this file.
- **Ad-hoc or analytical graph questions** (mutual follows, follow distance, a whole reply thread,
  tag stats): don't chain REST calls. Use the [`nexus-scout` skill](../../nexus-scout/SKILL.md),
  a public, read-only Cypher gateway at `https://nexus-scout.pubky.app` (`POST /v1/query {cypher}`,
  no account or key). It reads a periodically refreshed replica, so results can lag the REST API.
  **The gateway's `/v1/query` path is unrelated to the Nexus REST `/v1` prefix.**

> **`/v1` is the current API. `/v0` is frozen and will be removed.** The upstream README says:
> *"**`/v1`** is the current API, read by the `social/v1` clients. Every new feature lands here."*
> and *"**`/v0`** is **frozen**: fixes only, no new routes or fields. It serves the clients that
> have not moved to `/v1` yet and goes away once they all have; that date is open."*
> - **Write new code against `/v1`.** Use `/v0` only to keep an existing client running, and plan
>   its move (see [`/v1` vs `/v0`](#v1-vs-v0)).
> - **Neither prefix is a stability promise.** Upstream makes none for `/v1`. The service still
>   reports version `0.4.1`, upstream `main` keeps adding `/v1` routes that are
>   [not deployed](#in-upstream-main-not-deployed), and the deploy that introduced `/v1` also
>   [changed live `/v0` behaviour](#what-the-freeze-did-not-freeze).
> - **Check every route, param and shape here against the live Swagger/OpenAPI before you rely on
>   it.** Parse responses defensively, and keep Nexus calls behind your own adapter. Guardrail:
>   [`./shipped-vs-planned.md`](./shipped-vs-planned.md#everything-is-v0).

## Base URLs and source of truth

| Env | API base (new code) | Swagger UI (authoritative) |
| :-- | :-- | :-- |
| Production ("current") | `https://nexus.pubky.app/v1` | <https://nexus.pubky.app/swagger-ui/> |
| Staging ("latest") | `https://nexus.staging.pubky.app/v1` | <https://nexus.staging.pubky.app/swagger-ui/> |
| Local dev | `http://localhost:8080/v1` | `http://localhost:8080/swagger-ui` |

Existing `/v0` clients use the same hosts with `/v0`.

- **OpenAPI JSON, one document per surface** (all three are in the Swagger UI selector):
  `/api-docs/v1/openapi.json` (42 paths), `/api-docs/v0/openapi.json` (43 paths) and
  `/api-docs/static/openapi.json` (3 paths, the `/static` media routes that go with `/v0`). On
  2026-12-01 prod and staging served byte-identical documents. The unversioned
  `/api-docs/openapi.json` returns 404.
- **The version prefix is required.** An unversioned `/stream/posts` returns 404. There is no `/v2`.
- **Detect features by route or param, not by version.** `GET /v1/info` and `GET /v0/info` return
  the same payload, and the version stayed `0.4.1` when `/v1` shipped. On 2026-12-01 prod and
  staging ran commit `2e0b09bd` (2026-11-18), 17 commits behind upstream `main`, with several of
  those commits API-visible. Look for the route or param in the live OpenAPI JSON. Finding it in
  upstream source is not enough.
- **Browser calls work.** Responses carry `access-control-allow-origin: *` and expose
  `x-next-start`. Default body limit 1 MiB, default request timeout 30 s.
- **Local Nexus:** the `pubky-docker` stack runs one on `:8080`. See the
  [`pubky-infra` local-stack reference](../../pubky-infra/references/local-stack.md).

Read the base URL from an env override and fall back to hosted production. Adapted from ai-kit,
which still hardcodes `/v0`:

```js
// Synonym-hosted Nexus; set NEXT_PUBLIC_NEXUS to use a different instance.
const NEXUS_API_BASE_URL = process.env.NEXT_PUBLIC_NEXUS ?
  `${process.env.NEXT_PUBLIC_NEXUS}/v1` :
  'https://nexus.pubky.app/v1';
```

Verified 2026-12-01 (Node 24): unset, it gave the production base; set to the staging host, it gave
the staging base. `GET <base>/info` returned 200 for both.

**A missing result can mean "not indexed" rather than "absent".** Nexus returns only what this
instance has indexed, and indexing takes time. The primary homeserver is bulk-indexed. Users on
third-party homeservers are indexed one at a time after PKDNS resolution. Coverage rules: upstream
[`docs/decentralization.md`](https://github.com/pubky/pubky-nexus/blob/main/docs/decentralization.md).
Operator detail: [`pubky-infra` nexus-operations](../../pubky-infra/references/nexus-operations.md).
Nexus also skips some data by design
([ADR 0003](https://github.com/pubky/pubky-nexus/blob/main/docs/adr/0003-per-user-migration-to-social-v1.md)):
- Tags are read only from `pubky.app/tags/` and `social/v1/tags/`. Tags in another app's
  `/pub/<app>/tags/` folder are not indexed.
- A new user's writes before their first profile are ignored.

## `/v1` vs `/v0`

Upstream declares every route once and mounts it under both prefixes, and both read the same graph.
40 paths exist under both with the same methods, param names, `limit`/`skip` bounds and error text.
They differ only in these rows (live OpenAPI diff and probes, 2026-12-01):

| | `/v1` (current) | `/v0` (frozen) |
| :-- | :-- | :-- |
| Post kind names (`details.kind`, notification `post_kind`) | `note, article, image, video, link, file, collection, unknown` | `short, long, image, video, link, file, collection, unknown` |
| `kind=` with a name from the other version | **400** (strict, case-sensitive) | **200, silently wrong**: the name is read as `unknown`, so it filters to posts stored as `unknown` (none on production on 2026-12-01, so `[]`) |
| `exclude_kinds` | 1–8 names. `unknown` is accepted, so a client can exclude posts it cannot render. A `/v0` name returns 400 | 1–7 names. `unknown` returns 400 |
| Bookmarks | None: no `source=bookmarks`, no `bookmark` key on `PostView`, no `counts.bookmarks`, no bookmark route | `GET /v0/post/{author_id}/{post_id}/bookmark`, `source=bookmarks`, `bookmark`, `counts.bookmarks` |
| File details | None: no `/files/*` routes, no `attachments_metadata`, no `files` key in bootstrap. `include_attachment_metadata` is **silently ignored** (200) | `GET /v0/files/file/{file_id}`, `POST /v0/files/by_ids`, `include_attachment_metadata` |
| `relationship` on tag objects | Absent. "Viewer tagged this label" is `tag_uri != null` | Present. `true` exactly when `tag_uri` is set |
| Tag label folding | Trimmed and **ASCII**-lowercased | Trimmed and **Unicode**-lowercased |
| Media bytes | `/v1/static/files/{owner_id}/{file_id}/{variant}`, `/v1/static/avatar/{user_id}` | `/static/files/...`, `/static/avatar/...` |

- **The kind mapping is fixed:** `short` ↔ `note`, `long` ↔ `article`; the other names match. The
  same post is `kind: "short"` on `/v0` and `kind: "note"` on `/v1`. `post_kind` is the only
  notification field `/v1` renames.
- **Kind names fail loudly on `/v1` and silently on `/v0`.**
  `GET /v1/stream/posts?kind=short` returns
  ``400 {"error":"Invalid input: Failed to deserialize query string: kind: `kind`: `short` is not a post kind; the kinds are note, article, image, video, link, file, collection, unknown"}``.
  `GET /v0/stream/posts?kind=note` returns `200` filtered to `unknown`-kind posts (`[]` today).
  This applies to `kind` on the post streams, `/stream/posts/keys` and `/search/posts/by_content`.
- **`/v1` has no bookmarks because Nexus never sees them.** Upstream says `social/v1` bookmarks
  live under `/priv/`, which is alpha, not for production and not encrypted from the operator:
  see [`./shipped-vs-planned.md`](./shipped-vs-planned.md#priv-private-storage-alpha). `/v0` keeps
  its bookmark route and source until an upstream cleanup milestone ("R1") that has no date.
- **`/v1` has no file details** because a `social/v1` file is bytes behind `/v1/static` with no
  file node to describe. Build media URLs from the address: see [Files and media](#files-and-media).
- **Tag folding differs only for a non-ASCII uppercase letter.** A label stored as `Ärger` is
  reachable on `/v1` only: `/v0` folds the query to `ärger` and misses it. Neither version falls
  back to the other's rule. This covers `{label}`, `{tag}` and `{prefix}` path params and the
  `tags=` and `domain_tags=` lists.
- **Rate-limit buckets are shared.** `/v0/x` and `/v1/x` draw from one per-client budget, so calling
  both prefixes doesn't double it.

**To move a `/v0` client to `/v1`:**
1. Swap the prefix.
2. Rename kinds in both directions: what you send in `kind`/`exclude_kinds` and what you match in
   `details.kind` and `post_kind`.
3. Stop reading `bookmark`, `counts.bookmarks` and `source=bookmarks`.
4. Replace `tag.relationship` with `tag.tag_uri != null`.
5. Replace `/files/*` lookups and `attachments_metadata` with URLs built from the attachment
   address.
6. Stop assuming a URI contains `/pub/pubky.app/`. See
   [Addresses come in two layouts](#addresses-come-in-two-layouts).

Everything else in this file runs on either prefix unless it is marked `/v0` only or `/v1` only.

### What the freeze did not freeze

The deploy that added `/v1` (commit `2e0b09bd`) also changed live behaviour on **both** prefixes
(probed 2026-12-01):

- `PubkyId` validation and its error text changed. See
  [ID formats](#id-formats-a-common-source-of-400s).
- `?app=` on `/stream/resources` and `/stream/resources/ids` now returns
  `400 {"error":"Invalid input: app is no longer supported; filter by tags"}`. The OpenAPI still
  lists the param, described as removed.
- `UserDetails.links` is always an array of `{title, url}`: `[]` when there are none, never `null`.
- `PostDetails.attachments` is always an array: `[]`, never `null`.
- Per ADR 0003: tags in `/pub/<app>/tags/` are no longer indexed, and homeserver lookup failures
  fail closed.

### In upstream `main`, not deployed

**Call only routes and params that are in the live OpenAPI.** Upstream `main` is ahead of the
deployed commit
([diff](https://github.com/pubky/pubky-nexus/compare/2e0b09bd42c3245f61271e870c50368fc37a56c8...9a69379ec72c72da5d31513008c0333872e167dc))
and adds `/v1` routes such as `GET /v1/user/{user_id}/reach-set`,
`POST /v1/stream/users/details/by_ids` and `GET /v1/resources/changes`, plus new fields and params
such as `relationships.embedded` on post views and `homeserver=true` on `/events`. On 2026-12-01
those routes returned 404 with an empty body on production and the new params were ignored.

## Addresses come in two layouts

App data is moving from `pubky-app-specs` (`/pub/pubky.app/...`, see
[`./app-specs.md`](./app-specs.md)) to `pubky-social-specs` (`/pub/social/v1/...`; its `/priv` parts
are [alpha](./shipped-vs-planned.md#priv-private-storage-alpha)), one user at a time. Design:
[ADR 0003](https://github.com/pubky/pubky-nexus/blob/main/docs/adr/0003-per-user-migration-to-social-v1.md)
(its Status line still reads "Proposed", but the change is merged and deployed). A user's own
`social/v1/profile.json` PUT flips their `epoch` to `v1`. Nexus then rewrites that user's stored
post URIs, attachments and own tag URIs.

| Address | `pubky.app` layout | After the user flips |
| :-- | :-- | :-- |
| Post `uri` | `pubky://<z32>/pub/pubky.app/posts/<id>` | `pubky://<z32>/pub/social/v1/posts/<id>` |
| Tag file (`tag_uri`) | `pubky://<z32>/pub/pubky.app/tags/<id>` | `pubky://<z32>/pub/social/v1/tags/<id>.json` |
| File (attachment) | `pubky://<z32>/pub/pubky.app/files/<13-char id>` | `pubky://<z32>/pub/social/v1/files/<hash>.<ext>` |

- **The layout is per user, not per API version.** Either prefix can return either layout.
- **Never assume a `uri` contains `/pub/pubky.app/`.** Identify a post by
  `(details.author, details.id)`. Nexus keeps one node for both copies, keyed by owner and id.
- The `social/v1` tag file ends in `.json` (upstream watcher source and `pubky-social-specs`). The
  `/v1` OpenAPI `tag_uri` example omits it; don't copy the example.
- **`relationships.replied` / `reposted` follow the *target* author's layout.** They carry the
  target post's stored `uri`, so they change when that author flips. Notifications are stored at
  write time and never rewritten, so ones stored before a flip keep the old addresses. Compare
  posts by `(author, id)`, never by URI string.
- `details.epoch` on a user (`"v0"` or `"v1"`) says which layout that user is in. It is Nexus
  indexing state, not app data.
- **Not observed on production.** On 2026-12-01 no hosted user had flipped: a `nexus-scout` query
  counted all 1,957 users at epoch `v0`, and every sampled URI was a `/pub/pubky.app/` address. The
  `social/v1` shapes above come from the upstream ADR, source and tests. Handle both layouts, and
  test against what the live API returns.
- **This table is what Nexus returns, not a write contract.** The canonical references in this
  skill don't cover the `social/v1` data layout yet. [`./app-specs.md`](./app-specs.md) remains the
  documented write model.

## ID formats (a common source of 400s)

| Param | Format |
| :-- | :-- |
| `user_id`, `author_id`, `viewer_id`, `observer_id`, `tagger_id`, `author` | `PubkyId`: the **raw 52-char z-base-32 key** (`publicKey.z32()`), canonical form |
| `post_id` | 13-char Crockford Base32 Timestamp ID, e.g. `00000039YD9DP` |
| `post_ids[]`, `post_key` | `GlobalPostId` = `"<z32>:<postId>"` |
| `resource_id` | 32-char lowercase hex |
| `{label}`, `tags` | 1–20 characters, trimmed and lowercased ([per-version rule](#v1-vs-v0)), with no commas, colons or whitespace. `tags` is a comma list of 1–5 labels |
| `by_id/{prefix}` / `by_name/{prefix}` | at least 3 chars / non-empty |

**Never pass the `pubky<z32>` display form.** Each bad input fails differently (probed 2026-12-01
on `GET /v0/user/{id}` and `GET /v1/user/{id}`, same results):

| Input | Response |
| :-- | :-- |
| `pubky<z32>` display form, or any other wrong length | `400 {"error":"Invalid input: Validation Error: the string is not 52 ASCII characters"}` |
| 52 chars that are not canonical z-base-32: uppercase, a character outside the alphabet, or a last character other than `y` or `o` | `400 {"error":"Invalid input: Validation Error: invalid public key encoding"}` |
| Canonical 52-char id that is not indexed | `404 {"error":"User not found: <z32>"}` |

The older `Invalid Ed25519 publickey` 400 no longer reproduces. Arbitrary canonical 52-char strings
return the 404, so **a 404 doesn't prove the id is a real key.**

Key formats: [`./concepts.md`](./concepts.md#public-key-string-formats). Post IDs:
[`./app-specs.md`](./app-specs.md#object-ids).

## Endpoint map

Live routes as of 2026-12-01, shown without the version prefix. They exist under both `/v1` and
`/v0` unless marked. The OpenAPI is the contract.

- **Info:** `GET /info`
- **Bootstrap / ingest:**
  - `GET /bootstrap/{user_id}`: sign-in payload for pre-populating a client DB. Keys
    `ids, indexed, notifications, posts, users`; `/v0` adds `files`.
  - `PUT /ingest/{user_id}`: resolves the user's homeserver and records the user. A no-op if Nexus
    already knows the user. Returns 200, or 403 if the homeserver is blacklisted.
- **User:** `GET /user/{user_id}`, plus `/counts` `/details` `/tags` `/taggers/{label}`
  `/followers` `/following` `/friends` `/notifications` `/relationship/{viewer_id}`
- **Post:** `GET /post/{author_id}/{post_id}`, plus `/details` `/counts` `/tags`
  `/taggers/{label}`. **`/v0` only:** `/bookmark`
- **Stream:** `GET /stream/posts`, `GET /stream/posts/keys`, `POST /stream/posts/by_ids`,
  `GET /stream/users`, `GET /stream/users/ids`, `GET /stream/users/username`,
  `POST /stream/users/by_ids`, `GET /stream/resources`, `GET /stream/resources/ids`
- **Tags:** `GET /tags/hot`, `/tags/taggers/{label}`, `/tags/{tagger_id}/{tag_id}`
- **Search:** `GET /search/users/by_name/{prefix}`, `/search/users/by_id/{prefix}`,
  `/search/users/by_tags`, `/search/posts/by_tag/{tag}`, `/search/posts/by_content`,
  `/search/tags/by_prefix/{prefix}`
- **Resource:** `GET /resource/{resource_id}/tags`, `/resource/{resource_id}/tags/{label}/taggers`,
  `/resource/by-uri?uri=<raw uri>`
- **Events:** `GET /events`
- **Files, `/v0` only:** `GET /v0/files/file/{file_id}`, `POST /v0/files/by_ids`
- **Media, `/v1` only:** `GET /v1/static/files/{owner_id}/{file_id}/{variant}`,
  `GET /v1/static/avatar/{user_id}`. The unversioned `/static/*` routes go with `/v0`.

Every route is a `GET` except `PUT /ingest` and the `POST .../by_ids` batch reads, which use `POST`
only to carry an id list (1–100 ids) in the body.

**Don't call these; they return 404 with an empty body on both prefixes:**
- `GET /feeds/global`. For the global feed, use `GET /stream/posts` (below).
- `GET /user/{id}/muted`.
- On `/v1`: anything under `/v1/files/` and `/v1/post/{author_id}/{post_id}/bookmark`.

**ai-kit (`pubky-dev-context.md`) predates `/v1`. Treat it as a `/v0` migration source only.**
Every example there uses `/v0`, `source: 'bookmarks'` and `/files/file/...`, and some param names
are wrong on both prefixes. Live Nexus silently ignores unknown query params and returns 200, so a
wrong name raises no error and has no effect:

| ai-kit | Live |
| :-- | :-- |
| `maxTags` / `maxTaggers` | `limit_tags` / `limit_taggers` |
| hot tags `maxTaggers` | `taggers_limit` |
| `reach: 'all'` | 400: ``Invalid input: Failed to deserialize query string: reach: unknown variant `all`, expected one of `followers`, `following`, `friends`, `wot`, `wot_1`, `wot_2`, `wot_3` `` |
| timeframe list | missing `this_week` |
| `GET /user/{id}/muted` | 404 |

## Post streams: `GET /stream/posts`

Without `source`, the stream defaults to `all` with `sorting=timeline`. For new code:

```js
const response = await fetch(
  "https://nexus.pubky.app/v1/stream/posts?limit=10",
);
const posts = await response.json(); // PostView[]: { details, counts, tags, relationships }
```

This is the KB snippet below with only the prefix changed (upstream has no CI-checked `/v1`
snippet yet). Verified 2026-12-01 against production Nexus (read-only): 200, 10 objects with keys
`counts, details, relationships, tags`, every `details.kind` `note`.

The original, from `pubky-knowledge-base-v2`
[`snippets/js/src/developer-guide.ts`](https://github.com/pubky/pubky-knowledge-base-v2/blob/9b6ee9de312d4c47efc350af37a95195964817e4/snippets/js/src/developer-guide.ts#L78-L85)
(CI type-checks it but never runs it), still targets `/v0`:

```js
const response = await fetch(
  "https://nexus.pubky.app/v0/stream/posts?limit=10",
);
const posts = await response.json();
```

Verified 2026-12-01 against production Nexus: 200, 10 `PostView` objects that also carry
`bookmark`, with `details.kind` `short`.

`source` is a discriminated enum. **Omitting a source's required param returns 400**, e.g.
`?source=following` without `observer_id` returns
`400 {"error":"Invalid input: source 'following' requires 'observer_id' parameter"}`.

| `source` | Required | Notes |
| :-- | :-- | :-- |
| `all` (default) | — | Global timeline |
| `following`, `followers`, `friends` | `observer_id` | **Excludes the observer's own posts** |
| `bookmarks` | `observer_id` | **`/v0` only.** On `/v1` it returns 400 (unknown variant) |
| `author`, `author_replies` | `author_id` | |
| `post_replies` | `author_id` + `post_id` | |
| `collection` | `author_id` + `post_id` of the Collection post | Curator order. **400** if you send `tags`/`kind`/`exclude_kinds`/`locked`/`sorting`/`order`/`start`/`end` |
| `post_collections` | `author_id` + `post_id` of **any** post | The Collection posts that contain it, newest first. **400** on `kind`/`exclude_kinds`/`locked` |
| `wot` | `observer_id` | `depth` 1–3 (default 2). `depth=0` is invalid. Excludes the observer, even through follow cycles |
| `wot_domain` | `observer_id` + `domain_tags` (max 5) | `depth` 0–3 (default 2). `0` is the observer-only "Me" trust set. Returns every post by authors the WoT has tagged. Add `tags=` to scope to a topic. **Includes** the observer's own posts if the observer carries a matching label |

Other params:
- `viewer_id` personalizes the result for a viewer. `observer_id` is the user whose graph defines
  the stream.
- `tags`: comma list of up to 5 labels; a post matches if it has any of them.
- `kind` / `exclude_kinds` take **the kind names of the prefix you call** ([table](#v1-vs-v0)). The
  `/v0` names are the app-specs kinds in [`./app-specs.md`](./app-specs.md#pubkyapppost).
  - **Sending both returns 400.**
  - `exclude_kinds` is strict on both prefixes: an unknown value returns 400.
  - `collection`, `post_collections`, `post_replies` and `author_replies` reject both `kind` and
    `exclude_kinds` with a 400 (e.g. ``Invalid input: `kind` is not supported with `source=collection` ``).
  - `exclude_kinds` never drops a post whose kind is missing. On `/v0` it also never drops an
    unrecognized kind. On `/v1`, send `unknown` to drop those.
- `locked=true` keeps only posts that have a `lock` set (see [Locked posts](#locked-posts-locked)).
  `false` (default) applies no filter.
- `sorting`: `timeline` (default) or `total_engagement`. Ties break by post id, so paging through
  equal scores is best-effort.
- `order`: `ascending` or `descending` (default).
- `start` / `end`: `f64` cursors holding a timestamp or a score.
- `skip` max 10000. `limit` 1–50 (default 10). `limit=51` returns
  `400 {"error":"Invalid input: Failed to deserialize query string: Invalid input: limit exceeds maximum of 50"}`.
- `include_attachment_metadata=true` adds `attachments_metadata: FileDetails[]` on **`/v0` only**.
  `/v1` ignores it.

**Gotchas:**
- `source=collection` drops items that are deleted, unindexed or have a bad URI. A page can be
  **shorter than `limit`**, and `skip`/`limit` paging shifts when posts are deleted.
- `source=post_collections` links are materialized when the Collection is written. If an item is
  indexed **after** the Collection that lists it, the link won't exist until someone edits the
  Collection. An empty result doesn't prove the post is in no Collection.
- `/stream/posts/keys` is a best-effort snapshot and can point at deleted posts. To get the posts,
  call `/stream/posts` or `POST /stream/posts/by_ids`; both drop any ref they can't resolve.
- **The global feed may hide unranked authors.** The deployed code has a
  `[features] hide_unranked_authors` switch. When it is on, the OpenAPI says posts by authors
  outside the trust ranking are left out of `source=all` (any sorting, tags or kind). Sending
  `viewer_id` with `source=all`, `sorting=timeline` and no `tags` brings back the viewer's own
  posts. Upstream defaults the switch to `false`, but no public source says how the hosted
  instance sets it. **Don't treat a post missing from `all` as proof that it isn't indexed.** Fetch
  it by id, and send `viewer_id` so users see their own new posts.

To find which Collections contain a post (Collection model:
[`./app-specs.md`](./app-specs.md#collection-posts-kind-collection)):

```js
// author_id + post_id of ANY post; returns the Collection posts that list it (newest first)
const res = await fetch(
  `https://nexus.pubky.app/v1/stream/posts?source=post_collections` +
    `&author_id=${authorZ32}&post_id=${postId}&limit=10`,
);
if (!res.ok) throw new Error(`Nexus ${res.status}`);
const collections = await res.json(); // PostView[] with details.kind === "collection"
```

Verified 2026-12-01 against production Nexus (read-only): it returned the one Collection that
contains the post. Without `author_id`, the call returns
`400 "source 'post_collections' requires 'author_id' parameter"`.

`POST /stream/posts/by_ids` body: `{ post_ids: GlobalPostId[] /*1-100*/, viewer_id? }`. `/v0` also
takes `include_attachment_metadata?`. **An empty `post_ids` returns 400**
(`post_ids: At least 1 item(s) required`). Unknown body fields are ignored. The OpenAPI lists
200/400/429/500 for this route.

### Locked posts (`locked`)

`locked=true` on `GET /stream/posts` and `GET /stream/posts/keys` returns only posts whose
`details.lock` is set. It matches **every** locked post, whoever the viewer is and whether or not
they unlocked it. It doesn't tell you what a viewer can read.

```js
const NEXUS = "https://nexus.pubky.app/v1";
// locked=true keeps only posts whose details.lock is set (any kind, any viewer).
// Don't combine with kind/exclude_kinds (400); rejected for collection,
// post_collections, post_replies and author_replies sources.
const res = await fetch(`${NEXUS}/stream/posts?locked=true&limit=10`);
if (!res.ok) throw new Error(`Nexus ${res.status}: ${(await res.json()).error}`);
const lockedPosts = await res.json(); // PostView[]; every details.lock is a pubky:// URL
```

Verified 2026-12-01 against production Nexus (read-only, Node 24): 10 posts, each with
`details.lock` set. The error path assumes a JSON body, so a 429 (empty body) throws a
`SyntaxError` there. Use `nexusGet` (below) in real code.

- **Replies are left out.** Every source returns parent posts only, except `source=bookmarks`
  (`/v0` only), which keeps locked replies.
- Upstream tests cover `locked` with the sources `all`, `author`, `following` and `bookmarks`, with
  `sorting=total_engagement`, with `skip`/`limit` and with `viewer_id`. Like `kind`, it is served
  from the graph rather than the Redis cache.
- Send the literal `true` or `false`. The 400s it can return:

  | Request | `error` |
  | :-- | :-- |
  | `locked=true` + `kind` or `exclude_kinds` | ``Invalid input: `locked` cannot be combined with `kind` or `exclude_kinds` `` |
  | `source=post_replies` or `author_replies` | ``Invalid input: `kind`, `exclude_kinds` and `locked` are not supported with `source=post_replies` or `source=author_replies` `` |
  | `source=post_collections` | ``Invalid input: `kind`, `exclude_kinds` and `locked` are not supported with `source=post_collections` `` |
  | `source=collection` | ``Invalid input: `locked` is not supported with `source=collection` `` |
  | `locked=yes` | ``Invalid input: Failed to deserialize query string: locked: provided string was not `true` or `false` `` |

- **A locked post is not private or encrypted.** `lock` is only a schema field, and the post body
  is public. The pubky.app lock convention (a lock file URL and teaser `content`) and the `/priv`
  caveats are in [`./app-specs.md`](./app-specs.md#lock-optional-since-060). Read that before you
  render or describe locked posts.

## User streams: `GET /stream/users`

| `source` | Required / optional |
| :-- | :-- |
| `followers`, `following`, `friends`, `recommended` | `user_id` required |
| `most_followed` | — |
| `influencers` | Optional `user_id` (omit for global). `reach` (default `wot_2`) applies only when `user_id` is set **and** `timeframe` ≠ `all_time` |
| `post_replies` | `author_id` + `post_id` |
| `starter_pack` | `tags` (1–5 interest labels) required |

**`most_followed` lags.** A scheduled job rebuilds it from graph follower counts, once a day at
04:06 UTC in upstream's default config. Follows and unfollows don't update it directly, so a new
follow can take up to a day to show up.

`starter_pack`:
- Works for brand-new accounts.
- Ranks users by the summed TrustRank of their taggers (profile or post tags). Each label is ranked
  separately, and results are interleaved in the order you gave the labels.
- An optional `user_id` excludes that user and everyone they follow. If `user_id` is absent,
  `viewer_id` does the same. An unindexed id excludes nothing.
- `timeframe` keeps only candidates who posted in that window.
- Rejects moderation labels and `skip` > 100.

**Every other source rejects `tags` with a 400.**

**Global `influencers` also caps `skip` at 100** when `timeframe` ≠ `all_time`:
`400 "Invalid input: skip must be at most 100 for source 'influencers' without user_id and a timeframe other than 'all_time'"`.

Other params:
- `reach`: `followers|following|friends|wot|wot_1|wot_2|wot_3`.
- `timeframe`: `today|this_week|this_month|all_time`.
- `depth` above 3 is ignored.
- `preview=true` returns 3 random users and ignores `skip`/`limit`.
- `limit` 1–20 (default 5).

`POST /stream/users/by_ids` body: `{ user_ids /*1-100*/, viewer_id?, depth? }`.

## Search

Every post search returns **keys only**: `[{ post_key: "<z32>:<postId>", score }]`. To get the full
posts, pass the keys to `POST /stream/posts/by_ids`.

| Route | Params | Returns |
| :-- | :-- | :-- |
| `GET /search/posts/by_content` | `q` (2–30 chars, up to 4 terms), `author`, `kind`, `user_id`+`reach`, `skip` (**max 1000**), `limit` 1–100 (20) | `[{post_key, score}]`, in relevance order |
| `GET /search/posts/by_tag/{tag}` | `sorting`, `user_id`+`reach`, `start`/`end`, `skip` (max 10000), `limit` 1–200 (20) | `[{post_key, score}]` |
| `GET /search/users/by_tags` | `tags` (1–5, any match), `user_id`+`reach`, `skip` (max 10000), `limit` 1–200 (20) | `[{user_id, score}]`. Score = number of taggers. Ties sort by user id, descending |

`kind` takes the kind names of the prefix you call. A `/v1` name on `/v0` is not an error: it is
read as `unknown` and filters to posts stored as `unknown`, so
`GET /v0/search/posts/by_content?q=bitcoin&kind=article` returned `200 []` on 2026-12-01.

**Reach-scoped search.** `reach` is `followers|following|friends|wot|wot_1|wot_2|wot_3`; bare `wot`
means depth 2.
- **Send `user_id` and `reach` together.** Either alone returns
  `400 {"error":"Invalid input: user_id and reach should be both provided together"}`.
- Results never include `user_id` itself or its posts.
- `by_content` with `author` returns that author's posts if the author is in reach, otherwise an
  empty list.
- In reach mode, `by_tag` returns only parent posts, never replies, and its `total_engagement`
  score counts taggers, replies and reposts, but not mentions. **`start`/`end` cursors from reach
  mode don't work in non-reach mode, and vice versa.**
- In reach mode, `users/by_tags` keeps the global scores and filters out users not in reach.

```js
const NEXUS = "https://nexus.pubky.app/v1";
const meZ32 = publicKey.z32(); // raw z32, never "pubky<z32>"
// user_id and reach must be sent together (400 otherwise); results never include meZ32's own posts
const searchRes = await fetch(
  `${NEXUS}/search/posts/by_content?q=${encodeURIComponent(q)}` +
    `&user_id=${meZ32}&reach=following&limit=20`,
);
if (!searchRes.ok) throw new Error(`Nexus ${searchRes.status}`);
const hits = await searchRes.json(); // [{ post_key: "<z32>:<postId>", score }]
let posts = [];
if (hits.length > 0) { // by_ids returns 400 for an empty post_ids
  const res = await fetch(`${NEXUS}/stream/posts/by_ids`, {
    method: "POST",
    headers: { "content-type": "application/json" },
    body: JSON.stringify({ post_ids: hits.map((h) => h.post_key), viewer_id: meZ32 }),
  });
  if (!res.ok) throw new Error(`Nexus ${res.status}`);
  posts = await res.json();
}
```

Verified 2026-12-01 against production Nexus (read-only, Node 24, `publicKey` from
`@synonymdev/pubky` 0.12.0 `PublicKey.from(<indexed z32>)`): 20 hits, none by the searcher, all
resolved to `PostView`s. `user_id` without `reach` and an empty `post_ids` each returned 400. For a
global search, drop `user_id`/`reach`.

## Users, posts, tags, notifications

- **WoT tag filtering** applies to `GET /user/{id}`, `/user/{id}/tags`,
  `/user/{id}/taggers/{label}` and `/post/{a}/{p}/tags`. They accept `depth` (1–3) **only together
  with** `viewer_id`: `depth` alone returns
  ``400 {"error":"Invalid input: `depth` requires `viewer_id`"}``. `viewer_id` without `depth`
  returns the global view.
- **"Did the viewer tag this label?"** Check `tag_uri`, not `relationship`:

  ```js
  // Works on /v0 and /v1. `tag.relationship` exists only on /v0.
  const viewerTagged = (tag) => tag.tag_uri != null; // needs viewer_id on the request
  ```

  Verified 2026-12-01 on one post with `viewer_id` set to one of its taggers: on `/v1`, `tag_uri`
  was a `pubky://` tag-file address for the labels the viewer tagged and `null` for the rest; on
  `/v0`, `relationship` was `true` for exactly those labels. Without `viewer_id`, every tag reads
  `false`.
- `/user/{id}/followers|following|friends` return arrays of z32 IDs.
- `/user/{id}/notifications`:
  - Returns `{ timestamp, body }` items. As of 2026-12-01, `body.type` is one of `follow,
    new_friend, lost_friend, tag_post, tag_profile, untag_post, untag_profile, reply, repost,
    mention, post_deleted, post_edited`. Don't fail on unknown types.
  - `post_deleted` / `post_edited` carry `delete_source` / `edit_source`
    (`reply|repost|bookmark|reply_parent|repost_embed|tagged_post`), plus `linked_uri` and
    `post_kind`.
  - `post_kind` uses the kind names of the prefix you call (`"short"` on `/v0`, `"note"` on `/v1`).
    The `/v1` schema requires it on the `tag_post`, `untag_post`, `reply`, `repost`, `mention`,
    `post_deleted` and `post_edited` bodies; on `/v0` it is optional. URIs in notification bodies
    are returned as stored.
  - Supports `start`/`end` and `skip`/`limit`.
  - **`types` filter:** a comma list of 1–12 of the types above (duplicates ignored). An unknown
    value returns
    `400 "Invalid input: Failed to deserialize query string: types: unknown notification type: bogus"`.
    With `types`, `skip`/`limit` count matching notifications only.
  - **A filtered page can be short or empty before the history ends.** Each request scans at most
    10,000 notifications. If it hits that cap before the page fills, the response carries an
    **`X-Next-Start`** header (int64): send it as `start` on the next request. If the header is
    absent, the page is full or the history is exhausted. Don't stop paging on an empty page while
    `X-Next-Start` is present. CORS exposes the header, so browsers can read it.

## Response shapes (summaries; check the Swagger schemas)

- **`PostView`** = `{ details, counts, tags, relationships }`. `/v0` adds `bookmark?`.
  - `details`: required `{ content, id, indexed_at (ms), author (z32), kind, uri, attachments }`,
    plus `lock` (a `pubky://` URL, or `null` when not locked) and `deleted` (bool; required in the
    `/v1` schema, present in live `/v0` responses).
  - `kind` uses the names of the prefix you call. `attachments` is always an array.
  - `uri` is a `pubky://` post address in [either layout](#addresses-come-in-two-layouts).
  - **`lock`:** the OpenAPI calls it the lock server's URL, but on live pubky.app posts it points at
    the creator's lock file, `pubky://<z32>/pub/app.locks/<lockId>.json`. See
    [`./app-specs.md`](./app-specs.md#lock-optional-since-060) for what that means.
  - `counts` = `{ tags, unique_tags, replies, reposts, collections? }`. `collections` is the number
    of Collections that contain the post; treat absent as `0`.
  - `relationships` = `{ mentioned: z32[], replied?: uri|null, reposted?: uri|null }`.
    `mentioned` holds raw z32 user IDs. Only `replied` and `reposted` are `pubky://` URIs.
  - `tags[]` = `TagDetails { label, taggers[], taggers_count, tag_uri? }`. `tag_uri`
    (`string|null`) is the address of the **viewer's** tag file for this label, so it needs
    `viewer_id`. `/v0` adds `relationship`, `true` exactly when `tag_uri` is set.
  - `/v0` only: `PostViewDetailed` adds `attachments_metadata` when requested.
- **`TaggersInfoResponse`** (the `.../taggers/{label}` routes) = `{ users, tag_uri? }`. `/v0` adds a
  required `relationship`.
- **`UserView`** = `{ details, counts, tags, relationship, social_graph_status? }`:
  - `details`: required `{ name, id, links, indexed_at }`, plus `bio`, `image`, `status`
    (`string|null`), `deleted` and `epoch`.
  - `links` is an array of `{ title, url }`, `[]` when the profile has none.
  - `epoch` is `"v0"` or `"v1"`: Nexus indexing state, not part of the profile. A user without one
    reads as `v0`.
  - `relationship` = `{ following, followed_by }`. It is on both prefixes and is unrelated to the
    tag `relationship` flag that `/v1` drops.
  - `counts` keys: `tagged, tags, unique_tags, posts, replies, collections, following, followers,
    friends`. `/v0` adds `bookmarks`. Per the `/v1` schema, `tagged` counts tags the user put on
    other users and posts, `tags` counts tags the user received, and `unique_tags` counts the
    distinct labels among those.
  - **`social_graph_status`** is `new|networked|established|null`:
    - `null` means no ranking is available. **Hide the badge**; don't treat `null` as `new`.
    - It is **not an endorsement**. It describes the account's position in the graph (a high value
      means the account would be expensive to fake), never that the account is trustworthy.

### Deleted posts and users: check `deleted`, not a string

**Render deletion from `details.deleted === true`.** Don't match on a content, name or kind string.

- A deleted post that others still tag, reply to, repost or bookmark stays as a **tombstone**:
  `content: ""`, `kind` forced to the short kind (`"short"` on `/v0`, `"note"` on `/v1`),
  `attachments: []`, `lock: null`, `deleted: true`. It keeps its `uri`, and a reply stays a reply.
- Any other deleted post is hard-deleted, and its routes return 404. **Being listed in a Collection
  does not keep it:** it is hard-deleted and drops out of the Collection.
- A deleted profile that still has relationships becomes a tombstone: `name: ""`,
  `bio`/`status`/`image` `null`, `links: []`, `deleted: true`. Its counts and edges remain.

The deployed Nexus no longer emits a `"[DELETED]"` sentinel for posts or user names.
[`./app-specs.md`](./app-specs.md#the-deleted-keyword) still describes the Nexus side that way; that
part is stale for Nexus reads, but its client-side write rules still apply.

## Pagination and errors

**An out-of-range `limit`/`skip` returns 400; the server doesn't clamp.** The table matched both live
OpenAPI documents on 2026-12-01. Bounds change, so check the OpenAPI.

| Endpoint | `limit` range (default) |
| :-- | :-- |
| stream posts (+ `/keys`) | 1–50 (10) |
| stream users (+ `/ids`) | 1–20 (5) |
| stream users `/username` | 1–20 (20) |
| stream resources (+ `/ids`) | 1–100 (10) |
| user followers/following/friends | 1–200 (50) |
| notifications | 1–100 (20) |
| `limit_tags` / `limit_taggers` | 1–100 (5) |
| `taggers/{label}` | 1–100 (40) |
| `tags/hot` | `limit` 1–40 (40), `taggers_limit` 1–20 (20) |
| `tags/taggers/{label}` | 1–20 (20) |
| search users by_name/by_id | 1–200 (50) |
| search users by_tags | 1–200 (20) |
| search posts by_tag | 1–200 (20) |
| search posts by_content | 1–100 (20) |
| search tags by_prefix | 1–100 (20) |
| events | 1–1000 (500) |

The OpenAPI documents a 400 on every operation except `/info` (41 of 42 on `/v1`, 42 of 43 on
`/v0`).

| Status | Body | Meaning |
| :-- | :-- | :-- |
| 400 | JSON `{"error": "..."}` | Invalid input |
| 403 | JSON | For example, ingest for a user on a blacklisted homeserver |
| 404 | JSON | User, post, file, tag or resource not found. **Treat it as "not indexed yet" and return `null`.** An empty stream returns `200 []` |
| 404 | **Empty, no content-type** | Unrouted path: your code has a bug. Also what a `/v0`-only route returns under `/v1` |
| 408 | — | Request timeout (30 s) |
| 413 | — | Body too large (1 MiB) |
| 429 | **Empty**, plus `Retry-After` (seconds) | Rate limited |
| 500 | JSON | Internal error |
| 503 | JSON `{"error":"Service unavailable: service temporarily unavailable"}` | Media load shedding on the `.../static/files/{owner_id}/{file_id}/{variant}` routes. No `Retry-After`, so back off on your own schedule |

**Rate limits** are per IP, and **one bucket covers both prefixes**. Upstream's default config
defines two buckets:
- **expensive** (20/min, burst 5): `GET stream/users`, `POST stream/users/by_ids`,
  `POST stream/posts/by_ids`, `GET tags/hot`, `GET search/posts/by_content`,
  `GET search/users/by_tags`, `GET bootstrap/{user_id}`, `POST /v0/files/by_ids`, and the media
  `{variant}` file and avatar routes under both `/static` and `/v1/static`. **Image and avatar
  loads share this 20/min bucket**, so a feed UI that loads media in bulk hits it first.
- **default** (300/min, burst 50): every other route, including the legacy
  `/static/files/{owner_id}/{file_id}` redirect and the Swagger/OpenAPI routes.

Upstream's default config sets `enabled = false`, and no public source says whether the hosted
instance turns rate limiting on. **Handle 429 anyway.**

Don't assume every error body is JSON, and tell data 404s apart from route 404s:

```js
async function nexusGet(url) {
  const res = await fetch(url);
  if (res.ok) return res.json(); // JSON routes only: /events is text/plain
  const isJson = res.headers.get("content-type")?.includes("application/json");
  if (res.status === 404 && isJson) return null; // not found / not indexed yet
  if (res.status === 429) {
    const retryAfter = Number(res.headers.get("retry-after") ?? "1"); // body is empty
    throw Object.assign(new Error("Nexus rate limited"), { retryAfter });
  }
  const detail = isJson ? (await res.json()).error : await res.text();
  throw new Error(`Nexus ${res.status}: ${detail || "(empty body: unrouted path?)"}`);
}
```

Verified 2026-12-01 against production Nexus with the `/v1` base (read-only, Node 24): `/info`
returned parsed JSON; an unindexed canonical key returned `null`; `/v1/feeds/global` threw
`Nexus 404: (empty body: unrouted path?)`; a JSON 400 threw `Nexus 400:` with the server's `error`
text. The 429 and 503 branches were run only against a local mock; the live 429 shape (empty body
plus a `Retry-After` integer) rests on the OpenAPI and upstream's rate-limit middleware.

## Files and media

**On `/v1`, build the media URL from the address.** There are no file-details routes. A post's
`details.attachments[]` entries are file addresses, and the file route takes the owner and file id
straight from them:

```js
function nexusFileUrl(fileUri, variant = "main", origin = "https://nexus.pubky.app") {
  // pubky://<owner z32>/pub/pubky.app/files/<13-char id>  or  .../pub/social/v1/files/<hash>.<ext>
  const m = /^pubky:\/\/([^/]+)\/pub\/(?:pubky\.app|social\/v1)\/files\/([^/?#]+)$/.exec(fileUri);
  if (!m) return null; // web URL, another app's object, private file: Nexus holds no bytes
  return `${origin}/v1/static/files/${m[1]}/${m[2]}/${variant}`;
}
```

Verified 2026-12-01 against production Nexus (read-only, Node 24): a real `pubky.app` attachment
built URLs that returned 200 for all four variants, and a web URL returned `null`. **The
`social/v1` branch is verified only as URL construction:** no hosted user has migrated, so no such
file could be fetched; the route accepts the `{hash}.{ext}` form (data 404, not 400). The regex is
looser than upstream's parser for malformed ids; the server answers those with a 400.

- **`GET /v1/static/files/{owner_id}/{file_id}/{variant}`** serves a file of either layout.
  - `file_id` is a 13-char file id or a `{hash}.{ext}` name.
  - `variant` is `main`, `large`, `feed` or `small`. An unknown name returns
    ``400 {"error":"Invalid input: unknown variant `bogus`, expected one of `main`, `large`, `feed`, `small`"}``.
    A variant not valid for the file's content type is also a 400.
  - Add `?dl` to get `Content-Disposition: attachment`.
  - **There is no variant-less form under `/v1`:** `/v1/static/files/{owner_id}/{file_id}` returns
    404.
  - Documented responses: 200/400/404/429/500/503. Live responses carry
    `cache-control: public, max-age=3600`.
- **`GET /v1/static/avatar/{user_id}`** is the same handler as `/static/avatar/{user_id}` (live:
  `image/webp`). It returns 404 when the user is not found, has no profile image, or has an image
  Nexus does not hold: a web URL, another app's object, a non-image file, or a `social/v1` file not
  on disk. It doesn't return 503 under load; it falls back to serving `main` with a short cache TTL.
- **The unversioned `/static/*` routes go with `/v0` and are unchanged:**
  `GET /static/files/{owner_id}/{file_id}/{variant}` and `GET /static/avatar/{user_id}`.
  `GET /static/files/{owner_id}/{file_id}` is **legacy** and returns 308 to the `/main` path. Don't
  build new URLs with it.
- **Variants:**

  | Variant | Images | Video | Other types |
  | :-- | :-- | :-- | :-- |
  | `main` | original upload | yes | yes |
  | `large` | fits 1440 px wide, never enlarged, `image/webp` | — | — |
  | `feed` | 720 px, `image/webp` | — | — |
  | `small` | 320 px, `image/webp` | — | — |

- **`/info` `base_file_url` is a filesystem path on the server** (e.g. `/home/pubky/static/files`),
  not a URL. Don't build media URLs from it.

**`/v0` only: file metadata.**

- `GET /v0/files/file/{file_id}`. `file_id` is the **URL-encoded pubky file URI**:
  `encodeURIComponent("pubky://<z32>/pub/pubky.app/files/<id>")`. For several at once,
  `POST /v0/files/by_ids` with `{ "uris": [...] }` (1–100 URIs).
- `FileDetails` = `{ id, uri, owner_id, indexed_at, created_at, src, name, size, content_type,
  urls, metadata }`. **In live samples `created_at` is in microseconds**, while `indexed_at` is in
  ms.
- **Gotcha: `urls` arrives as a JSON-encoded string.** The OpenAPI declares an object
  `{ main, large?, feed?, small? }`, but the server sends a string. Handle both. Each value is a
  relative path `<owner_id>/<file_id>/<variant>`; the media URL is `<nexus>/static/files/` + value.

```js
// Adapted from pubky-app src/core/application/file/file.ts (types stripped).
let urls;
try {
  urls = typeof file.urls === "string" ? JSON.parse(file.urls) : file.urls;
} catch {
  console.warn("Ignoring file metadata with malformed URL JSON", file.id);
  urls = null;
}
const large = urls?.large && `https://nexus.pubky.app/static/files/${urls.large}`;
```

Verified 2026-12-01 against production Nexus `/v0` (read-only): `urls` came back as a string with
keys `[main, large, feed, small]`, and the built `large` URL returned 200 `image/webp`. If a variant
is absent, fall back to `main`. Videos and non-image files have only `main`.

## Events feed (plain text)

`GET /events?cursor=<n>&limit=<1-1000>` returns **`text/plain`, not JSON**, so don't pass it
through `nexusGet`. `/v1/events` and `/v0/events` are the same route and return identical bodies.
- Each line is `PUT pubky://<pk>/<path>` or `DEL pubky://<pk>/<path>`.
- The last line is always `cursor: <n>`.
- The OpenAPI marks `cursor` as required, but the server also accepts a request without it and
  starts from the beginning.
- Don't filter lines on `/pub/pubky.app/` alone. As users migrate, upstream's design has lines
  carry `/pub/social/v1/...` paths too (not observed on production as of 2026-12-01).

This route is Nexus re-serving the homeserver event stream. For the native homeserver endpoints,
see [`./concepts.md`](./concepts.md#homeserver-write-vs-nexus-read).

```js
const res = await fetch("https://nexus.pubky.app/v1/events?cursor=0&limit=500");
const lines = (await res.text()).trimEnd().split("\n");
const nextCursor = lines.at(-1)?.replace("cursor: ", "");
const events = lines.slice(0, -1); // "PUT pubky://..." | "DEL pubky://..."
```

Verified 2026-12-01 against production Nexus: `text/plain` with 500 `PUT`/`DEL` lines and a
numeric `nextCursor`.

## Upstream references

- Swagger (source of truth; selector offers `v1`, `v0` and `static`):
  <https://nexus.pubky.app/swagger-ui/> (staging: <https://nexus.staging.pubky.app/swagger-ui/>)
- OpenAPI: <https://nexus.pubky.app/api-docs/v1/openapi.json>,
  <https://nexus.pubky.app/api-docs/v0/openapi.json>,
  <https://nexus.pubky.app/api-docs/static/openapi.json>
- Repo README, "Accessing the API": <https://github.com/pubky/pubky-nexus#-accessing-the-api>
- `/v1` design and the per-user `social/v1` migration:
  [ADR 0003](https://github.com/pubky/pubky-nexus/blob/main/docs/adr/0003-per-user-migration-to-social-v1.md)
- Indexing coverage: <https://github.com/pubky/pubky-nexus/blob/main/docs/decentralization.md>.
  Docs: <https://pubky.org/explore/pubky-apps/indexing-and-aggregation/pubky-nexus/>
- `locked` filter: [pubky-nexus#1207](https://github.com/pubky/pubky-nexus/commit/1e61c2768aa23fc0dcd1501aa7ac31f98de74ee1)
- Ad-hoc graph queries: [`nexus-scout` skill](../../nexus-scout/SKILL.md)
  (<https://nexus-scout.pubky.app/llms.txt>)
- Running your own Nexus: [`pubky-infra` nexus-operations](../../pubky-infra/references/nexus-operations.md),
  [local stack](../../pubky-infra/references/local-stack.md)
- Canonical Pubky concepts: [`./concepts.md`](./concepts.md#homeserver-write-vs-nexus-read),
  [`./app-specs.md`](./app-specs.md),
  [`./shipped-vs-planned.md`](./shipped-vs-planned.md#everything-is-v0)
