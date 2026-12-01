# Unity (IL2CPP, Mono & HybridCLR) Playbook

All structures and offsets below are baseline hypotheses that must be confirmed on the exact target build. Pair with `references/rendering-overlay.md` only when building real-time rendering diagnostics.

## 1. The Managed / Native Bridge
Unity couples managed C# game logic (`GameAssembly.dll` on Windows / `libil2cpp.so` on Android ARM64 under IL2CPP, or JIT/AOT assemblies under Mono) with the C++ runtime (`UnityPlayer.dll` / `libunity.so`).
- Every `UnityEngine.Object` wrapper (`GameObject`, `Component`, `Transform`, `Camera`) holds a native pointer (`m_CachedPtr`, typically right after `Il2CppObject` / `MonoObject` header—verify exact offset per build) pointing to the underlying C++ engine object.
- Reading native structs avoids calling managed getters from foreign threads, but native C++ struct layouts shift across Unity minor releases (`2020.3`, `2021.3`, `2022.3`, `6000.x`).

## 2. Unity IL2CPP, Managed Containers & HybridCLR Triage
- **Metadata & Registration**: Locate `global-metadata.dat` (Windows: `*_Data/il2cpp_data/Metadata/`; Android: `assets/bin/Data/Managed/Metadata/`) and verify magic `0xFAB11BAF` plus format version. When metadata is relocated, mangled, or encrypted, locate `Il2CppCodeRegistration` and `Il2CppMetadataRegistration` in `GameAssembly.dll` / `libil2cpp.so` (`il2cpp_init` xref chain) before running `Il2CppDumper` or `Cpp2IL`.
- **Hidden `const MethodInfo*` Parameter (ABI Trap)**: IL2CPP-generated C++ functions almost always append a hidden trailing `const MethodInfo* method` argument after explicit C# parameters (and `this` for instance calls). On Windows x64 MSVC and Android ARM64 AAPCS64, this occupies the next register or stack slot; passing `nullptr` to shared generic methods faults on `method->rgctx_data` lookup—always verify disassembly before invoking or detouring.
- **Collection Bounds Trap (`List<T>._size` vs. `_items->max_length`)**: Managed `List<T>` stores an `Il2CppArray* _items` backing buffer alongside `int32_t _size`. Because `List<T>.Remove` / `Clear` decrements `_size` without shrinking `_items->max_length` (and sometimes leaves stale pointers in trailing capacity slots), **always** bound iteration strictly to `0 <= i < _size` after checking `_items != nullptr`. For `Il2CppString`, read `int32_t length` (UTF-16 code units at `+0x10` on 64-bit) rather than scanning for a C null byte.
- **Singletons & Boehm GC**: Static singletons live in `Il2CppClass->static_fields`, which stays `nullptr` or zero-filled until `.cctor` executes. Validate `obj->klass` and non-null `m_CachedPtr` on every snapshot.
- **HybridCLR (Huatuo) Hot-Update Detection**: Many commercial Unity IL2CPP titles execute hot-patched gameplay and network C# DLLs via the **HybridCLR** interpreter (`hybridclr::interpreter::Interpreter::Execute` / `RuntimeApi::LoadMetadataForAOTAssembly`) rather than compiling them into `GameAssembly.dll` / `libil2cpp.so`. If expected gameplay classes are absent from `Il2CppDumper` output, inspect AssetBundles / persistent data directories for hot-update CIL assemblies (`.dll.bytes` / `.bytes`) and decompile them directly in `ILSpy` or `dnSpy`.

## 3. Unity Mono Runtime Rules
- Resolve exports from `mono-2.0-bdwgc.dll`, `mono.dll`, or `libmonobdwgc-2.0.so` (`mono_get_root_domain`, `mono_thread_attach`, `mono_domain_assembly_open`, `mono_class_from_name`, `mono_class_get_field_from_name`).
- **Foreign Thread Attachment**: Any native thread invoking Mono C APIs **must** call `mono_thread_attach(mono_get_root_domain())` first and `mono_thread_detach` before thread exit, or GC root scanning will crash.
- **Symbol-Obfuscated Assemblies**: When `Assembly-CSharp.dll` identifiers are renamed/obfuscated, anchor on un-renamed Unity engine base classes (`MonoBehaviour`, `ScriptableObject`, `NetworkBehaviour`), Unity message callbacks (`Awake`, `Update`, `LateUpdate`), and `[SerializeField]` asset references.

## 4. Scene Topology, DOTS/ECS, Transforms & Cameras
- **`DontDestroyOnLoad` & Additive Scenes**: Iterating only `GetActiveScene()` misses persistent network/session managers stored in the `DontDestroyOnLoad` scene and additive sub-scenes.
- **DOTS / Entities (ECS)**: Unity Entities (`Unity.Entities`, common in `2022.3` / `6000.x`) packs unmanaged component structs into 16 KB `ArchetypeChunk` buffers rather than `GameObject` / `m_CachedPtr` hierarchies—confirm ECS vs. `GameObject` architecture during Phase-0.
- **Native Transform Hierarchy**: `TransformAccessReadOnly` stores TRS vectors in contiguous SIMD buffers indexed by a `parentIndices` array; traverse parent indices iteratively with a hard depth cap (e.g., `<= 64`) to prevent cycle hangs on torn reads.
- **Camera Disambiguation**: Multiple `Camera` instances coexist (world, UI, minimap, reflection/shadow passes). Filter by camera tag/culling mask, viewport rect, depth, and live view-matrix rotation; confirm Unity's left-handed coordinate convention (`+Y` up, `+Z` forward).

## 5. Assets, Recovered C# Networking & Local Server Leverage
- **Bundles & Assets**: Use `AssetStudio`, `UABEA`, or `UnityPy` read-only on `.assets`, `globalgamemanagers`, and `UnityFS` AssetBundles (`.bundle` / `.ab`, LZ4/LZMA) to extract `TextAsset` configs, `ScriptableObject` tables, and hot-update assemblies (see `references/asset-unpacking.md`).
- **Protocol Discovery via Dumped Metadata**: Search `dump.cs` or decompiled CIL assemblies for transport and codec classes before touching OS sockets:
  - *Transports*: `Mirror`, `FishNet`, `ExitGames.Client.Photon`, `LiteNetLib`, `kcp2k`, `Telepathy`, `BestHTTP`, `UnityWebRequest`, `System.Net.Sockets`.
  - *Serializers*: `Google.Protobuf.IMessage` (often retains exact `.proto` field numbers and property names), `MessagePack`, `FlatBuffers`, `BinaryReader`/`BinaryWriter`.
- **Serialization Boundary & Shared Server Logic**: Instrument recovered `Send` / `OnReceive` / `Deserialize` method RVAs in local test environments (remembering the trailing `MethodInfo*` ABI slot) and check whether `Assembly-CSharp` / `GameAssembly` already includes shared simulation or local host-mode handlers reusable as a clean-room reference.
