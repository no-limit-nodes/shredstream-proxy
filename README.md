<h1 align="center">NoLimitNodes ShredStream Proxy: Drop-in Replacement for Jito's jito-shredstream-proxy</h1>

<p align="center">
  <b>Same binary, same CLI, same wire protocol as Jito's ShredStream proxy, pointed at the NoLimitNodes Jito Shreds gateway.</b><br>
  <sub>A minimal Rust fork of <a href="https://github.com/jito-labs/shredstream-proxy">jito-labs/shredstream-proxy</a>, maintained by <a href="https://nolimitnodes.com">NoLimitNodes</a>. Receives Solana shreds and forwards them to your validator, RPC node or bot, with an optional gRPC entry service.</sub>
</p>

<p align="center">
  <a href="./LICENSE"><img alt="Apache-2.0 License" src="https://img.shields.io/badge/license-Apache--2.0-lightgrey?style=flat-square"></a>
  <a href="./rust-toolchain.toml"><img alt="Rust 1.84" src="https://img.shields.io/badge/rust-1.84-orange?style=flat-square"></a>
  <a href="https://github.com/no-limit-nodes/shredstream-proxy/releases"><img alt="v0.3.0" src="https://img.shields.io/badge/version-0.3.0-blue?style=flat-square"></a>
  <a href="https://github.com/jito-labs/shredstream-proxy"><img alt="Fork of jito-labs/shredstream-proxy" src="https://img.shields.io/badge/fork%20of-jito--labs%2Fshredstream--proxy-informational?style=flat-square"></a>
  <a href="https://nolimitnodes.com"><img alt="Powered by NoLimitNodes" src="https://img.shields.io/badge/powered%20by-NoLimitNodes-FBDE00?style=flat-square&labelColor=000000"></a>
  <a href="#how-it-works"><img alt="UDP and gRPC" src="https://img.shields.io/badge/transport-UDP%20%2B%20gRPC-brightgreen?style=flat-square"></a>
  <a href="https://solana.com"><img alt="Solana Mainnet" src="https://img.shields.io/badge/solana-mainnet-9945FF?style=flat-square"></a>
</p>

<p align="center">
  <a href="#quickstart-run-the-prebuilt-binary">Quickstart</a> ·
  <a href="#migrating-from-jito">Migrating</a> ·
  <a href="#running">Running</a> ·
  <a href="#cli-reference">CLI reference</a> ·
  <a href="#grpc-entry-service-and-deshred-example">gRPC entries</a> ·
  <a href="#differences-from-upstream">Differences</a> ·
  <a href="#faq">FAQ</a>
</p>

---

## What this is

The NoLimitNodes ShredStream proxy is a drop-in replacement for **Jito's ShredStream proxy** (`jito-shredstream-proxy`), which shut down on September 5, 2026. It is a minimal fork of the upstream `jito-labs/shredstream-proxy` client: same binary, same CLI, same wire protocol, pointed at the NoLimitNodes Jito Shreds gateway instead of Jito's block engine.

