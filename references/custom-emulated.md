# Unknown, Custom, Retro, Mobile & Emulated Engine Playbook

Analyze proprietary or undocumented binaries from external OS/asset/network boundaries and internal data invariants simultaneously. Pair with `references/rendering-overlay.md` only when building real-time rendering diagnostics.

## 1. Top-Down Boundary Discovery (Scripting, Graphics, Input & Net)
- **Official Scripting & Addon Layers (Check First)**: Many proprietary RPG, strategy, and custom C++ engines embed Lua, Python, JS, or XML UI scripting VMs. Check whether official script APIs already expose the needed telemetry; even when native analysis is required, `lua_register` / `luaL_Reg` string tables provide direct static xrefs into core C++ subsystems.
- **Graphics Constant Uploads**:
  - *D3D11 / OpenGL*: Inspect `ID3D11DeviceContext::Map`/`UpdateSubresource` or `glUniformMatrix4fv` for per-frame 4x4 View/Projection matrix uploads.
  - *D3D12 / Vulkan*: Modern renderers stream camera data via **persistently mapped upload ring buffers**, Copy-Queue `DEFAULT` heaps, or bindless root constants/push constants—`Map` breakpoints alone will miss them. Capture a single frame in RenderDoc or PIX on a local test instance to identify the camera CBV/UBO binding and trace back to the owning C++ camera struct.
- **Input Dispatch**: Trace `GetRawInputData`, `IDirectInputDevice8::GetDeviceState`, `XInputGetState`, or `WndProc` handlers to locate normalized input state and the local controller/scene manager singleton.
- **Socket & Middleware Entry Points**: Trace `WSASend`/`WSARecv`/`sendto`/`recvfrom`, TLS read/write functions (`SSL_write`/`SSL_read`), or transport libraries (`ENet`, `RakNet`, `KCP`, `SteamNetworkingSockets`) forward into packet framing and opcode dispatchers.

## 2. Bottom-Up Struct Recovery on Stripped Binaries (No PDB / No RTTI)
1. Anchor on one unambiguous runtime scalar in a local test environment (world coordinate, velocity component, tick/frame counter, or animation timer).
2. Locate the writing instruction (`movss [rcx+0x??], xmm0` on x64; `str s0, [x0, #0x??]` on ARM64) to identify the owning struct base pointer; remember to check callers for MSVC `/LTCG` custom register conventions before hooking internal updaters.
3. Map the struct in ReClass.NET: check `[base+0]` for a vtable pointer, inspect MSVC `RTTICompleteObjectLocator` (`vtable[-1]`) or Itanium `_ZTI` if present, and verify adjacent fields (transform matrix, velocity vector, state bitflags, owner handle).
4. **Fully Stripped / No-RTTI Clustering**: When both symbols and RTTI are stripped, classify types by vtable slot count, pure-virtual/destructor slot patterns, constructor initialization order (vtable store followed by field defaults), domain float constants (`9.81`, `pi`, fixed `dt`), log/assertion format strings, and call-graph topology.
5. Cross-reference the constructor or vtable write to locate the owning slab allocator, intrusive linked list, `std::vector`, or manager singleton rather than chaining fragile multi-level stack pointers.

## 3. Proprietary Containers, Multi-Endpoint Topologies & Static Dispatchers
- **Custom Virtual File Systems (VFS)**: Proprietary engines frequently split archives into index + data volumes (`.mnf`/`.dat`, `.idx`/`.bin`, `.mpq`, `.vfs`). Cross-reference file-I/O imports (`CreateFileW`, `ReadFile`, `MapViewOfFile`, `openat`, `mmap`) or extension strings to locate the VFS header/TOC parser before writing unpackers (pair with `references/asset-unpacking.md`).
- **Auth-to-Zone Endpoint Handoffs**: Stateful client-server engines commonly separate login/directory servers from world/instance shards, switching IP/port dynamically on map entry. Record every endpoint transition during Phase-0 triage before designing protocol dissectors or `127.0.0.1` server emulators.
- **Client-Driven `S->C` Schema Recovery**: For legacy/EOL builds without live servers, trace socket receive buffers into the central `switch(opcode)` jump table or handler registration array (`RegisterPacket(opcode, fn)`) to derive exact `S->C` wire layouts from client reader calls (pair with `references/server-emulation.md`).

## 4. Mobile Native & Hybrid Packages (Android ELF / ARM64)
- **Read-Only Package Triage**: Unpack `.apk`/`.xapk`/`.obb` containers first to classify the runtime: `libil2cpp.so` (switch to `references/unity.md`), `libUE4.so`/`libUnreal.so` (switch to `references/ue.md`), `libcocos2d*.so` (Cocos2d-x/Creator—check `assets/` for encrypted/XXTEA Lua/JSC bundles), or custom `libgame.so` paired with `classes*.dex`.
- **JNI & Network Boundaries**: On `arm64-v8a`, inspect `JNI_OnLoad`, `RegisterNatives` tables, exported `Java_*` symbols, and network stacks (`libssl.so`, BoringSSL, Cronet, OkHttp in DEX, or `libc.so` `send`/`recv`) to locate plaintext serialization buffers above transport encryption.

## 5. Emulated & VM Targets (M68000, MIPS, PowerPC, Custom Bytecode)
- **Guest RAM Mapping**: Locate the host emulator's contiguous or bank-switched guest RAM base pointer and validate guest address bounds, mirroring, and scratchpad regions before dereferencing guest pointers.
- **Guest Endianness**: Match guest byte and word order explicitly (e.g., big-endian Motorola 68000 or PowerPC running on a little-endian x64 host requires `bswap16`/`bswap32` and careful check of whether 16-bit bus emulators store word-swapped host arrays).
- **Emulated Tick Synchronization**: Bind memory reads and input sampling strictly to the emulator's deterministic frame-step callback, never an asynchronous host `sleep` loop.
- **Rollback Netcode State Rewind Trap (GGPO-Style Emulators)**: Rollback netcode engines snapshot and restore guest save-states, re-simulating multiple frames inside a single host display tick. Emulated frame numbers are **non-monotonic**—never assume `frame == prev_frame + 1`. Key state history by `(emulated_frame, state_hash)` and explicitly rewind or invalidate derived state whenever `emulated_frame <= prev_frame`.
