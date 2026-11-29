# Unknown, Custom, Retro, Mobile & Emulated Engine Playbook

Analyze unknown binaries from external OS/asset/network boundaries and internal runtime invariants simultaneously. For 144Hz graphics overlay rules and W2S verification gates, load `references/rendering-overlay.md` only when building rendering tooling.

## 1. Top-Down (OS, Scripting, Graphics, Input & Network Boundaries)
- **Official Scripting & Addon Layers (Check First)**: Many proprietary MMORPGs and custom engines expose official Lua, Python, or XML UI scripting layers (e.g., ESOUI Lua API, WoW Lua API). Check whether the goal can be solved directly through official scripting APIs first; even when deeper native inspection is required, registered script function names provide reliable static xrefs straight into core C++ handlers.
- **Graphics Pipeline**:
  - Legacy/DX11/GL: Inspect `ID3D11DeviceContext::Map`/`UpdateSubresource` or `glUniformMatrix4fv` for per-frame 4x4 View/Projection uploads.
  - Modern DX12/Vulkan: Engines frequently use **persistently mapped upload ring buffers**, GPU-local `DEFAULT` heaps fed by Copy Queues, or bindless descriptor tables—do not rely solely on `Map` or `vkCmdUpdateBuffer` breakpoints. Inspect root constant/CBV/push-constant bindings or take a single-frame RenderDoc/PIX capture (where permitted) to identify camera matrix buffers and unwind to the camera owner.
- **Input Path**: Inspect `GetRawInputData`, `IDirectInputDevice8::GetDeviceState`, `XInputGetState`, or `WndProc` dispatch to locate normalized input buffers and the player/controller singleton.
- **Network / Serialization**: Trace `WSASend`/`WSARecv`/`sendto`/`recvfrom`, TLS boundaries (`SSL_write`/`SSL_read`), or middleware (`ENet`, `RakNet`, `KCP`, `SteamNetworkingSockets`) forward into opcode dispatch tables and entity replication handlers.

## 2. Bottom-Up & Stripped Binaries (No Symbols / No RTTI)
1. Locate one indisputable scalar (local coordinate, health, yaw/pitch, frame counter).
2. Under passive or local-analysis environments, trace the updating instruction (e.g., `movss [rcx+0x??], xmm0` on x64 or `str s0, [x0, #0x??]` on ARM64) to recover the owning object base.
3. Inspect the base struct in ReClass.NET: check `[base+0]` for a vtable pointer, resolve RTTI (`CompleteObjectLocator` / `_ZTI`) if present, and map adjacent fields (position, velocity, flags, team).
4. **Stripped / No-RTTI Strategy**: When symbols and RTTI are absent, cluster types by vtable size/slot signatures, constructor initialization order (vtable writes followed by field zeroes/defaults), known floating-point constants (gravity, FOV radians, tick dt), error/log strings, and call-graph dominance.
5. Cross-reference the vtable or constructor to find the owning pool, linked list, `std::vector`, or global manager singleton instead of relying on brittle deep pointer chains.

## 3. Proprietary Online Games, Retro Titles & Custom Archives
- **Custom Archive & VFS Discovery**: Proprietary PC/MMO engines commonly bundle data in custom index + volume pairs (e.g., `.mnf`/`.dat`, `.mpq`, `.bin`/`.idx`, `.vfs`). Inspect file-open imports (`CreateFileW`, `ReadFile`, `fopen`) or archive extension strings to locate the Virtual File System loader before writing custom unpackers (pair with `references/asset-unpacking.md`).
- **Multi-Server & Zone Handoff Topology**: Online MMORPGs and retro client-server titles frequently separate authentication servers from zone/shard/world servers and dynamically switch TCP/UDP endpoints during map transitions. Map every endpoint transition during Phase-0 capture before designing dissectors or local server emulators.
- **Static Packet Dispatcher Recovery**: For legacy/EOL proprietary clients, trace socket receive buffers to the central opcode switch table or handler registration function to recover expected `S->C` wire schemas cleanly (pair with `references/server-emulation.md`).

## 4. Mobile Native & Hybrid Targets (Android ELF / ARM64)
- **Package Triage**: Unpack the `.apk`/`.xapk`/`.obb` archive read-only first to identify the engine layer: `libil2cpp.so` (switch to `references/unity.md`), `libUE4.so`/`libUnreal.so` (switch to `references/ue.md`), `libcocos2d*.so` (Cocos2d-x/Creator with Lua/JS scripts in `assets/`), or custom native `libgame.so` + Java/Kotlin DEX (`classes*.dex`).
- **Native & Network Entry Points**: On Android ARM64 (`arm64-v8a`), inspect exported JNI functions (`JNI_OnLoad`, `Java_*`), bundled Lua/JS loaders, and network libraries (`libssl.so`, BoringSSL, Cronet, OkHttp in DEX, or POSIX `send`/`recv`) to locate plaintext framing and serialization layers before tackling obfuscated codecs.

## 5. Emulated / VM Targets (e.g., Motorola 68000, MIPS, Custom Bytecode)
- **Guest Address Space**: Locate the host emulator's mapped guest RAM base and verify total guest address space size, memory mirroring, and bank-switching rules.
- **Endianness Verification**: Confirm guest vs. host byte order (e.g., M68000 is big-endian on a little-endian x86 host; 16/32-bit reads require byte-swapping or matching the emulator's internal word representation).
- **Deterministic Frame Sync**: Synchronize memory snapshots and input handling strictly to the emulator's emulated frame/tick boundary, never an unsynchronized wall-clock sleep loop.
- **Rollback Netcode Trap (GGPO / Fightcade)**: Online rollback emulators routinely restore prior save-states and fast-forward multiple frames inside a single host render tick. Frame counters are **not** monotonically increasing—never assume `frame == prev_frame + 1`. Key derived history/state machines by `(emulated_frame, state_hash)` and explicitly detect and reset/rewind local state whenever the emulated frame number decreases or jumps.