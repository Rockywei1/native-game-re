# Unreal Engine 4 / 5 Playbook

All structures and pointer chains below are baseline hypotheses that must be confirmed on the exact target build. Pair with `references/rendering-overlay.md` only when building real-time rendering diagnostics.

## 1. Version Gates & Packaging (Confirm First)
Determine the exact minor version via PE/ELF `FileVersion`, engine build strings, or `FEngineVersion` xrefs:
- **Name Table**: Pre-4.23 uses `TNameEntryArray` (`GNames`); 4.23+ uses block-allocated `FNamePool` with packed `FNameEntryHeader` (verify ANSI/Wide bit, length bitfields, and whether `WITH_CASE_PRESERVING_NAME` adds an extra `ComparisonId` field shifting entry stride).
- **Reflection**: Pre-4.25 stores `UProperty` as `UObject` subclasses; 4.25+ splits properties into `FField`/`FProperty` linked off `UStruct::ChildProperties`.
- **UE5 Large World Coordinates (LWC)**: UE5.0+ migrates `FVector`, `FQuat`, `FRotator`, and `FMatrix` to `double` precision (`FVector` = 24 bytes; `FTransform` alignment shifts). Never assume 32-bit `float` transforms on UE5 without disassembly verification.
- **Object Array**: Check whether `GUObjectArray` uses chunked `TUObjectArray` (verify elements-per-chunk constant in indexing disassembly, commonly `0x10000`) vs. flat array, and confirm `FUObjectItem` stride (commonly 16 or 24 bytes).
- **Asset Storage & Unversioned Properties (`.usmap`)**: UE4.26+/UE5 builds commonly ship **IoStore** containers (`.utoc`/`.ucas` managed by `FIoDispatcher`) alongside or instead of `.pak`, and enable **Unversioned Property Serialization** (`bUseUnversionedPropertySerialization`), which strips property names and type headers from cooked `.uasset` exports. Recover or generate a build-matched `.usmap` schema file via runtime reflection (`UE4SS` / `Dumper-7`) before attempting to deserialize `UDataTable` or `UDataAsset` exports in `FModel` or custom tools.

## 2. Core Discovery, Containers & Pointer Indirection
- Locate `GWorld`, `GNames`/`FNamePool`, and `GUObjectArray` via engine log string xrefs, `UObject::ProcessEvent` call sites, or build-matched SDK dumpers (`UE4SS` / `Dumper-7`) rather than stale public AOBs; normalize all static addresses (`RVA = StaticVA - DefaultImageBase`).
- Customized UE builds frequently wrap `GWorld`, `FNamePool`, `OuterPrivate`, or `ClassPrivate` inside inline accessors or obfuscated proxy structs—inspect `GetWorld()` and `FName::ToString()` disassembly before assuming raw pointer layouts.
- **`TSparseArray` (`TMap` / `TSet`) Bitvector Trap**: Unreal's `TMap` and `TSet` store elements inside a `TSparseArray` that leaves unallocated holes when entries are removed. **Never** iterate `Data` linearly from `0 .. Num() - 1`—always read `AllocationFlags` (bitvector) or bound against `GetMaxIndex()` while testing `(AllocationFlags[idx >> 5] & (1u << (idx & 31))) != 0`, or you will dereference freed/uninitialized slots.

## 3. `UObject` Lifetime, GC & `GameThread` Safety
- **GC Flag Validation**: Before dereferencing cached `UObject*` pointers or iterating actors, check `ObjectFlags` / `InternalFlags` against `RF_BeginDestroyed`, `RF_FinishDestroyed`, and `EInternalObjectFlags::Garbage` (or legacy `PendingKill`) to prevent UAF crashes during level streaming or actor teardown.
- **`GameThread` Affinity**: Never invoke `UObject::ProcessEvent`, `StaticFindObject`, `LineTrace`, or `UObject` mutators from a render or external worker thread. UE enforces `GameThread` assertions and internal GC locks; snapshot immutable POD structs on `GameThread` for off-thread consumption.

## 4. World Traversal, Transforms & Camera
- **Standard Hierarchy**: `GWorld` -> `OwningGameInstance` -> `LocalPlayers[0]` -> `PlayerController` -> `AcknowledgedPawn` (`PlayerState`, `GameStateBase`).
- **World Partition / Level Streaming**: `PersistentLevel->Actors` misses streamed sub-levels in open-world maps. Iterate `UWorld->Levels` (`TArray<ULevel*>`) and deduplicate safely.
- **Transforms & Skeletons**: World transform resides on `RootComponent` (`RelativeLocation` / `ComponentToWorld`). `USkeletalMeshComponent` bone buffers are typically double-buffered (`ComponentSpaceTransforms` + current read index) and stop updating when culled by LOD/visibility—verify `bRecentlyRendered` / `LastRenderTime`, non-null array pointer, and bone count bounds before reading.
- **Camera**: `PlayerController->PlayerCameraManager->CameraCachePrivate.POV` (`Location`, `Rotation`, `FOV`). Confirm horizontal vs. vertical FOV convention and `AspectRatioAxisConstraint` scaling on ultrawide/non-16:9 viewports.

## 5. Archives, Replication Stacks (`UNetDriver` vs. `Iris`) & Replays
- **Disk Archives (`.pak` / `.utoc` / `.ucas`)**: Prefer `FModel` (with matched `.usmap`) or `repak` for read-only extraction of `UDataTable`, `UDataAsset`, and `.locres` localization tables. Inspect `FPakInfo` / `FIoStoreTocHeader` flags first to distinguish uncompressed, `Oodle`/`Zlib`/`Zstd`-compressed, and encrypted blocks (pair with `references/asset-unpacking.md` and `references/crypto-codecs.md`).
- **Classic Replication vs. UE5 `Iris`**: Classic UE multiplayer serializes bitstreams via `UNetDriver` -> `UNetConnection` -> `UActorChannel` (`FNetBitWriter` / `FNetBitReader`, reflection-driven `FRepLayout`, and `ReceivedRPC` / `FUNC_Net`). On UE 5.1+ builds, check whether the project enables the data-oriented **Iris** replication system (`UReplicationSystem`, `FNetSerializationContext`, `FNetSerializer` vtables) before tracing replicated property layouts.
- **Offline Replays & Local Listen-Server Baselines**: Check whether the build supports UE network demos (`.replay`) or local listen-server hosting (`open <MapName>?listen`) first—local `127.0.0.1` listen-server sessions and `.replay` files provide deterministic, risk-free packet baselines for protocol analysis and standalone server emulation.
