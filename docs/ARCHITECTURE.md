# Architecture — Zero-Building Earth

Technical architecture for a decentralized, voxel-based open world grounded in primordial Earth topography.

## 1. Base World + Player Delta Model

| Layer | Mutability | Storage | Description |
| --- | --- | --- | --- |
| **Base World** | Immutable (read-only) | ~0 bytes synced | Generated deterministically at client runtime from open geospatial rasters + fixed `global_seed`. |
| **Player Delta** | Append/merge | Small zstd batches | Records only player-modified voxels: `(s2_chunk_id, local_idx, block_id, hlc, pubkey, sig)`. |

Any two peers querying the same world coordinate `(x, y, z)` compute the identical base block before applying deltas.

## 2. Real-World Data → Voxel Pipeline

| Layer | Open Source | Role | License |
| --- | --- | --- | --- |
| Elevation (DSM) | [Copernicus DEM GLO-30/90](https://dataspace.copernicus.eu/explore-data/data-collections/copernicus-contributing-missions/collections-description/COP-DEM) | Mountains, valleys, coastlines (30m/90m) | Free (mandatory ESA/DLR/Airbus attribution) |
| Hydrology | [HydroSHEDS / HydroATLAS](https://www.hydrosheds.org/faq) | Continuous rivers, basins, natural lakes | Product-specific (free with citation) |
| Land Cover | [ESA WorldCover 10m](https://esa-worldcover.org/en/data-access) | Forests, grasslands, wetlands, deserts | CC BY 4.0 |
| Soil & Bedrock | [ISRIC SoilGrids 250m](https://isric.org/explore/soilgrids) | Topsoil, sand, clay, subsurface geology | CC BY 4.0 |
| Structure Masking | [Overture / OSM / MS Footprints](https://wherobots.com/discover/building-footprint/) | Masks modern buildings & roads for natural inpainting | ODbL (OSM/Overture US) & CDLA-Permissive-2.0 (MS global) |

### Spatial Indexing, Scale & Deterministic Function

- **S2 Geometry vs H3:** Cubic voxel chunks (`16×16×256`) map cleanly to **S2** quadrilateral cells without edge distortion. [Uber H3](https://github.com/uber/h3) (Apache 2.0) is reserved for macro-level routing and density telemetry if needed.
- **Horizontal Scale `1:10`:** 1 block ≈ 10 real meters horizontally (with non-linear or `1:4` vertical compression) keeps terrain dramatic while making exploration and social encounters feasible.
- **Deterministic Base Function:**
  `base_block(x, y, z) = biome_rule(height(x, z), water(x, z), soil(x, z), noise3D(seed, x, y, z))`
  Areas masked by modern structures are inpainted by interpolating neighboring natural elevation and biomes.

## 3. Decentralized Sync, CRDT & Anti-Griefing

- **P2P Transport:** [Iroh](https://docs.iroh.computer/protocols/using-quic) (pure-Rust QUIC with automatic NAT traversal and relay fallback) or `libp2p` with WebRTC/WebTransport for browsers.
- **Content-Addressed Snapshots:** Periodic epoch compaction bundles chunk deltas into zstd snapshots pinned via IPFS / WebTorrent CIDs. New clients fetch one snapshot instead of replaying historical logs.
- **Conflict Resolution (CRDT):** Causal `LWW-Element-Set` keyed by `(s2_chunk_id, local_idx)`, ordered with a **Hybrid Logical Clock (HLC)** and deterministic tie-breaking on `hash(pubkey)`. Every peer verifies the **Ed25519** signature before applying changes.
- **Anti-Griefing (Local-First MVP):** No heavy blockchain dependency for gameplay. Abuse mitigation uses block-hardness stamina, HLC-bounded action rate limits (e.g., 20 ops/sec), optional micro-PoW for new identity creation, and federated relay blocklists. Optional Merkle-root anchoring of heritage snapshots is deferred to later phases.

## 4. Auth (`Signer` Abstraction)

- Abstract `Signer` interface decouples identity from block sync.
- Default adapter: **Internet Identity 2.0 (`id.ai`, `@icp-sdk/auth`)** using passkeys or Google/Apple/Microsoft SSO to obtain a short-lived session delegation.
- Fallback adapter: locally generated **Ed25519** keypair.
- Neither adapter calls a canister on individual block edits.

## 5. Engine Comparison & Required Rendering Techniques

| Stack Option | Pros | Cons | Best Fit |
| --- | --- | --- | --- |
| **Web-first (Three.js/WebGPU + Rust/WASM)** | Zero-friction browser entry, instant sharing | Browser RAM/GPU caps, WebRTC NAT complexity | **Selected for MVP** |
| **Native (Bevy + Rust)** | High performance, clean ECS, native Iroh/QUIC | Install friction, longer UI/shader build | Large-scale desktop client |
| **Fork [Luanti / Minetest](https://github.com/luanti-org/luanti) (LGPL-2.1)** | Mature voxel engine, Lua modding, 62,000³ maps | Client-server core requires deep C++ refactor for P2P CRDT | Survival prototyping |

**Mandatory Rendering Techniques:**
1. **Greedy Meshing** (60–90% triangle reduction across flat voxel faces)
2. **Multi-tier LOD** (distant heightmap / coarse mesh fallback)
3. **Async Chunk Streaming** (load/unload by view radius)
4. **Palette Compression** (4–8 bit block indices per chunk)

## 6. Technical Risks & Mitigations

- **Delta Bloat:** Periodic compaction every 7 days into latest-state zstd snapshots; retain granular logs only within a 7–30 day rolling window.
- **Speed / Resource Cheats:** Peers and relays enforce stamina, reach, and rate limits against HLC timestamps, dropping invalid signed ops locally.
- **Open Data Attribution:** Maintain a dedicated attribution notice for Copernicus DEM, ESA WorldCover, SoilGrids, HydroSHEDS, and comply with ODbL share-alike terms if redistributing raw OSM-derived layers.
- **Premature Blockchain Coupling:** Keep local-first Ed25519 + CID sync stable before introducing optional heritage hash anchoring.
