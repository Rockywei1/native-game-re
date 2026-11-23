# Source 2 Playbook

All structures and chains below are starting hypotheses to be confirmed on the exact target build.

## 1. Module Responsibilities
Map core modules before reversing:
- `schemasystem.dll`: Runtime reflection database for class layouts and field offsets.
- `client.dll`: Client entity instances, prediction, scene nodes, camera/view matrix, HUD.
- `engine2.dll`: Main loop, network client, sign-on state, map/server state.
- `inputsystem.dll`, `rendersystemdx11.dll`, `rendersystemvulkan.dll`: Input and graphics backends.

## 2. Dynamic Schema Resolution (No Hardcoded Field Offsets)
- Obtain module interfaces via the exported `CreateInterface` factory (confirm interface version strings from binaries or the module interface linked list).
- Query `CSchemaSystem` -> `FindTypeScopeForModule("client.dll")` -> `FindDeclaredClass(...)` -> iterate declared fields **and recurse base class chains** to build a runtime offset table at startup. Fail loudly if any required field is unresolved.

## 3. Entity System, Scene Nodes & Rendering
- **Chunked Handle Table (`CGameEntitySystem`)**: Entities reside in chunked `CEntityIdentity` blocks. A `CHandle` packs entity index plus serial/generation bits—validate both index bounds and serial match against `CEntityIdentity` to reject stale or recycled handles.
- **Dormancy Trap**: Check `m_bDormant` on `CGameSceneNode` (or entity state). Dormant entities stop receiving server updates; their cached origin, health, and state are stale until they re-enter PVS.
- **Spatial & Skeleton Data**: World position lives on `C_BaseEntity` -> `CGameSceneNode` (`m_vecAbsOrigin`); skeletal bone transforms live under `CSkeletonInstance` / `CModelState` (verify bone struct stride and alignment on the exact build).
- **Engine Containers**: Recognize `CUtlVector`, `CNetworkUtlVectorBase`, and `CUtlTSHash` layouts when iterating modifiers, abilities, or entity sub-lists.
- **View Matrix**: Confirm the 4x4 `ViewMatrix` in `client.dll` (right-handed `+Z` up in standard Source coordinates) by projecting the local entity's own origin and validating viewport/DPI scaling.
