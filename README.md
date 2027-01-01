# Zero-Building Earth

A decentralized, Lego/Minecraft-style open voxel world built on **real-world primordial Earth terrain** — before modern roads, bridges, or buildings existed.

## Core Principles

- **Zero-Building Base World (Deterministic):** Terrain, rivers, coastlines, forests, soil, and bedrock are generated deterministically on the client from open geospatial data + a fixed `global_seed`. Modern structures are masked out and inpainted back to natural biomes. Base world storage cost is effectively **0 bytes**.
- **Player Delta Only:** Only modified blocks are persisted and synced as signed records: `(s2_chunk_id, local_idx, block_id, hlc, pubkey, sig)`.
- **Zero-Cost MVP Infrastructure ($0/month):**
  - **Client:** Rust/WASM + Three.js / WebGPU (deterministic terrain generation, Greedy Meshing, rendering).
  - **Static Assets & WASM:** Cloudflare Workers Static Assets (64 MiB uncompressed limit, free unlimited static requests) + Cloudflare R2 (10 GB free, 0 egress).
  - **Signaling & Spatial Index:** Cloudflare Workers Free (100k req/day, 10 ms CPU/req), D1 (5 GB), Durable Objects SQLite (WebSocket Hibernation).
  - **24/7 Relay / Seed Node:** 1× Oracle Cloud Always Free Arm Ampere A1 (2 OCPU / 12 GB RAM, 200 GB storage, 10 TB egress/month) for STUN/TURN, Iroh/libp2p relay, and WebTorrent seeding.
  - **Snapshots:** Content-addressed zstd epoch snapshots over IPFS / WebTorrent.
- **Abstract `Signer` Auth:** Defaults to **Internet Identity 2.0 (`id.ai`, `@icp-sdk/auth`)** with an automatic local **Ed25519** fallback. Authentication is used strictly for session delegation and signing deltas — never calling a canister per block.
- **No Crypto Miners:** Client devices never run cryptocurrency mining. Spam prevention relies on action rate-limits, block-hardness stamina, federated relay moderation, and optional micro-PoW for new identity registration only.

## Repository Contents

- [`docs/ARCHITECTURE.md`](docs/ARCHITECTURE.md) — System architecture, real-world-to-voxel data pipeline, P2P CRDT sync, engine comparison, and technical risks.
- [`docs/TECHNICAL_ROADMAP.md`](docs/TECHNICAL_ROADMAP.md) — Phased engineering implementation plan (Phase 0 → Phase 3), Vital Dev Requirements, Go/No-Go Gates, and Week 1 technical checklist.
- [`LICENSE`](LICENSE) — MIT License.

## Open Data Attributions

This architecture references the following open geospatial datasets (attribution required when redistributing derived data):

- **Copernicus DEM (GLO-30 / GLO-90):** © DLR e.V. 2010–2014 and © Airbus Defence and Space GmbH 2014–2018 provided under COPERNICUS by the European Union and ESA.
- **HydroSHEDS / HydroATLAS:** See product-specific licensing and citation terms at [hydrosheds.org](https://www.hydrosheds.org/faq).
- **ESA WorldCover 10m v200:** CC BY 4.0.
- **ISRIC SoilGrids 250m:** CC BY 4.0.
- **Building Footprints Masking:** OpenStreetMap / Overture Maps (ODbL) and Microsoft Global ML Building Footprints (CDLA-Permissive-2.0).

## License

Licensed under the [MIT License](LICENSE).
