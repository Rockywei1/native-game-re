# Unreal Engine 4 / 5 Playbook

All structures and chains below are starting hypotheses to be confirmed on the exact target build.

## 1. Version Gates & Packaging (Confirm First)
Determine the exact minor version via PE FileVersion, engine build strings, or `FEngineVersion` xrefs:
- **Name Table**: Pre-4.23 uses `TNameEntryArray` (`GNames`); 4.23+ uses block-allocated `FNamePool` with packed `FNameEntryHeader` (verify ANSI/Wide flag and length bitfields).
- **Reflection**: Pre-4.25 stores `UProperty` as `UObject` subclasses; 4.25+ splits them into `FField`/`FProperty` linked off `UStruct::ChildProperties`.
- **UE5 Large World Coordinates (LWC)**: UE5.0+ migrates `FVector`, `FQuat`, `FRotator`, and `FMatrix` to `double` precision (`FVector` = 24 bytes; `FTransform` alignment shifts). Never assume `float` on UE5 without verification.
- **Object Array**: Check whether `GUObjectArray` uses chunked `TUObjectArray` (verify chunk size in indexing disassembly, commonly `0x10000`) vs. flat array, and confirm `FUObjectItem` stride (often 16 or 24 bytes).
- **Asset Storage**: UE4.26+/UE5 titles commonly use **IoStore** (`.utoc`/`.ucas`) alongside or instead of legacy `.pak` archives when inspecting static asset metadata.

## 2. Core Discovery & Pointer Indirection Checks
- Locate `GWorld`, `GNames`/`FNamePool`, and `GUObjectArray` via engine log string xrefs, `UObject::ProcessEvent` call sites, or build-matched SDK dumpers (UE4SS / Dumper-7) rather than stale public AOBs.
- Commercial UE builds may wrap `GWorld`, `FNamePool`, `OuterPrivate`, or `ClassPrivate` in inline accessor functions or proxy structs. Always inspect the disassembly of `GetWorld()` and `FName::ToString()` before assuming raw pointer layouts.

## 3. UObject Lifetime, GC & GameThread Safety
- **GC Flag Validation**: Before dereferencing cached `UObject*` pointers or iterating actors, validate object flags (`ObjectFlags` / `InternalFlags`) against `RF_BeginDestroyed`, `RF_FinishDestroyed`, and `EInternalObjectFlags::Garbage` (or legacy `PendingKill`) to avoid UAF faults during level transitions and actor destruction.
- **GameThread Affinity**: Never call `UObject::ProcessEvent`, `StaticFindObject`, `LineTrace`, or `UObject` mutators from a foreign/render thread. UE asserts GameThread ownership and acquires internal GC locks; invoking these off-thread risks deadlocks or heap corruption. Snapshot POD data on GameThread for rendering.

## 4. Traversal, Transforms & Camera
- **Standard chain**: `GWorld` -> `OwningGameInstance` -> `LocalPlayers[0]` -> `PlayerController` -> `AcknowledgedPawn` (`PlayerState`, `GameStateBase`).
- **World Partition / Level Streaming**: `PersistentLevel->Actors` misses streamed sub-levels in open-world titles. Iterate `UWorld->Levels` (`TArray<ULevel*>`) and deduplicate safely.
- **Transforms & Skeletons**: World position lives on `RootComponent` (`RelativeLocation` / `ComponentToWorld`). `USkeletalMeshComponent` bone arrays are often double-buffered (`ComponentSpaceTransforms` + read index) and frozen when culled by LOD/visibility—validate `bRecentlyRendered`/`LastRenderTime`, non-null data pointer, and bone count bounds before reading.
- **Camera**: `PlayerController->PlayerCameraManager->CameraCachePrivate.POV` (`Location`, `Rotation`, `FOV`). Verify horizontal vs. vertical FOV and `AspectRatioAxisConstraint` behavior on non-16:9 viewports.