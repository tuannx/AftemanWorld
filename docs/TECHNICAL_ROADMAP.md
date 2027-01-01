# Technical Roadmap — Zero-Building Earth

Engineering-only implementation plan built around a **$0/month free-tier MVP stack**.

## Locked Zero-Cost Infrastructure

| Component | Service | Hard Free-Tier Limits | Role |
| --- | --- | --- | --- |
| Static Client & WASM | [Cloudflare Workers Static Assets](https://developers.cloudflare.com/workers/platform/pricing/) | Bundle ≤ 64 MiB uncompressed; static requests free & unlimited | Hosts SPA, `.wasm`, shaders |
| Signaling & Index | Workers Free + D1 + Durable Objects | 100k req/day; 10 ms CPU/req; D1 5 GB; SQLite-backed DO only | WebRTC SDP handshake, S2 chunk index (WebSocket Hibernation) |
| Tiles & Snapshots | Cloudflare R2 + IPFS / WebTorrent | R2 10 GB-month free, 0 egress; 1M Class A, 10M Class B/mo | Base 4×4 km raster tiles & zstd snapshots |
| 24/7 Relay / Seed | [Oracle Cloud Ampere A1](https://www.oracle.com/cloud/free/) | 2 OCPU / 12 GB RAM; 200 GB disk; 10 TB egress/mo | STUN/TURN, Iroh/libp2p relay, WebTorrent seed |
| Auth (`Signer`) | [Internet Identity 2.0 (`id.ai`)](https://id.ai/about) + Ed25519 | Passkeys / SSO via `@icp-sdk/auth`; 0 canister calls/block | Session delegation + local Ed25519 fallback |

## Week 1 Technical Checklist

1. Extract one **4×4 km** real-world region (Copernicus DEM + building footprint mask) and upload the compact binary heightmap/biome tile to Cloudflare R2.
2. Scaffold the **Rust/WASM + Three.js** client with Greedy Meshing for a single static chunk and deploy to Cloudflare Workers Static Assets.
3. Implement the abstract `Signer` trait/interface with local **Ed25519** generation first, plus a stub adapter for `@icp-sdk/auth` (`id.ai`).

## Phased Engineering Plan

### Phase 0 — Static Terrain PoC (2–4 weeks)

- **P0 Vital Dev:** Offline DEM/HydroSHEDS/masking pipeline → R2 tile; deterministic Rust/WASM terrain generation + Greedy Meshing; HUD showing FPS and real lat/lon.
- **P1 Nice-to-Have:** Simple day/night toggle, free-fly camera, shareable coordinate URL query params.
- **Technical Targets:** ≥ 60 FPS desktop (≥ 30 FPS mid-range mobile); Brotli-compressed WASM+JS ≤ 2 MB; cold load ≤ 4s on 4G; client RAM ≤ 512 MB.
- **Go/No-Go Gate:** 100% deterministic terrain match across browsers, zero WebGL/WebGPU crashes, cold load < 4s on 4G.
- **Scope Cut:** No multiplayer, no inventory/survival, stay on WebGL2 if WebGPU adds complexity before 60 FPS is met.

### Phase 1 — P2P Delta Sync & `Signer` (1–2 months)

- **P0 Vital Dev:** Basic break/place blocks; `Signer` integration (`id.ai` `@icp-sdk/auth` + local Ed25519 fallback, single session delegation); CRDT Causal `LWW-Element-Set` keyed by `(chunk, idx)`; Durable Objects signaling (WebSocket Hibernation) + Oracle A1 relay/STUN/TURN.
- **P1 Nice-to-Have:** Online peer counter, zstd/postcard delta batching, IndexedDB local cache.
- **Technical Targets:** p95 sync latency ≤ 300 ms regional; Worker CPU ≤ 5 ms/req (safe headroom under 10 ms); batched Ed25519 verification in WASM without frame drops; rate-limit 20 ops/sec + optional micro-PoW against spam.
- **Go/No-Go Gate:** Two offline clients editing blocks converge 100% identically upon reconnect with zero lost edits; Oracle A1 relay stable for 7 consecutive days.
- **Scope Cut:** Zero client-side crypto mining; zero per-block canister calls; single shared spawn corridor.

### Phase 2 — Multi-Cell S2, Snapshots & Anti-Griefing (2–4 months)

- **P0 Vital Dev:** S2 cell partitioning & D1 spatial index; epoch zstd snapshots on R2 + IPFS/WebTorrent seeding; stamina/block-hardness anti-griefing + federated relay pubkey blocklists.
- **P1 Nice-to-Have:** Organic footpath erosion (grass → dirt), selectable community relays, complete open-data attribution page.
- **Technical Targets:** Compressed region snapshot ≤ 500 KB–2 MB; multi-tier LOD holding ≥ 60 FPS; client RAM ≤ 768 MB; 7-day compaction cycle.
- **Go/No-Go Gate:** ≥ 5 independent community nodes pinning snapshots with stable convergence.
- **Scope Cut:** Keep world open to 2–3 curated river basins instead of enabling the entire globe at once; defer complex fluid physics and combat.

### Phase 3 — Open SDK & Federation (6+ months)

- **P0 Vital Dev:** Sandboxed plugin/modding SDK (WASM or Lua) with strict memory/CPU caps; relay-to-relay federation protocol for exchanging blocklists and snapshot CIDs; optional Merkle-root anchoring for heritage snapshots.
- **P1 Nice-to-Have:** Community biome presets, static web diorama exporter.
- **Technical Targets:** Sandboxed plugins run off the main render thread; fresh client reconstructs an entire region from a single CID in < 10 seconds.
- **Go/No-Go Gate:** ≥ 10 external contributors shipping PRs/mods/relays with no single-node operational dependency.

## Hard Guardrails

- Keep all heavy compression, signing, and verification inside **client WASM** to stay comfortably under the **10 ms** Worker Free CPU limit.
- Reserve **Oracle A1** strictly for STUN/TURN, relay, and seeding — never serve static game bundles from it.
- Compact delta logs every 7 days into zstd snapshots.
- Never run cryptocurrency miners on player devices.
