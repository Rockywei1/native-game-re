# Source 2 Playbook

All structures and chains below are starting hypotheses to be confirmed on the exact target build. For 144Hz graphics overlay rules and W2S verification gates, also load `references/rendering-overlay.md` only when building rendering tooling.

## 1. Module Responsibilities
Map core modules before reversing:
- `schemasystem.dll`: Runtime reflection database for class layouts and field offsets.
- `client.dll`: Client entity instances, prediction, scene nodes, camera/view matrix, HUD.
- `server.dll` *(present in local/offline/listen-server installs)*: Authoritative game rules, entity spawning, combat/ability simulation, and server-side state transitions.
- `engine2.dll`: Main loop, sign-on state, map/server lifecycle, demo playback.
- `networksystem.dll`: Network channels (`CNetChan`), packet framing, compression, SteamNetworkingSockets / UDP transport, and Protobuf message dispatch.
- `particles.dll`, `animationsystem.dll`: Parallel particle simulation and skeletal/bone transforms (often dispatched via `tier0.dll` worker threads).
- `inputsystem.dll`, `rendersystemdx11.dll`, `rendersystemvulkan.dll`: Input and graphics backends.

## 2. Dynamic Schema Resolution (No Hardcoded Field Offsets)
- Obtain module interfaces via the exported `CreateInterface` factory (confirm interface version strings from binaries or the module interface linked list).
- Query `CSchemaSystem` -> `FindTypeScopeForModule("client.dll")` (or `"server.dll"`) -> `FindDeclaredClass(...)` -> iterate declared fields **and recurse base class chains** to build a runtime offset table at startup. Fail loudly if any required field is unresolved.

## 3. Entity System, Scene Nodes & Containers
- **Chunked Handle Table (`CGameEntitySystem`)**: Entities reside in chunked `CEntityIdentity` blocks. **Never hardcode `CEntityIdentity` struct stride** (it shifts across builds, e.g., `0x70` vs. `0x78`)—verify the exact stride and chunk shift from `GetEntityByIndex` disassembly on the target build.
- **Handle Validation**: A `CHandle` packs entity index plus serial/generation bits—validate both index bounds and serial match against `CEntityIdentity` to reject stale or recycled handles.
- **Dormancy Trap**: Check `m_bDormant` on `CGameSceneNode` (or entity state). Dormant entities stop receiving server updates; their cached origin, health, and state are stale until they re-enter PVS.
- **Spatial & Skeleton Data**: World position lives on `C_BaseEntity` -> `CGameSceneNode` (`m_vecAbsOrigin`); skeletal bone transforms live under `CSkeletonInstance` / `CModelState`. Always verify both bone count bounds **and** non-null bone transform buffer pointers before reading (a non-zero count does not guarantee a mapped buffer during parallel updates).
- **Engine Containers**: Verify `CUtlVector`, `CNetworkUtlVectorBase`, and `CUtlTSHash` layouts when iterating modifiers, abilities, or entity sub-lists.

## 4. Threading, FrameStage & Event Boundaries
- **Exact Stage Filtering**: `FrameStageNotify` fires multiple times per game frame across distinct stages. Always gate logic to the single required stage enum rather than running per-frame scans on every entry.
- **Parallel Worker Safety**: Never invoke native scene-node, entity, or particle visibility/state mutators from the render thread (`Present`) or during stages concurrent with `tier0.dll` parallel animation/particle worker jobs. Produce read-only snapshots on a safe main-thread boundary and consume them in `Present`.
- **Event & Network Layers**: Prefer event-driven hooks (`IGameEventManager2`, combat log, or protobuf/net-message handlers) over high-frequency polling for discrete state changes (casts, deaths, spawns, map transitions).

## 5. Rendering & View Matrix Conventions
- Confirm the 4x4 `ViewMatrix` in `client.dll` (right-handed `+Z` up in standard Source coordinates) by projecting the local entity's origin and validating viewport/DPI scaling.
- Account for backend differences if supporting both DX11 and Vulkan (NDC Y-axis orientation and depth clip range differences between `rendersystemdx11.dll` and `rendersystemvulkan.dll`).

## 6. Archives (`.vpk`), Replays (`.dem`), Protocols & Local Server Leverage
- **Disk Archives & Text Data**: Source 2 stores maps, scripts, KeyValues (`npc_heroes.txt`, `items.txt`, ability definitions), localization, and compiled assets inside `.vpk` packages (`pak01_dir.vpk`). Use `ValveResourceFormat` (Source 2 Viewer / `Decompiler`) for read-only extraction rather than writing raw VPK parsers from scratch (pair with `references/asset-unpacking.md`).
- **Replay Files (`.dem`) as Zero-Risk Protocol Ground Truth**: Before instrumenting live sockets, check if the target supports `.dem` replays (e.g., Dota 2, CS2). Source 2 `.dem` files contain the exact serialized Protobuf net-messages, string tables, send-table schemas (`CDemoSendTables`), and delta-compressed entity bitstreams (`CSVCMsg_PacketEntities`) in an offline file—ideal for building dissectors and analyzing match telemetry without touching live network traffic.
- **Protobuf & NetChan Recovery**: Source 2 modules embed Protobuf descriptors and message names across `client.dll`, `server.dll`, and `networksystem.dll` (extractable with Protobuf descriptor dumpers). Wire packets combine Snappy/LZSS compression, varint-framed Protobuf messages, and LSB-first bitstreams for entity delta fields (pair with `references/game-protocols.md`).
- **Local Server & Offline Builds**: Many Source 2 titles ship a complete local `server.dll` capable of hosting offline matches or custom lobbies (`sv_lan 1` / `map <name>`). When building offline/custom game modes or studying authoritative rules, inspect `server.dll` schema and official VScript/Lua hooks before attempting to reimplement a clean-room server from scratch.