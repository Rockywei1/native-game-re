# Source 2 Playbook

All structures and module layouts below are baseline hypotheses that must be confirmed on the exact target build. Pair with `references/rendering-overlay.md` only when building real-time rendering diagnostics.

## 1. Module Architecture
Map responsibilities across loaded binaries before tracing pointers:
- `schemasystem.dll` (`libschemasystem.so`): Runtime reflection registry for class layouts, inheritance chains, and field byte offsets.
- `client.dll`: Client-side entity instances, prediction, scene-graph nodes, camera/view matrices, and UI panels.
- `server.dll` *(present in local/offline/listen-server installs)*: Authoritative simulation rules, entity spawning, ability/state logic, and server-side event dispatch.
- `engine2.dll`: Frame loop, sign-on lifecycle, map loading, and `.dem` demo recording/playback.
- `networksystem.dll`: `CNetChan` framing, Snappy/LZSS compression, `SteamNetworkingSockets` / UDP transport, and Protobuf net-message routing.
- `particles.dll`, `animationsystem.dll`: Parallel particle and skeletal evaluation scheduled across `tier0.dll` worker threads.
- `inputsystem.dll`, `rendersystemdx11.dll`, `rendersystemvulkan.dll`: Input routing and graphics presentation backends.

## 2. Dynamic Schema & `CUtlStringToken` Resolution
- Query module interfaces via the exported `CreateInterface` factory (confirm interface version strings from string xrefs or the module's `InterfaceReg` linked list).
- Traverse `CSchemaSystem` -> `FindTypeScopeForModule("client.dll")` (or `"server.dll"`) -> `FindDeclaredClass(...)` -> iterate declared fields **and recurse base-class metadata** at startup to populate a build-resilient offset table. Fail loudly if any required schema field is missing.
- **`CUtlStringToken` (`MurmurHash2`)**: Source 2 schema annotations, modifier keys, and compiled KV3 (`.vdata_c`) blobs frequently store 32-bit `CUtlStringToken` hashes (`MurmurHash2` typically seeded with `0x31415926`—confirm exact seed in disassembly) rather than raw strings; build a reverse hash dictionary from `.vpk` string/resource tables when decoding hashed keys.

## 3. Entity Handle Table, Scene Graph & Containers
- **Chunked Handle Table (`CGameEntitySystem`)**: Entities live in chunked `CEntityIdentity` blocks. **Never** hardcode `sizeof(CEntityIdentity)` (stride varies across builds and titles, e.g., `0x70` vs. `0x78`)—extract the exact chunk shift, mask, and identity stride directly from `GetEntityByIndex` disassembly on the pinned build.
- **`CHandle` Serial Validation**: A 32-bit `CHandle` packs entry index bits plus serial/generation bits; verify both index bounds and serial equality against `CEntityIdentity` so recycled entity slots never alias destroyed objects.
- **PVS Dormancy Invariant (`m_bDormant`)**: Check `m_bDormant` on `CGameSceneNode` / entity identity. Dormant entities outside the server's Potentially Visible Set stop receiving snapshot updates—their cached origin and state remain frozen at last-seen values until dormancy clears.
- **Transforms & Parallel Bone Buffers**: World coordinates live on `C_BaseEntity` -> `CGameSceneNode` (`m_vecAbsOrigin`); skeletal transforms live under `CSkeletonInstance` / `CModelState`. Validate both bone count bounds **and** non-null bone matrix array pointers on every read (a positive bone count can transiently pair with an unmapped pointer during `tier0.dll` parallel animation jobs).
- **Engine Containers**: Confirm exact layouts for `CUtlVector`, `CNetworkUtlVectorBase`, and `CUtlTSHash` before iterating child lists or modifier tables.

## 4. Threading, `FrameStageNotify` & Event Hooks
- **Single-Stage Filtering**: `FrameStageNotify` executes multiple times per frame across distinct stage enums. Gate inspection logic to the single required stage enum rather than re-scanning on every callback entry.
- **Worker-Thread Safety**: Never call native scene-node, entity, or particle mutators from `Present` or during stages concurrent with `tier0.dll` worker jobs. Build immutable POD snapshots on a synchronized main-thread stage and read them lock-free in `Present`.
- **Discrete Events**: Prefer `IGameEventManager2`, combat/telemetry logs, or Protobuf net-message callbacks over high-frequency memory polling for discrete state transitions.

## 5. View Matrix & Backend Conventions
- Verify the 4x4 `ViewMatrix` in `client.dll` (right-handed `+Z` up in standard Source coordinates) against local camera rotation and DPI/viewport bounds.
- Account for NDC Y-axis flip and depth clip-range differences when supporting both `rendersystemdx11.dll` (`[0, 1]`) and `rendersystemvulkan.dll`.

## 6. `.vpk` Archives, `.dem` Replays, Sub-Tick Timing & Local `server.dll`
- **`.vpk` Resource Extraction**: Source 2 packs maps, scripts, KeyValues3 (`.vdata_c`, entity/item/ability tables), and localization inside `.vpk` archives (`pak01_dir.vpk`). Use `ValveResourceFormat` (Source 2 Viewer / CLI `Decompiler`) read-only rather than reinventing VPK/KV3 parsers (pair with `references/asset-unpacking.md`).
- **Offline `.dem` Replays as Protocol Ground Truth**: Across Source 2 titles supporting match/session replays, parse `.dem` files (`manta`, `clarity`, `ValveResourceFormat`) first—replays store exact varint-framed Protobuf net-messages, string tables, `CDemoSendTables` field serializer trees, and `CSVCMsg_PacketEntities` LSB-first delta bitstreams offline without live socket capture.
- **Sub-Tick Fractional Timestamps (`subtick`)**: Modern Source 2 user-command and combat Protobuf messages (`CSubtickMoveStep` / `CSGOInterpolationInfoPB`) attach normalized intra-tick floats (`when` in `[0.0, 1.0)`) to actions within a single server tick. Preserve sub-tick float ordering during `.dem` or packet analysis instead of collapsing intra-tick sequences to integer ticks.
- **Local `server.dll` Inspection**: Many Source 2 distributions ship `server.dll` for offline/LAN hosting (`sv_lan 1` / `map <name>`). Inspect `server.dll` schemas and VScript/Lua bindings directly before synthesizing clean-room server rules from scratch.
