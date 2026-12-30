# `ocean-blood-core` (`ce://ocean` / `cell:ce.ocean@2.0.0`)

**100% Pure Blood `0.0.26` · MIT Licensed** — the canonical CE-Net **Zero-Upload Peer-Filesystem Viewer, Search Index & Aggregator** built directly on top of **`ce://trana`** (`TRANA-CAP-CONTENT-1.0`).

Replaces local filesystem sharing (`file://.../Agent-Results/...`) with capability-gated, content-addressed **`ce://ocean`** links backed by **`ce://trana`** over post-quantum encrypted `ce-scale`.

## Zero-Upload Peer-Filesystem Architecture

- **NO central upload required:** People keep files right on their own machine's filesystem and expose a capability-gated reference through **`ce://trana`** via `ce-ocean share <local-path>` (`POST /api/ocean/share`).
- **Direct peer-filesystem access:** Authorized peers holding a valid `CE-SCOPE-20` capability read and stream bytes directly from the owner's peer filesystem (`PeerFilesystemDirect`) via `ce://ocean/f/<slug>` and `ce://ocean/cid/<cid>` with **HTTP `206 Partial Content` Range seeking** for smooth MP4 video playback.
- **`ce://ocean` sits ON TOP of `ce://trana`:** Since `ce://trana` is the content, thread, communication, and trust engine, `ce://ocean` aggregates both live `ce://trana` capability providers (`TRANA-CAP-CONTENT-1.0`) and peer-hosted files into one unified Obsidian × Phosphor Amber × Hacker Emerald viewer.

## Core Capabilities

- **Zero-Upload Aggregator Core (`src/ocean_aggregator.blood`)**
  - All 7 asset kinds: `HtmlApp`, `ProgressDoc`, `VideoMedia`, `BrandImage`, `CodeBundle`, `BinaryAsset`, `Dataset`.
  - Deterministic **BLAKE3-256** CIDs (`cid:ocean-<64-hex>`) over raw binary or text bytes.
  - Fail-closed **10-family secret and PII scanner** (`SecretRejected`) + fail-closed OS secret root guard (`/etc`, `/proc`, `/sys`, `/.ssh`, `/.aws`, `/.gnupg`, keyrings) + path traversal (`PathTraversal`) + loopback/`file://` leak rejection (`LoopbackForbidden`).
  - `CE-SCOPE-20` visibility enforcement (`PublicOpenSource`, `OrgInternal`, `PrivateOwner`).
  - IDF-weighted BM25 full-text search and kind filtering.
  - Instant signed **Revocation Tombstones** (`410 ContentRevoked` on `/f/<slug>` and `/cid/<cid>`) plus hardware passkey lock (`403 PasskeyRequired` for `PermanentDelete` at `ce://approve`).
- **16-Worker Concurrent Pure Blood HTTP/1.1 Server (`src/ocean_http.blood`)**
  - `std.tasks.PoolTasks` + `std.sync.Channel<std.os.Fd>` + `Shared<Mutex<OceanHttpBox>>`.
  - Direct peer-filesystem streaming with `HTTP 206 Partial Content`, `/.well-known/ce-capability.json`, `/api/trana/catalog`, `/api/ocean/trana-providers`, `/api/ocean/share`, `/api/ocean/upload` (browser drop fallback), `/api/ocean/search`, `/api/ocean/revoke`, `/api/ocean/purge`, and `/api/ocean/trana-sync`.
- **1-Command CLI (`ce-ocean`)**
  - `ce-ocean share <local-path> [--slug <name>] [--title "<t>"] [--kind html|doc|video|image|code|data|binary] [--scope PublicOpenSource|OrgInternal|PrivateOwner]`
  - `ce-ocean search "<query>"` / `ce-ocean ls` / `ce-ocean revoke <cid-or-slug> --reason "..."` / `ce-ocean trana-sync` / `ce-ocean open [slug]`

## Build, Test & Verify (Linux Worker)

```sh
blood check
blood lint
blood test --engine vm
blood build --release -o dist/ocean-blood-core
```

## License

MIT — see [LICENSE](LICENSE).
