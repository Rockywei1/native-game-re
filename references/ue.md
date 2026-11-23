# Unreal Engine 4 / 5 Playbook

All structures and chains below are starting hypotheses to be confirmed on the exact target build.

## 1. Version Gates (Confirm First)
Determine the exact minor version via PE FileVersion, engine build strings, or `FEngineVersion` xrefs:
- **Name Table**: Pre-4.23 uses `TNameEntryArray` (`GNames`); 4.23+ uses block-allocated `FNamePool` with packed `FNameEntryHeader` (verify ANSI/Wide flag and length bitfields).
- **Reflection**: Pre-4.25 stores `UProperty` as `UObject` subclasses; 4.25+ splits them into `FField`/`FProperty` linked off `UStruct::ChildProperties`.
- **UE5 Large World Coordinates (LWC)**: UE5.0+ migrates `FVector`, `FQuat`, `FRotator`, and `FMatrix` to `double` precision (`FVector` = 24 bytes; `FTransform` alignment shifts). Never assume `float` on UE5 without verification.
- **Object Array**: Check whether `GUObjectArray` uses chunked `TUObjectArray` (verify chunk size in indexing disassembly, commonly `0x10000`) vs. flat array, and confirm `FUObjectItem` stride (often 16 or 24 bytes).

## 2. Core Discovery & Obfuscation Checks
- Locate `GWorld`, `GNames`/`FNamePool`, and `GUObjectArray` via engine log string xrefs, `UObject::ProcessEvent` call sites, or build-matched SDK dumpers (UE4SS / Dumper-7) rather than stale public AOBs.
- Commercial UE builds frequently wrap `GWorld`, `FNamePool`, `OuterPrivate`, or `ClassPrivate` in inline XOR/rotate/shift accessors or proxy structs. Always inspect the disassembly of `GetWorld()` and `FName::ToString()` before trusting raw pointer dereferences.

## 3. Traversal & Runtime Traps
- **Standard chain**: `GWorld` -> `OwningGameInstance` -> `LocalPlayers[0]` -> `PlayerController` -> `AcknowledgedPawn` (`PlayerState`, `GameStateBase`).
- **World Partition / Level Streaming**: `PersistentLevel->Actors` misses streamed sub-levels in open-world titles. Iterate `UWorld->Levels` (`TArray<ULevel*>`) and deduplicate safely.
- **Transforms & Skeletons**: World position lives on `RootComponent` (`RelativeLocation` / `ComponentToWorld`). `USkeletalMeshComponent` bone arrays are often double-buffered (`ComponentSpaceTransforms` + read index) and frozen when culled by LOD/visibility—validate `bRecentlyRendered`/`LastRenderTime` and bone count bounds before reading.
- **Camera**: `PlayerController->PlayerCameraManager->CameraCachePrivate.POV` (`Location`, `Rotation`, `FOV`). Verify horizontal vs. vertical FOV and `AspectRatioAxisConstraint` behavior on non-16:9 viewports.
