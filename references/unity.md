# Unity (IL2CPP & Mono) Playbook

All structures and chains below are starting hypotheses to be confirmed on the exact target build.

## 1. The Managed / Native Bridge (Core Architecture)
Unity couples managed logic (`GameAssembly.dll` in IL2CPP or JIT assemblies in Mono) with the native C++ engine (`UnityPlayer.dll`).
- Every `UnityEngine.Object` subclass (`GameObject`, `Component`, `Transform`, `Camera`) holds a native pointer (historically `m_CachedPtr` immediately after the managed header—verify exact offset per build) into `UnityPlayer.dll` native objects.
- Reading native structs avoids invoking managed getters from foreign threads, but native offsets vary across Unity minor versions (`2020.3`, `2021.3`, `2022.3`, `6000.x`).

## 2. Unity IL2CPP
- **Metadata Check**: Verify `global-metadata.dat` header magic (`0xFAB11BAF`) and metadata version first. If encrypted, stripped, or relocated on disk, dump the live decrypted buffer after `il2cpp::vm::MetadataCache::Initialize` / `il2cpp_init`, or recover `Il2CppCodeRegistration` and `Il2CppMetadataRegistration` from `GameAssembly.dll`.
- **Static Recovery**: Run Il2CppDumper or Cpp2IL on the matched `GameAssembly.dll` + valid `global-metadata.dat` to recover `Il2CppClass` layouts, field offsets, method RVAs, and `TypeInfo`/`MetadataUsage` tables.
- **Singletons & Static Fields**: Singletons live in `Il2CppClass->static_fields`, which may remain null/zeroed until the class static constructor (`.cctor`) runs at runtime.
- **GC Safety**: Boehm GC reclaims unreferenced objects; validate `Il2CppObject->klass` identity and non-null `m_CachedPtr` on every snapshot.

## 3. Unity Mono
- Resolve exports from `mono-2.0-bdwgc.dll` or `mono.dll` (`mono_get_root_domain`, `mono_thread_attach`, `mono_domain_assembly_open`, `mono_class_from_name`, `mono_class_get_field_from_name`, `mono_compile_method`).
- **Thread Attachment Rule**: Any native thread calling Mono runtime APIs must call `mono_thread_attach(mono_get_root_domain())` first and detach cleanly on exit, or it will crash or corrupt GC roots.
- **Obfuscated `Assembly-CSharp.dll`**: Anchor on un-obfuscated Unity base types (`MonoBehaviour`, `NetworkBehaviour`, `ScriptableObject`), lifecycle hooks (`Awake`, `Update`, `LateUpdate`), and `[SerializeField]` asset references.

## 4. Native Transforms & Cameras (`UnityPlayer.dll`)
- **Transforms**: Native transforms store TRS data in contiguous SIMD hierarchy buffers (`TransformAccessReadOnly` / `TransformHierarchy` + parent index array). Walk parent indices iteratively with a strict depth bound to compute world position externally.
- **Camera Disambiguation**: Multiple `Camera` objects usually exist (main gameplay, viewmodel, UI overlay, minimap, shadow passes). Never assume index 0—filter by main-camera flag/tag, viewport rect, depth, and live projection response. Confirm row- vs. column-major layout and Unity's left-handed convention (`+Y` up, `+Z` forward).
