# Changelog

All notable changes to `ocean-blood-core` (`cell:ce.ocean`) are documented in this file.

## [2.0.0] - 2026-12-30

### Added
- Upgraded in-place to **Pure Blood `0.0.26`** under the **MIT** license (`cell:ce.ocean@2.0.0`, route `ce://ocean`).
- Implemented the **Zero-Upload Peer-Filesystem Capability Architecture** on top of **`ce://trana`** (`src/ocean_aggregator.blood`): owners keep files on their own filesystem and register direct BLAKE3-256 capability pointers (`share_peer_pointer`, `DeliveryMode.PeerFilesystemDirect`, `trana.fs:read:<node>:<slug>`) with zero central blob duplication.
- Supported all 7 asset kinds (`HtmlApp`, `ProgressDoc`, `VideoMedia`, `BrandImage`, `CodeBundle`, `BinaryAsset`, `Dataset`), fail-closed 10-family secret/PII scanning, OS secret root blocking, path-traversal and loopback/`file://` leak rejection, `CE-SCOPE-20` visibility ACLs, IDF-weighted BM25 search, signed `RevocationTombstone` (`410 ContentRevoked`), and hardware `PermanentDelete` passkey enforcement (`403 PasskeyRequired` -> `ce://approve`).
- Added 16-worker concurrent Pure Blood HTTP/1.1 capability server (`src/ocean_http.blood`) streaming directly from peer filesystems with HTTP `206 Partial Content` Range support (`/f/<slug>`, `/cid/<cid>`), `POST /api/ocean/share`, `GET /api/ocean/trana-providers`, `POST /api/ocean/upload` (browser drop fallback), `POST /api/ocean/revoke`, `POST /api/ocean/purge`, `POST /api/ocean/trana-sync`, `GET /.well-known/ce-capability.json`, and `GET /api/trana/catalog`.
- Added Obsidian × Phosphor Amber × Hacker Emerald `ce://ocean` web UI (`web/index.html`) showing zero-upload peer assets, live `ce://trana` capability providers, inline preview modal, copy `ce://` share links, `ce-ocean share` CLI helper, Trana sync, and instant revocation.
- Added 18 new Pure Blood VM unit tests in `src/ocean_aggregator_tests.blood`.
- Added Pure Blood `0.0.26` remote CLI module (`src/ocean_cli.blood`) for 1-command zero-upload peer sharing (`share`), search (`find`), listing (`ls`), revocation (`revoke`), Trana sync (`trana-sync`), health (`agg-health`), and native `ce://ocean` opening (`open`).

### Preserved
- Retained 100% backward compatibility with all v1.0.0 `ocean.core` CLI commands (`health`, `counts`, `index-dir`, `get`, `search`, `merge-json`, `forks`, `export-json`) and all P07 unit tests.

## [1.0.0] - 2026-12-29

### Added
- Initial Pure Blood `ocean.core` document indexer with BLAKE3-256 CIDs, content-body secret scanner, multi-device `merge-json`, conflict-preserving `forks`, untrusted-data `get` envelope, CE-SCOPE-20 ACLs, and IDF-weighted BM25 search (`3813c9b`).
