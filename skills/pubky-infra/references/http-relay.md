# Run the HTTP relay

`http-relay` is a store-and-forward HTTP mailbox. A producer `POST`s one payload to an inbox ID. A consumer long-polls `GET` and acknowledges with `DELETE`. Pubky uses it to carry the [`pubkyauth` handshake](../../pubky/references/auth.md#relays). This file covers running the relay (binary, Docker, embedded), deploying it behind a proxy, the `/inbox` API, the TTL, persistence and CORS flags, and the rule that **inbox IDs are bearer secrets**.

> **This is not the pkarr relay.** For DHT publish and resolve from browsers, see [`dns-and-relays.md`](./dns-and-relays.md). For where relays fit in the protocol, see [`concepts.md`](../../pubky/references/concepts.md). For how the SDK picks the inbox or link channel and encrypts payloads, see [`auth.md#relays`](../../pubky/references/auth.md#relays).

## Version and upstream

- **Latest: 0.8.1** (crates.io and GitHub release, 2026-11-12). `rust-version = "1.89"`, edition 2021. `http-relay = "0.8"` resolves to it. 0.7.0 (2026-03-10) declared no MSRV.
- **0.8.1 is a patch release: no flag, route, status code or Rust API changed** ([CHANGELOG](https://github.com/pubky/http-relay/blob/a7be0f4/CHANGELOG.md#L9-L26)). **If you run 0.8.0, upgrade.** 0.8.1:
  - fixes a bug that let one client block every other client's long-polls for new IDs (see [Limits](#limits));
  - stops waiting for a disk sync on most writes with `--persist-db`, at a durability cost (see [Persistence](#persistence));
  - adds request-rate limits (`limit_req`) to the Nginx example in DEPLOY.md (see [Nginx example](#nginx-example)).
- **0.8.0 breaking changes** ([CHANGELOG](https://github.com/pubky/http-relay/blob/a7be0f4/CHANGELOG.md#L28-L106); dated 2026-11-11 there, published 2026-11-12):
  - The crate exports only `HttpRelay` and `HttpRelayBuilder`. Storage and waiting-list types are private.
  - The MSRV is 1.89.
  - **A full store returns `503` instead of evicting the oldest entry.**
  - New: per-client limits, `--trusted-proxy`, `secure_delete`, and sandbox headers on relayed messages.
- **Released Pubky crates still embed 0.7. `pubky-homeserver` `main` embeds 0.8.1.**
  - The latest release (tag `v0.18.0`, `pubky-testnet` 0.18.0 on crates.io) pins `http-relay` `0.7`. Its testnet relay behaves like 0.7: no per-client limits, FIFO eviction when full, and `404 Entry expired`.
  - `main` has `http-relay = { version = "0.8", default-features = false }` ([`Cargo.toml`](https://github.com/pubky/pubky-homeserver/blob/ebc4e28/Cargo.toml#L60)) and locks 0.8.1, but no release includes it yet. A testnet built from `main` behaves like 0.8.1.
  - To see which version your build embeds, run `cargo tree -i http-relay`.
- The README (`http-relay = "0.8"`) and `openapi.yaml` (`0.8.1`) match 0.8.1.

Sources (link, don't copy): [repo + README](https://github.com/pubky/http-relay) · [DEPLOY.md](https://github.com/pubky/http-relay/blob/a7be0f4/DEPLOY.md) · [CHANGELOG](https://github.com/pubky/http-relay/blob/a7be0f4/CHANGELOG.md) · [docs.rs](https://docs.rs/http-relay) · [crates.io](https://crates.io/crates/http-relay) · [releases](https://github.com/pubky/http-relay/releases) · [`openapi.yaml`](https://github.com/pubky/http-relay/blob/a7be0f4/openapi.yaml)

## Run the binary

Install with `cargo install http-relay` (Rust 1.89 or newer), or download a prebuilt v0.8.1 binary from [Releases](https://github.com/pubky/http-relay/releases/tag/v0.8.1): Linux arm64, x64 and x64-musl; macOS arm64 and x64; Windows arm64 and x64. The prebuilt binaries include all features.

```bash
# Default: bind to 127.0.0.1:8080 (localhost only)
http-relay

# Bind to all interfaces (for Docker, behind a reverse proxy)
http-relay --bind 0.0.0.0

# Custom configuration
http-relay --bind 0.0.0.0 --port 15412 --inbox-cache-ttl 300 --inbox-timeout 25 -vv
```

<sub>Source: [README](https://github.com/pubky/http-relay/blob/a7be0f4/README.md#L61-L70), verbatim. Executed locally against http-relay 0.8.1: every line starts and serves `GET /`. **15412 is the relay port of the Pubky testnet and pubky-docker**, so the last line fails with `Address already in use` while a testnet is running. Pick another port. `-vv` logs inbox IDs (see [Security](#security-inbox-ids-are-bearer-secrets)), so don't use it in production.</sub>

Flags are defined in [`src/main.rs`](https://github.com/pubky/http-relay/blob/a7be0f4/src/main.rs#L16-L92) and listed in the [README table](https://github.com/pubky/http-relay/blob/a7be0f4/README.md#L74-L89).

| Flag | Default | Notes |
| :-- | :-- | :-- |
| `-b, --bind <IP>` | `127.0.0.1` | Don't let the internet reach the relay port (see [Deploy](#deploy-behind-a-reverse-proxy)). |
| `-p, --port <u16>` | `8080` | `0` picks a random port. |
| `--inbox-timeout <SECS>` | `25` | Long-poll limit for `GET` and `/await`. |
| `--inbox-cache-ttl <SECS>` | `300` | Message lifetime, **counted from the `POST`**. An ACK doesn't extend it. |
| `--max-body-size <BYTES>` | `2048` | A larger body gets `413`. |
| `--max-entries <N>` | `10000` | Caps both stored entries and IDs with waiting requests. See [Limits](#limits). |
| `--max-entries-per-client <N>` | `100` | Unacknowledged messages per client. Must be at least 1. |
| `--max-waiting-per-client <N>` | `100` | Open waiting requests per client. Since 0.8.1 it also caps how many IDs the client is waiting on. Must be at least 1. |
| `--trusted-proxy <CIDR>` | none | Repeatable. A bare IP means `/32` or `/128`. See [Client IPs](#client-ips---trusted-proxy). |
| `--persist-db <PATH>` | none | SQLite file. Exists only with the `persist` feature. See [Persistence](#persistence). |
| `--cors-allow-all` | off | See [CORS](#cors). |
| `--link-timeout <SECS>` | `600` | Legacy `/link` only. |
| `-v` (repeatable) / `-q` | warn | `-v` info, `-vv` debug, `-vvv` trace; `-q` off. `RUST_LOG` overrides both. |

- **Stop it with SIGINT, not SIGTERM.** The binary waits on `ctrl_c()` ([`main.rs`](https://github.com/pubky/http-relay/blob/a7be0f4/src/main.rs#L131)) and has no SIGTERM handler. Use `docker run --stop-signal SIGINT`, `KillSignal=SIGINT` in systemd, or your supervisor's equivalent. (Inferred from Linux and Docker behaviour, not stated upstream: as PID 1 in a `scratch` container it ignores SIGTERM, so a plain `docker stop` sends SIGKILL after 10s.)
- **The shutdown grace period is 1 second** ([`server.rs`](https://github.com/pubky/http-relay/blob/a7be0f4/src/server.rs#L416-L433)). `shutdown()` stops accepting connections, waits up to 1s for open requests, then returns the server task's error. It cuts off long-polls (25s by default), so clients must reconnect.
- **Health check:** `GET /` returns `200` with body `Http Relay`. With `--trusted-proxy 127.0.0.1`, a direct check from the relay host without `X-Forwarded-For` gets `400`. Check through the proxy (`curl https://relay.example.com/`), or send the header:

```bash
curl -H "X-Forwarded-For: 127.0.0.1" http://127.0.0.1:8080/
# Http Relay
```

<sub>Source: [DEPLOY.md](https://github.com/pubky/http-relay/blob/a7be0f4/DEPLOY.md#L236-L252), verbatim. Executed locally against 0.8.1 with `--trusted-proxy 127.0.0.1`: `200 Http Relay` with the header, `400 Invalid X-Forwarded-For header` without it.</sub>

## Deploy behind a reverse proxy

**Upstream doesn't support exposing the relay directly to the internet** ([DEPLOY.md](https://github.com/pubky/http-relay/blob/a7be0f4/DEPLOY.md#L6-L35)). The relay has no authentication, no request-rate limits, no request-read timeout and no connection limit. Put a proxy that parses HTTP in front of it: Nginx, HAProxy in HTTP mode, or Caddy. TCP-only proxies (nginx `stream`, HAProxy TCP mode) aren't enough. The proxy must provide:

- **TLS.** Every path contains an inbox ID. Without TLS, anyone between client and relay can read the IDs and take over the inboxes.
- **Slow-client timeouts and full request buffering:** `client_header_timeout` and `client_body_timeout` (10s), and `proxy_request_buffering on` (the Nginx default). Without them, slow clients can use up file descriptors. `client_body_timeout` only limits the time between two reads, so buffering is what keeps slow bodies away from the relay.
- **Per-address connection and request-rate limits:** `limit_conn_zone`/`limit_conn` and `limit_req_zone`/`limit_req`. The relay limits neither ([DEPLOY.md](https://github.com/pubky/http-relay/blob/a7be0f4/DEPLOY.md#L116-L119)).
- **A read timeout longer than the longest long-poll:** over 25s for `/inbox`, and over 10 minutes if you serve `/link`. Upstream uses `proxy_read_timeout 11m`.
- **An `X-Forwarded-For` header that the proxy sets:** `proxy_set_header X-Forwarded-For $remote_addr;` (replace) or `$proxy_add_x_forwarded_for` (append). **Never pass the client's header through unchanged.**

Start the relay so it trusts only an Nginx on the same host:

```bash
http-relay --bind 127.0.0.1 --port 8080 --trusted-proxy 127.0.0.1
```

<sub>Source: [DEPLOY.md](https://github.com/pubky/http-relay/blob/a7be0f4/DEPLOY.md#L127-L131), verbatim. Executed locally against 0.8.1.</sub>

### Nginx example

**Copy the Nginx config from [DEPLOY.md](https://github.com/pubky/http-relay/blob/a7be0f4/DEPLOY.md#L137-L169) rather than writing your own**, then replace `relay.example.com` and the certificate paths. The two `limit_*_zone` lines go in the `http` block. Everything else goes in the `server` block. What it sets, from its [notes](https://github.com/pubky/http-relay/blob/a7be0f4/DEPLOY.md#L171-L203):

- **Connections:** `limit_conn relay_connections 1000;` per client address. The value is high because many users can share one IP address.
- **Request rate (new in 0.8.1):** `limit_req_zone $binary_remote_addr zone=relay_requests:10m rate=100r/s;`, then `limit_req zone=relay_requests burst=300 nodelay;` and `limit_req_status 429;`. Each address gets 100 requests per second plus bursts of up to 300 more. Nginx answers the rest with `429`. The relay handles one database operation at a time, so a client that floods it slows down every other client.
- **Size `rate` and `burst` to your users:** allow about 1 request per second for each active user behind one address, and a burst of about 3 requests per user. The example allows 100 active users per address. A long-poll counts once when it starts, not while it waits.
- **An Nginx `429` isn't a relay `429`** (inferred from [Nginx behaviour](https://nginx.org/en/docs/http/ngx_http_limit_req_module.html#limit_req_status), not stated upstream). The relay's `429`s carry a `Retry-After` header and a `text/plain` body that names the limit (see [Limits](#limits)). A `limit_req` rejection comes from Nginx: it has neither that body nor, by default, a `Retry-After` header. If users hit it, raise `rate` and `burst` in Nginx. No relay flag changes it.
- **IPv6:** `$binary_remote_addr` is the full client address. An IPv6 host usually has a whole /64 and can use a new address for each connection, so neither `limit_conn` nor `limit_req` holds it back, and Nginx can't group addresses by network. The relay limits waiting requests per IPv6 /56, but not connections or request rates. If IPv6 abuse is a concern, limit both per network in front of Nginx, for example in a firewall or a CDN.
- **HTTP/2:** `http2 on;` needs Nginx 1.25.1+ (older versions use `listen 443 ssl http2;`). Nginx talks HTTP/1.x to the relay.

**Behind a CDN** (for example Cloudflare) in front of Nginx, add these directives (`ngx_http_realip_module`) to the relay's `server` block: `set_real_ip_from <range>;` for each published CDN range, plus `real_ip_header X-Forwarded-For;` and `real_ip_recursive on;`. The relay config doesn't change ([DEPLOY.md](https://github.com/pubky/http-relay/blob/a7be0f4/DEPLOY.md#L205-L222)). Upstream says this makes `limit_conn` and the forwarded header use the real client address. `limit_req` uses the same `$binary_remote_addr`, so without these directives, all users behind one CDN address would share one connection bucket and one rate bucket (inferred).

### Client IPs (`--trusted-proxy`)

Per-client limits are counted per client address, so the relay must know the real client IP ([DEPLOY.md](https://github.com/pubky/http-relay/blob/a7be0f4/DEPLOY.md#L37-L71)).

- **Without `--trusted-proxy`**, the relay ignores `X-Forwarded-For` and treats the TCP peer as the client. Behind a proxy, every user then shares the proxy's address and one per-client allowance (100 messages, 100 waiters), so users soon get `429` (inferred from the code). **Always set `--trusted-proxy` when the relay runs behind a proxy.**
- **With it**, for a request from a trusted proxy, the client is the rightmost `X-Forwarded-For` entry that isn't itself a trusted proxy. The relay reads all header instances right to left. If every entry is trusted, the leftmost one is the client. IPv4-mapped IPv6 addresses become IPv4.
- **A missing header gets `400 "Invalid X-Forwarded-For header"`, and so does an entry that isn't a plain IP (`ip:port` included) and comes before the client in the right-to-left scan.** The relay logs it as `Rejected request from trusted proxy`. It never parses entries left of the client, and never falls back to the proxy's address.
- **Trust only your proxies' own addresses** ([DEPLOY.md](https://github.com/pubky/http-relay/blob/a7be0f4/DEPLOY.md#L224-L234)). Never trust a network that clients connect from, or those clients can claim any address. Trusting `127.0.0.1` trusts every process on the host.

## Run in Docker

No image is published. Build one from the repo's [`Dockerfile`](https://github.com/pubky/http-relay/blob/a7be0f4/Dockerfile): `rust:1.89-alpine` builder, `cargo build --release --all-features`, `scratch` runtime, `ENTRYPOINT ["/http-relay"]`, `EXPOSE 8080`. 0.7.0's Dockerfile didn't build. The 0.8 one does. Arguments after the image name become relay flags.

```bash
docker build -t http-relay .
docker run --stop-signal SIGINT -p 127.0.0.1:8080:8080 \
  http-relay --bind 0.0.0.0 --trusted-proxy 172.17.0.1
```

<sub>Written for this file from the [DEPLOY.md container guidance](https://github.com/pubky/http-relay/blob/a7be0f4/DEPLOY.md#L197-L203). Executed locally on Docker Desktop (macOS) with the image built from the v0.8.1 Dockerfile (a7be0f4). The port was published on 127.0.0.1 only, and host connections arrived from 172.17.0.1. A request without `X-Forwarded-For` got `400` and one with it got `200`. `docker stop` ended the container at once with exit code 0. Inside the container the default bind `127.0.0.1` can't be reached from outside, hence `--bind 0.0.0.0`. **Publish the port on loopback only.** `172.17.0.1` is the usual default bridge gateway: the address a host Nginx connects from. Confirm yours with `docker network inspect bridge`, and trust that address instead of `127.0.0.1`.</sub>

> **On rootless Docker and Docker Desktop**, connections to a port published on all interfaces can arrive from the bridge gateway. Outside clients would then count as a trusted proxy and could claim any address. Keep `-p 127.0.0.1:…`.

For a full local stack (relay on **15412**), see [`local-stack.md`](./local-stack.md).

## Embed as a Rust library

```rust
use http_relay::HttpRelayBuilder;

#[tokio::main]
async fn main() -> anyhow::Result<()> {
    let relay = HttpRelayBuilder::default()
        .http_port(8080)
        .run()
        .await?;

    println!("Running at {}", relay.local_url());

    tokio::signal::ctrl_c().await?;
    relay.shutdown().await
}
```

<sub>Adapted from the [README](https://github.com/pubky/http-relay/blob/a7be0f4/README.md#L91-L108). Needs `tokio` (feature `full`) and `anyhow`. Changes from the README: port 8080 instead of 15412 (which clashes with the testnet), and `local_url()` instead of `local_link_url()`, which is documented as deprecated (doc comment only, no `#[deprecated]` attribute) and needs `link-compat`. Passes `cargo clippy -D warnings` with and without default features, and executed against 0.8.1. Full API on [docs.rs](https://docs.rs/http-relay).</sub>

- **The library's default port is `0` (random), not 8080.** Set `.http_port(..)`, or read `relay.http_address()` / `relay.local_url()` after `run()`.
- Each CLI flag has a builder setter with the same default ([docs.rs](https://docs.rs/http-relay/latest/http_relay/struct.HttpRelayBuilder.html)). `persist_db` exists only with the `persist` feature. `trusted_proxies` takes `impl IntoIterator<Item = ipnet::IpNet>`.
- **`http-relay` doesn't re-export `ipnet`.** To call `trusted_proxies`, add `ipnet = "2"` to your own `Cargo.toml` so you can build `IpNet` values.
- **A per-client limit of `0` fails at `run()`** with "max_… must be at least 1".
- **`persist_db` without the `persist` feature is a compile error** (0.7 silently ignored it).
- **Dropping `HttpRelay` stops the server immediately**, with no grace period. Keep the value alive and call `shutdown().await` to get the 1-second grace period.

Cargo features ([`Cargo.toml`](https://github.com/pubky/http-relay/blob/a7be0f4/Cargo.toml#L32-L52)). The default is `["cli", "persist", "link-compat"]`.

| Feature | Provides |
| :-- | :-- |
| `persist` | SQLite storage (bundled rusqlite) and `--persist-db`. Without it, entries live in an in-memory `HashMap`. |
| `link-compat` | The deprecated `/link/{id}` routes and `local_link_url()`. |
| `cli` | The `http-relay` binary (clap, tracing-subscriber). |
| `server` | **No effect in 0.8.** The server is always built. The feature exists only so that dependents that enable it still build. |

To embed, use `default-features = false`. Add `"persist"` for on-disk storage, and `"link-compat"` only if you need `/link`. `pubky-testnet` uses `["server", "link-compat"]` (in-memory) ([`Cargo.toml`](https://github.com/pubky/pubky-homeserver/blob/ebc4e28/pubky-testnet/Cargo.toml#L19-L20)). `pubky-sdk` uses the same features, but only as a dev-dependency for its tests ([`Cargo.toml`](https://github.com/pubky/pubky-homeserver/blob/ebc4e28/pubky-sdk/Cargo.toml#L76)). For testnet usage, see [`testing-and-testnet.md`](../../pubky/references/testing-and-testnet.md).

## Inbox API

Routes: `GET|POST|DELETE /inbox/{id}`, `GET /inbox/{id}/ack`, `GET /inbox/{id}/await`. Each ID holds **one message**, and a new `POST` overwrites it. Use `/inbox` for all new work. Spec: [`openapi.yaml`](https://github.com/pubky/http-relay/blob/a7be0f4/openapi.yaml).

```bash
curl -X POST http://localhost:8080/inbox/my-channel \
  -H "Content-Type: application/json" \
  -d '{"hello": "world"}'

curl http://localhost:8080/inbox/my-channel

curl -X DELETE http://localhost:8080/inbox/my-channel

curl http://localhost:8080/inbox/my-channel/ack

curl http://localhost:8080/inbox/my-channel/await
```

<sub>Source: [README](https://github.com/pubky/http-relay/blob/a7be0f4/README.md#L140-L218), verbatim. Executed locally, in order, against a 0.8.1 relay with default flags. Results: `200`; `200` with the JSON body and `application/json`; `200`; `200 true`; `200` at once (already ACKed). In real use, generate a random ID, never `my-channel` (see [Security](#security-inbox-ids-are-bearer-secrets)).</sub>

Status codes in 0.8, from the [handlers](https://github.com/pubky/http-relay/blob/a7be0f4/src/endpoint.rs#L160-L199). Error bodies are short `text/plain`. † marks codes the README omits.

| Request | Result |
| :-- | :-- |
| `POST /inbox/{id}` | `200` stored · `413`† body too large · `429` client's unACKed limit (`Retry-After`) · `503` "Server at capacity" |
| `GET /inbox/{id}` | `200` with the original `Content-Type` · `408` "Request timed out" · `429` client's waiting limit (only when the `GET` has to wait: nothing stored, or already ACKed; `Retry-After: 1`) · `503` "Too many concurrent requests" |
| `DELETE /inbox/{id}` (ACK) | `200` · `404` "Not found" (never posted, or expired) |
| `GET /inbox/{id}/ack` | `200` with body `true` or `false` · `404` if never posted, expired, or the ACKed entry was deleted to make room |
| `GET /inbox/{id}/await` | `200` (at once if already ACKed) · `404` if there's no entry, or it expired or was replaced while waiting · `408` · `429` · `503` |
| any route | `400` "ID too long" (over 256 bytes) · `500` "Storage error" · `400` "Invalid X-Forwarded-For header" (only with `--trusted-proxy`) |

Behind the [Nginx example](#nginx-example), Nginx's `limit_req` can also return `429` on any route.

**In 0.8 an expired entry doesn't return `404 "Entry expired"`.** The relay never returns an expired entry, so a `GET` on one waits and ends in `408`. 0.7, which the released Pubky testnet runs, still returns `404 Entry expired`.

Relayed messages carry `Content-Security-Policy: sandbox` and `X-Content-Type-Options: nosniff`, so a `text/html` message can't run scripts on the relay origin. This doesn't affect `fetch()` or non-browser clients. If the stored `Content-Type` isn't a valid header value, the relay drops it.

## Delivery semantics

- **At-least-once.** `GET` does **not** ACK, so a consumer can `GET` repeatedly until it `DELETE`s. The producer learns of delivery **only** through the ACK: `/await` blocks until the ACK arrives, `/ack` doesn't block.
- **A `POST` replaces the message, resets the ACK flag and the TTL, and makes the poster the entry's owner.** It delivers to pending `GET` waiters. Pending `/await` waiters of the replaced message get `404`. **If you rely on `/await`, don't reuse an ID for a second message.**
- **An ACK clears the body but keeps the row**: `message_body` is nulled and `acked` set. The row stays until the TTL ends or it's deleted to make room. After the ACK, `GET` long-polls until `408`. There's no redelivery, except after a power loss with `--persist-db` (see [Persistence](#persistence)).
- The TTL is counted from the `POST`. A cleanup task runs every 15s.
- A rejected or failed `POST` changes nothing.

**Client loops.** The README's [producer and consumer JS loops](https://github.com/pubky/http-relay/blob/a7be0f4/README.md#L287-L388) retry every non-200 response forever: each `throw` is caught by its own `try`/`catch`, which sleeps 1s and tries again. On `429` they retry every second and ignore `Retry-After`, which can be as long as the TTL (300s). The consumer also ignores the `DELETE` status. If you adapt them:

- Retry on network errors and on `408`.
- On `429`, wait as long as `Retry-After` says. If the header is missing (a proxy's rate limit, see [Nginx example](#nginx-example)), back off. On `503`, back off.
- Treat `400`, `404` and `413` as final: don't retry.
- Check that `DELETE` returned `200`.

## Security: inbox IDs are bearer secrets

> **Every relay integration depends on this rule.** Upstream: "Anyone who knows an ID can read/write/ACK that inbox." The relay has no authentication and no request-rate limits ([`server.rs`](https://github.com/pubky/http-relay/blob/a7be0f4/src/server.rs#L3-L10)).
>
> - **Generate IDs from a CSPRNG with at least 128 bits of entropy** ([module docs](https://github.com/pubky/http-relay/blob/a7be0f4/src/inbox.rs#L3-L12): IDs **must** be random). Anyone who can predict an ID can intercept the message or forge an ACK. Encode as base64url without padding, or as hex. **Don't use standard base64:** its `/` splits the path and hits the wrong route. (Inferred: axum matches `{id}` as one path segment. Upstream doesn't say this, and even lists base64 keys as typical IDs.)
> - **The relay doesn't encrypt.** A body stays in plaintext until it's ACKed or expires. With `--persist-db`, deleted bodies can stay on disk after that (see [Persistence](#persistence)). Encrypt at the application layer. The Pubky SDK encrypts auth payloads: see [`auth.md#relays`](../../pubky/references/auth.md#relays).
> - **Serve the relay only over TLS.** Every path contains the ID.
> - **IDs and client IPs reach logs.** The debug-level request span logs `method`, `uri` (which contains the ID) and `client_ip`. In production, log at `-v` or lower, leave `RUST_LOG` unset, and turn off path logging in the proxy.
> - `/link/{id}` and `/inbox/{id}` share one ID namespace. The same rules apply to both.

## Limits

From [DEPLOY.md](https://github.com/pubky/http-relay/blob/a7be0f4/DEPLOY.md#L73-L123), [`storage/mod.rs`](https://github.com/pubky/http-relay/blob/a7be0f4/src/storage/mod.rs#L1-L22) and [`wait_permits.rs`](https://github.com/pubky/http-relay/blob/a7be0f4/src/wait_permits.rs#L1-L12). The released Pubky testnet (relay 0.7) has none of the per-client limits.

- **A client is one IPv4 address or one IPv6 /56.** Behind a proxy, the relay can only tell clients apart with [`--trusted-proxy`](#client-ips---trusted-proxy).
- **`--max-entries-per-client` (100)** counts a client's unACKed stored messages. A `POST` beyond it gets `429 "Too many unacknowledged messages from this client"`. `Retry-After` is the number of seconds until that client's first message expires, rounded up and at least 1. A client can always replace one of its own unACKed messages.
- **`--max-waiting-per-client` (100)** counts open waiting requests: inbox `GET`, `/await`, and both `/link` methods. A request beyond it gets `429 "Too many waiting requests from this client"` with `Retry-After: 1`. A `GET` for a message that's already stored doesn't wait, so it doesn't count. The two limits are counted separately.
- **A waiting request counts until it ends** with a response, a timeout or a disconnect. If a client's network drops without closing the connection, its waiting request counts until the relay notices, at the latest when the request times out.
- **The store is full at `--max-entries` (10000).** A `POST` to a **new** ID first deletes expired entries, then the oldest ACKed entries. **UnACKed entries are never deleted.** If that frees no room, the `POST` gets `503 "Server at capacity"` and nothing changes. A `POST` to an existing ID needs no room.
- **`--max-entries` also caps the IDs that have waiting requests.** A long-poll or `/link` request for a new ID beyond the cap gets `503 "Too many concurrent requests"`. Since 0.8.1, only open waits hold a slot. When a wait ends, its ID's slot is free for the next request, unless another request is still waiting on that ID.
- **0.8.0 bug, fixed in 0.8.1:** an ended wait kept its ID slot until the relay next pruned its map of waiters. One client could open and drop long-polls for new IDs until every other client's request for a new ID got `503`. Since 0.8.1 a client can't wait on more IDs than it has waiting requests, so `--max-waiting-per-client` limits both. **Upgrade from 0.8.0.**
- **Each ID allows at most 10 waiters of each kind.** Message waiters and ACK waiters are counted separately. Disconnected waiters are pruned before counting.
- **Sizing:** when the relay returns `429`, raise the limit that the response body names. A server that long-polls many IDs from one address may need a higher `--max-waiting-per-client`. A per-client limit at or above `--max-entries` protects nothing, because one client can then fill the store or take every waiting-ID slot.
- **Known gaps:** clients with many addresses can still fill the store together. With the defaults, 100 IPv4 addresses or IPv6 /56 networks are enough. One IPv6 /48 holds 256 /56s, enough on its own to fill the store or take every waiting-ID slot. The relay limits neither request rate nor connections, so set both at the proxy, sized as in the [Nginx example](#nginx-example).

## Persistence

- With the `persist` feature (on by default in the binary), storage is SQLite. `--persist-db <PATH>` opens a file in WAL mode, which also creates `<PATH>-wal` and `<PATH>-shm`. Without the flag the database lives in memory and is lost on restart. Pending waiters are always in memory only, so clients must reconnect after a restart.
- **In 0.8.1, `--persist-db` survives restarts and process crashes, but a power loss or OS crash can lose the latest writes** ([`sqlite.rs`](https://github.com/pubky/http-relay/blob/a7be0f4/src/storage/sqlite.rs#L21-L36)). File databases use `PRAGMA synchronous=NORMAL`: SQLite syncs to disk at WAL checkpoints (by default when `-wal` grows past 1,000 pages), not on every commit. The database stays consistent, but the last commits can be lost, and each affected ID goes back to its earlier state:
  - a lost message for a new ID looks like an expired one;
  - a lost replacement brings back the message it replaced;
  - a lost ACK makes the message readable again until it expires.

  Upstream accepts this because messages live only for minutes. 0.8.0 used SQLite's default `FULL`, which synced on every commit. All requests share one database lock, so one slow sync stalled every client. In-memory storage never syncs, so this doesn't apply to it.
- **`secure_delete` is on, as a best effort.** Freed bodies are overwritten with zeros, but older page versions stay in `-wal` until they're overwritten, and filesystem blocks, SSD wear leveling and backups can keep copies. Restrict permissions on `<PATH>*`, use an encrypted volume, and rely on app-layer encryption ([`sqlite.rs`](https://github.com/pubky/http-relay/blob/a7be0f4/src/storage/sqlite.rs#L1-L96)).
- The page cache can grow to 64 MB (`cache_size=-65536`). It fills only as needed.
- **Upgrading a pre-0.8 database** adds an `owner` column that holds a keyed hash of the client's network, so no IPs are written to disk. The key is random and kept only in memory. After a restart, messages from before the restart count against no client's limit until they expire. 0.7.0 can still open the file, so you can roll back ([CHANGELOG](https://github.com/pubky/http-relay/blob/a7be0f4/CHANGELOG.md#L74-L78)).

## CORS

- **CORS is off by default** (since 0.7.0). A browser or WASM client that calls the relay directly needs `--cors-allow-all`, or CORS headers set at the reverse proxy.
- **`--cors-allow-all` doesn't send `Access-Control-Allow-Origin: *`**, even though the help text and README say so. It uses tower-http's [`CorsLayer::very_permissive()`](https://docs.rs/tower-http/0.6.8/tower_http/cors/struct.CorsLayer.html#method.very_permissive) ([`server.rs`](https://github.com/pubky/http-relay/blob/a7be0f4/src/server.rs#L295-L299)), which **echoes back the request's `Origin`** and **allows credentials**. **Don't host the relay on an origin or parent domain whose cookies carry credentials.**

## Legacy `/link` (deprecated)

The `link-compat` feature (on by default) serves `GET|POST /link/{id}`. `POST` blocks until a consumer `GET`s. `--link-timeout` (600s, also the message TTL) bounds both sides. Responses carry an RFC 9745 `Deprecation: @1772668800` header. Both methods count toward `--max-waiting-per-client`, and `POST` also counts toward `--max-entries-per-client`. **Don't use `/link` for new integrations:** it has no ACK, and its 10-minute polls need a proxy read timeout over 10 minutes. It shares the ID namespace with `/inbox`.

## How Pubky uses it

- The SDK exports `DEFAULT_HTTP_RELAY_INBOX` (`https://httprelay.pubky.app/inbox`). The older `DEFAULT_HTTP_RELAY` (`/link`) is `#[deprecated]` ([inbox](https://github.com/pubky/pubky-homeserver/blob/ebc4e28/pubky-sdk/src/actors/auth/relay/http_relay_inbox_channel.rs#L13), [link](https://github.com/pubky/pubky-homeserver/blob/ebc4e28/pubky-sdk/src/actors/auth/relay/http_relay_link_channel.rs#L16-L18)). **To use a self-hosted relay, pass its `/inbox/` base URL as the auth flow's `relay` option.** Code: [`auth.md#relays`](../../pubky/references/auth.md#relays).
- The static testnet relay binds `0.0.0.0:15412` with `.cors_allow_all(true)` ([source](https://github.com/pubky/pubky-homeserver/blob/ebc4e28/pubky-testnet/src/static_testnet.rs#L329-L339)). It runs relay 0.7 in the released `pubky-testnet` 0.18.0, and 0.8.1 when built from `main` (see [Version and upstream](#version-and-upstream)).
- **pubky-docker:** `docker-compose.yml` defaults `PUBKY_RUNTIME_DEFAULT_HTTP_RELAY` to `http://localhost:15412/inbox/` ([L167](https://github.com/pubky/pubky-docker/blob/7af018f/docker-compose.yml#L167)). `.env-sample` still sets `…/link/` ([L27](https://github.com/pubky/pubky-docker/blob/7af018f/.env-sample#L27)), and so does its commented staging line ([L36](https://github.com/pubky/pubky-docker/blob/7af018f/.env-sample#L36)). **Copying `.env-sample` selects the deprecated link channel. Change it to `/inbox/`.**
- **Production checklist:**
  - Run 0.8.1 or newer, not 0.8.0.
  - Run behind a proxy that parses HTTP, with TLS, slow-client timeouts, connection and request-rate limits, and a read timeout over 25s.
  - Bind to `127.0.0.1` or a private network, and set `--trusted-proxy` to the proxy's address only.
  - Stop the relay with SIGINT.
  - Log at `-v` or lower, and keep paths out of proxy logs.
  - If browser apps call the relay, set CORS with the flag or at the proxy.
  - Use `--persist-db` only if messages must survive a restart. Protect the file, and don't count on it to keep the last writes through a power loss.