ShredStream gives you the lowest-latency path to shreds from Solana leaders and forwards them to your local consumers (for example a validator or your own service). If you want ready-made install, systemd and Docker files around this binary, use [jito-shredstream-proxy-setup](https://github.com/no-limit-nodes/jito-shredstream-proxy-setup). If you want to drop the proxy and receive shreds pushed straight to your server, see [jito-shredstream-alternative](https://github.com/no-limit-nodes/jito-shredstream-alternative).

**If you've been looking for any of these, you're in the right place:**

- A **jito-shredstream-proxy fork** that still runs after Jito's shutdown
- A **Jito ShredStream proxy replacement** with no code changes
- A **prebuilt jito-shredstream-proxy binary** for generic x86-64 (no AVX2 needed)
- A **jito-shredstream-proxy Docker image** you can build from source
- The **jito-shredstream-proxy CLI flags** and their environment variables
- A **ShredStream gRPC entries** service (`SubscribeEntries`) and a Rust deshred example
- A **jito-shredstream-proxy that builds with plain cargo build** (vendored protos)
- **Alpenglow and transaction v1 deshred support** for shredstream consumers

## Who this is for

- **Validator operators** forwarding shreds to their TVU port
- **Trading bot and MEV teams** whose consumers read shreds from the proxy over UDP or entries over gRPC
- **RPC and indexer operators** who need the earliest view of each slot
- **Rust developers** who want to audit or build the proxy themselves

## Quickstart: run the prebuilt binary

Before you start, create a NoLimitNodes account at **[app.nolimitnodes.com/register](https://app.nolimitnodes.com/register)**, buy [Jito Shreds](https://nolimitnodes.com/products/jito-shreds) in the dashboard, and add your keypair's public key there.

Each [release](https://github.com/no-limit-nodes/shredstream-proxy/releases) has a Linux x86-64 binary built for generic x86-64 CPUs (no AVX2 needed) and glibc 2.31 or newer (Ubuntu 20.04+, Debian 11+), with its SHA-256 checksum.

```bash
curl -LO https://github.com/no-limit-nodes/shredstream-proxy/releases/latest/download/jito-shredstream-proxy-x86_64-unknown-linux-gnu
curl -LO https://github.com/no-limit-nodes/shredstream-proxy/releases/latest/download/jito-shredstream-proxy-x86_64-unknown-linux-gnu.sha256
sha256sum -c jito-shredstream-proxy-x86_64-unknown-linux-gnu.sha256
chmod +x jito-shredstream-proxy-x86_64-unknown-linux-gnu
RUST_LOG=info ./jito-shredstream-proxy-x86_64-unknown-linux-gnu shredstream \
  --block-engine-url https://fra.jito.nolimitnodes.com \
  --auth-keypair shredstream-keypair.json \
  --desired-regions frankfurt \
  --dest-ip-ports 127.0.0.1:8001
```

On start, the `shredstream` subcommand prints a notice to stderr that this is the NoLimitNodes ShredStream proxy and that `--block-engine-url` should point at `https://fra.jito.nolimitnodes.com`.

## Migrating from Jito

No code changes are needed. Point `--block-engine-url` (and `--auth-url` if you use a separate one) at `https://fra.jito.nolimitnodes.com`, keep your existing auth keypair, and register that keypair's public key in the NoLimitNodes dashboard so it is whitelisted. Everything else (`--dest-ip-ports`, `--src-bind-port`, and so on) works exactly as before.

The gateway serves **Frankfurt only**. `--desired-regions` is accepted for CLI compatibility but is not used for routing. The CLI still requires at least one value, so pass `--desired-regions frankfurt` (or set `DESIRED_REGIONS`).

## Setup

1. **Auth keypair**: use your existing Solana keypair, or create one with `solana-keygen new --outfile shredstream-keypair.json`. It is only used to log in to the gateway and does not need to hold funds.
2. **Whitelist the public key**: buy Jito Shreds in the NoLimitNodes dashboard ([nolimitnodes.com](https://nolimitnodes.com)) and add the keypair's public key there.
3. **Open your firewall**: allow incoming UDP on your `--src-bind-port` (default 20000) from the source IP shown in the dashboard.
4. **Point at the gateway**: `https://fra.jito.nolimitnodes.com` (Frankfurt).

## Access

Jito Shreds is **$100/month**, with a **2-hour trial** per account. Manage the subscription and the whitelisted public key in the NoLimitNodes dashboard. See [Jito shreds pricing](https://nolimitnodes.com/blog/jito-shreds-pricing) and the [pricing page](https://nolimitnodes.com/pricing) for current terms.

## Running

### Prebuilt binary

See the [quickstart](#quickstart-run-the-prebuilt-binary). Releases are built by `.github/workflows/release.yml` on Ubuntu 22.04 against the Debian 11 package archive, with `RUSTFLAGS=-C target-cpu=x86-64` and `RUST_REED_SOLOMON_ERASURE_ARCH=x86-64`, and the workflow checks that the shred recovery code contains no AVX2 instructions.

### With Cargo

The toolchain is pinned to Rust 1.84 in `rust-toolchain.toml`. The Dockerfile installs these build packages on Debian, which is a good list for a native build too: `libssl-dev protobuf-compiler pkg-config libudev-dev zlib1g-dev llvm clang cmake make libprotobuf-dev g++`.

```bash
RUST_LOG=info cargo run --release --bin jito-shredstream-proxy -- shredstream \
  --block-engine-url https://fra.jito.nolimitnodes.com \
  --auth-keypair shredstream-keypair.json \
  --desired-regions frankfurt \
  --dest-ip-ports 127.0.0.1:8001,10.0.0.1:8001
```

- `--block-engine-url`: `https://fra.jito.nolimitnodes.com`.
- `--auth-keypair`: path to your whitelisted auth keypair file.
- `--desired-regions`: required by the CLI, not used for routing. Use `frankfurt`.
- `--dest-ip-ports`: comma-separated `IP:PORT` destinations that receive the shreds (for example your validator's TVU port, found with `scripts/get_tvu_port.sh`).

Run `cargo run --release --bin jito-shredstream-proxy -- shredstream --help` for every flag (multicast, dynamic endpoint discovery, gRPC entry service and more). They are also listed in the [CLI reference](#cli-reference).

### With Docker

```bash
docker build -t nln-shredstream-proxy .
docker run -d --network host \
  -e RUST_LOG=info \
  -v $(pwd)/shredstream-keypair.json:/app/shredstream-keypair.json \
  nln-shredstream-proxy \
  shredstream \
  --block-engine-url https://fra.jito.nolimitnodes.com \
  --auth-keypair /app/shredstream-keypair.json \
  --desired-regions frankfurt \
  --dest-ip-ports 127.0.0.1:8001
```

The Dockerfile is a multi-stage `linux/amd64` build: it compiles with `rust:1.84-slim-bullseye`, then copies the binary into `debian:bullseye-slim` (which keeps `iproute2` for multicast route parsing) with `ENTRYPOINT ["/app/jito-shredstream-proxy"]`. It uses `RUN --mount=type=cache`, so build with BuildKit enabled. `.dockerignore` excludes `*.json`, so a keypair in the repo folder never enters the build context. Mount it at run time as shown.

## CLI reference

The binary has two subcommands:

- `shredstream`: requests shreds from the block engine and sends them to all destinations.
- `forward-only`: does not request shreds. It sends anything received on `--src-bind-addr`:`--src-bind-port` to all destinations, and takes only the common flags below.

Every flag can also be set as an environment variable (upper case, underscores).

### `shredstream` flags

| Flag | Environment variable | Default | Meaning |
|---|---|---|---|
| `--block-engine-url` | `BLOCK_ENGINE_URL` | required | Block engine address. Use `https://fra.jito.nolimitnodes.com` |
| `--auth-url` | `AUTH_URL` | none | Manual override for the auth service address |
| `--auth-keypair` | `AUTH_KEYPAIR` | required | Path to the keypair file used to authenticate |
| `--desired-regions` | `DESIRED_REGIONS` | required | Comma-separated regions to receive heartbeats from. Not used for routing by the NoLimitNodes gateway |

### Common flags (both subcommands)

| Flag | Environment variable | Default | Meaning |
|---|---|---|---|
| `--src-bind-addr` | `SRC_BIND_ADDR` | `0.0.0.0` | Address where the proxy listens |
| `--src-bind-port` | `SRC_BIND_PORT` | `20000` | UDP port where the proxy listens. `0` picks a random ephemeral port |
| `--multicast-bind-ip` | `MULTICAST_BIND_IP` | none | Multicast IP to listen on. If unset, parsed from `ip --json route show dev <device>` |
| `--multicast-device` | `MULTICAST_DEVICE` | `doublezero1` | Network device for multicast route discovery and interface selection |
| `--multicast-subscribe-port` | `MULTICAST_SUBSCRIBE_PORT` | `20001` | Port to receive multicast shreds |
| `--dest-ip-ports` | `DEST_IP_PORTS` | none | Comma-separated `IP:Port` (or `hostname:port`) destinations, for example `127.0.0.1:8001,10.0.0.1:8001` |
| `--endpoint-discovery-url` | `ENDPOINT_DISCOVERY_URL` | none | HTTP JSON endpoint that returns more destination IPs, set-unioned with `--dest-ip-ports` |
| `--discovered-endpoints-port` | `DISCOVERED_ENDPOINTS_PORT` | none | Port to send shreds to for discovered hosts |
| `--metrics-report-interval-ms` | `METRICS_REPORT_INTERVAL_MS` | `15000` | Interval between stats logs |
| `--debug-trace-shred` | `DEBUG_TRACE_SHRED` | `false` | Log trace shreds |
| `--grpc-service-port` | `GRPC_SERVICE_PORT` | none | gRPC port for serving decoded shreds as Solana entries |
| `--public-ip` | `PUBLIC_IP` | from `ifconfig.me` | Public IP address to use |
| `--num-threads` | `NUM_THREADS` | up to 4 | Number of threads |

Argument rules enforced at startup:

- You must provide `--dest-ip-ports` or `--endpoint-discovery-url`, or the proxy exits with `No destinations found`.
- `--endpoint-discovery-url` and `--discovered-endpoints-port` must be set together.

## gRPC entry service and deshred example

With `--grpc-service-port`, the proxy serves the `ShredstreamProxy` service from [`jito_protos/protos/shredstream.proto`](jito_protos/protos/shredstream.proto) on `0.0.0.0:<port>`. Its `SubscribeEntries` RPC streams entries per slot as bincode-encoded bytes.

The [`examples/deshred.rs`](examples/deshred.rs) client connects to `http://127.0.0.1:9999`, deserializes each message into `Vec<solana_entry::entry::Entry>`, and prints the slot, entry count and transaction count:

```bash
# proxy running with --grpc-service-port 9999
cargo run --example deshred
```

This fork works with Alpenglow blocks, and entry batches with transaction v1 are delivered to gRPC subscribers. Decode them with a v1-aware Solana SDK. For background on turning shreds into transactions, read [how to decode Jito shreds](https://nolimitnodes.com/blog/decode-jito-shreds).

## Helper scripts

- [`scripts/get_tvu_port.sh`](scripts/get_tvu_port.sh) prints your validator's TVU (shred listen) port. With the `solana` CLI and a ledger at `LEDGER_DIR` (default `/solana/ledger`) it uses `agave-validator` (CLI 2.x) or `solana-validator` (CLI 1.x) `contact-info`. Otherwise it queries the RPC at `HOST` (default `http://localhost:8899`) with `curl` and `jq`, which assumes the default port allocation order and is not guaranteed to be accurate.
- [`scripts/create_test_listeners.sh`](scripts/create_test_listeners.sh) starts `busybox nc` UDP listeners on ports 9900, 9901 and 9902 for local testing. Rerun it every time the proxy is killed.
- `b` and `p` are the upstream Docker helper scripts. They build an image tagged `$ORG/jito-shredstream-proxy` and either run (`b`, `ORG` defaults to `local`) or push (`p`, requires `ORG` to be set) it.

## UDP receive buffer

The proxy requests a 128 MiB `SO_RCVBUF` on every listener socket. That request is capped by `net.core.rmem_max`. On Linux, if the kernel clamps it, the proxy tries `SO_RCVBUFFORCE`, which needs root or `CAP_NET_ADMIN`. If the achieved buffer is below 8 MiB, it logs a warning with the `sysctl` command to fix it. Otherwise it logs the size it got. The [jito-shredstream-alternative](https://github.com/no-limit-nodes/jito-shredstream-alternative/blob/main/tuning/99-shreds.conf) repo ships a `sysctl` file that sets `rmem_max` and `rmem_default` to 128 MiB.

## Use cases

- **Validators**: forward shreds to the TVU port for an earlier view of each block
- **Trading bots**: read raw shreds on a local UDP port, or decoded entries over gRPC
- **Fan-out**: send one shred stream to several local or remote consumers with `--dest-ip-ports` or endpoint discovery
- **Relaying**: use `forward-only` to rebroadcast anything that arrives on a UDP port, without contacting a block engine
- **Multicast**: receive shreds on a multicast group via `--multicast-device`

## How it works

1. The `shredstream` subcommand authenticates to the block engine with your keypair (via `--auth-url` if set).
2. It sends heartbeats with its public IP (from `--public-ip` or `ifconfig.me`), its `--src-bind-port` and your `--desired-regions`. The interval starts at 1 second and then follows the server's TTL.
3. Shreds arrive over UDP on `--src-bind-port`. The proxy deduplicates them and forwards each one to every destination.
4. With `--grpc-service-port`, it also reassembles shreds into entries and streams them over gRPC.

## Differences from upstream

Maintained by NoLimitNodes as a faithful drop-in for the upstream Jito ShredStream proxy client. Per [`NOTICE`](NOTICE), the changes from the upstream version are:

- removal of the end-of-life kill switch
- vendored protos (so a plain `cargo build` works)
- a larger default UDP receive buffer
- Alpenglow / transaction v1 deshred support
- documentation, startup message and release workflows

The original Jito deshredder in `proxy/src/deshred.rs` is kept for its tests. The forwarder uses `proxy/src/shreds.rs`.

## Repo layout

```text
shredstream-proxy/
├── .github/
│   ├── actions/setup-rust/action.yaml
│   ├── release-notes.md
│   └── workflows/                 # build.yml, release.yml, test.yml
├── bins/                          # serialized shred fixtures for tests
├── examples/
│   ├── Cargo.toml
│   ├── README.md
│   └── deshred.rs                 # gRPC SubscribeEntries client
├── jito_protos/
│   ├── build.rs                   # compiles auth, shared and shredstream protos
│   ├── protos/                    # vendored .proto files
│   └── src/lib.rs
├── proxy/
│   ├── Cargo.toml
│   └── src/
│       ├── deshred.rs             # original Jito deshredder (tests only)
│       ├── forwarder.rs           # UDP receive, dedup, forward
│       ├── heartbeat.rs           # block engine heartbeats
│       ├── main.rs                # CLI and startup
│       ├── multicast_config.rs
│       ├── server.rs              # gRPC entry service
│       ├── shreds.rs              # deshredder used by the forwarder
│       └── token_authenticator.rs
├── scripts/
│   ├── create_test_listeners.sh
│   └── get_tvu_port.sh
├── b, p                           # upstream Docker build/run and build/push helpers
├── Cargo.toml, Cargo.lock
├── Dockerfile, .dockerignore
├── LICENSE, NOTICE
├── rust-toolchain.toml, rustfmt.toml
└── README.md
```

## FAQ

<details>
<summary><b>Is this a drop-in replacement for jito-shredstream-proxy?</b></summary>

Yes. It is a minimal fork of `jito-labs/shredstream-proxy` with the same binary name, CLI and wire protocol. Change `--block-engine-url` to `https://fra.jito.nolimitnodes.com`, keep your auth keypair, and register its public key in the NoLimitNodes dashboard. Your `--dest-ip-ports`, `--src-bind-port` and downstream consumers stay exactly as they were.
</details>

<details>
<summary><b>Why did the upstream Jito proxy stop working?</b></summary>

Jito's ShredStream shut down on September 5, 2026, and the upstream client included an end-of-life kill switch. This fork removes that kill switch and points at the NoLimitNodes Jito Shreds gateway instead. If your proxy stopped with an error, read [Jito shredstream proxy stopped working](https://nolimitnodes.com/blog/jito-shredstream-proxy-stopped-working) for the fix.
</details>

<details>
<summary><b>Do I need --desired-regions?</b></summary>

Yes, the CLI requires at least one value, either as `--desired-regions` or the `DESIRED_REGIONS` environment variable. The NoLimitNodes gateway serves Frankfurt only and does not use the value for routing, so pass `frankfurt`. The proxy still includes your regions in its heartbeats, which keeps the CLI compatible with existing Jito setups.
</details>

<details>
<summary><b>Does the prebuilt binary need AVX2?</b></summary>

No. Release binaries are built for generic x86-64 CPUs with `RUSTFLAGS=-C target-cpu=x86-64` and `RUST_REED_SOLOMON_ERASURE_ARCH=x86-64`, and the release workflow checks the shred recovery code for AVX2 instructions. The binary needs Linux on x86-64 with glibc 2.31 or newer, such as Ubuntu 20.04+ or Debian 11+.
</details>

<details>
<summary><b>How do I get decoded transactions instead of raw shreds?</b></summary>

Start the proxy with `--grpc-service-port 9999` and subscribe to `SubscribeEntries` on the `ShredstreamProxy` gRPC service. Each message carries a slot and bincode-encoded entries. `cargo run --example deshred` shows a working Rust client. Transaction v1 batches need a v1-aware Solana SDK to decode.
</details>

<details>
<summary><b>Why am I seeing a UDP receive buffer warning?</b></summary>

The proxy asks for a 128 MiB receive buffer, but the kernel caps it at `net.core.rmem_max`. Below 8 MiB, bursts of shreds get dropped, so the proxy logs a warning with the `sysctl` fix. Raise `rmem_max` and `rmem_default`, or run as root so it can use `SO_RCVBUFFORCE` on Linux.
</details>

<details>
<summary><b>How much does NoLimitNodes Jito Shreds cost?</b></summary>

Jito Shreds is $100/month, with a 2-hour trial per account. You manage the subscription and the whitelisted public key in the NoLimitNodes dashboard. The proxy code itself is free under the Apache License 2.0. Check [Jito shreds pricing](https://nolimitnodes.com/blog/jito-shreds-pricing) for current terms and how it compares with other options.
</details>

## Learn more on NoLimitNodes Academy

- [Ways to get real-time Solana data, compared](https://nolimitnodes.com/academy/ways-to-get-real-time-solana-data-compared): where shreds and gRPC entries sit next to other real-time feeds.
- [Solana slots, blocks and commitment explained](https://nolimitnodes.com/academy/solana-slots-blocks-commitment-explained): what the slot on each entry message means.
- [What is a Solana RPC node?](https://nolimitnodes.com/academy/what-is-a-solana-rpc-node): background for forwarding shreds to an RPC node or validator.
- [NoLimitNodes Academy](https://nolimitnodes.com/academy): all guides, workbooks and walkthroughs.

## Contributing

Issues and pull requests are welcome. CI runs `cargo test --all-features --locked` and `cargo clippy --all-features --all-targets --tests -- -D warnings`, plus a Docker build, so run those before you open a pull request. Changes should keep the CLI and wire protocol compatible with upstream.

## License

Based on [jito-labs/shredstream-proxy](https://github.com/jito-labs/shredstream-proxy) (Jito Labs). Licensed under the Apache License 2.0; see [`LICENSE`](LICENSE) and [`NOTICE`](NOTICE).

From [`NOTICE`](NOTICE):

> This product is a modified version of jito-labs/shredstream-proxy
> (https://github.com/jito-labs/shredstream-proxy), Copyright Jito Labs,
> licensed under the Apache License, Version 2.0 (see LICENSE).

Background on ShredStream: https://docs.jito.wtf/lowlatencytxnfeed/

## Related resources

**NoLimitNodes**

- [NoLimitNodes Jito Shreds](https://nolimitnodes.com/products/jito-shreds): the gateway this proxy points at
- [NoLimitNodes Shredstream](https://nolimitnodes.com/products/shredstream): push feed with no proxy to run
- [Shredstream docs](https://nolimitnodes.com/docs/api-reference/shredstream/overview), [Jito client](https://nolimitnodes.com/docs/api-reference/shredstream/jito-client), [raw data](https://nolimitnodes.com/docs/api-reference/shredstream/raw-data) and [troubleshooting](https://nolimitnodes.com/docs/api-reference/shredstream/troubleshooting)

**Blog**

- [Jito shredstream proxy setup](https://nolimitnodes.com/blog/jito-shredstream-proxy-setup)
- [Jito shredstream proxy stopped working](https://nolimitnodes.com/blog/jito-shredstream-proxy-stopped-working)
- [Jito ShredStream alternative](https://nolimitnodes.com/blog/jito-shredstream-alternative)
- [Solana Shredstream guide](https://nolimitnodes.com/blog/solana-shredstream-guide)
- [How to decode Jito shreds](https://nolimitnodes.com/blog/decode-jito-shreds)
- [Jito shreds pricing](https://nolimitnodes.com/blog/jito-shreds-pricing)

**Companion repos**

- [jito-shredstream-proxy-setup](https://github.com/no-limit-nodes/jito-shredstream-proxy-setup): install script, systemd unit, Docker command and health check for this binary
- [jito-shredstream-alternative](https://github.com/no-limit-nodes/jito-shredstream-alternative): migration checklist and tools to compare two shred feeds

**External**

- [jito-labs/shredstream-proxy](https://github.com/jito-labs/shredstream-proxy) (upstream)
- [Jito low-latency transaction feed docs](https://docs.jito.wtf/lowlatencytxnfeed/)
- [Apache License 2.0](https://www.apache.org/licenses/LICENSE-2.0)
- [gRPC](https://grpc.io)

## Related repositories

More open-source tools from NoLimitNodes:

- [jito-shredstream-proxy-setup](https://github.com/no-limit-nodes/jito-shredstream-proxy-setup): Install and run the Jito shredstream proxy on Linux
- [jito-shredstream-alternative](https://github.com/no-limit-nodes/jito-shredstream-alternative): Migration kit for moving Solana shred feeds to a new provider
- [Shred_Bench](https://github.com/no-limit-nodes/Shred_Bench): Compare raw Solana shred feeds on one host

See [all NoLimitNodes repositories](https://github.com/no-limit-nodes).

---

<p align="center">
  <b>Ready to point your proxy at a live shred gateway?</b><br>
  Create a NoLimitNodes account at <a href="https://app.nolimitnodes.com/register"><b>app.nolimitnodes.com/register</b></a>, add Jito Shreds and whitelist your public key.
</p>
