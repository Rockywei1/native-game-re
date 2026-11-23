# Unknown, Custom, or Emulated Engine Playbook

Attack unknown binaries from both external OS boundaries and internal runtime invariants simultaneously.

## 1. Top-Down (OS, Graphics, Input & Network Boundaries)
- **Graphics Pipeline**:
  - Legacy/DX11/GL: Inspect `ID3D11DeviceContext::Map`/`UpdateSubresource` or `glUniformMatrix4fv` for per-frame 4x4 View/Projection uploads.
  - Modern DX12/Vulkan: Engines frequently use **persistently mapped upload ring buffers**, GPU-local `DEFAULT` heaps fed by Copy Queues, or bindless descriptor tables—do not rely solely on `Map` or `vkCmdUpdateBuffer` breakpoints. Inspect root constant/CBV/push-constant bindings or take a single-frame RenderDoc/PIX capture (where permitted) to identify camera matrix buffers and unwind to the camera owner.
- **Input Path**: Inspect `GetRawInputData`, `IDirectInputDevice8::GetDeviceState`, `XInputGetState`, or `WndProc` dispatch to locate normalized input buffers and the player/controller singleton.
- **Network / Serialization**: Trace `WSASend`/`WSARecv` or middleware (`ENet`, `SteamNetworkingSockets`, custom UDP wrappers) to locate opcode dispatch tables and entity replication handlers.

## 2. Bottom-Up & Stripped Binaries (No Symbols / No RTTI)
1. Locate one indisputable scalar (local coordinate, health, yaw/pitch, frame counter).
2. Under passive or local-analysis environments, trace the updating instruction (e.g., `movss [rcx+0x??], xmm0`) to recover the owning object base.
3. Inspect the base struct in ReClass.NET: check `[base+0]` for a vtable pointer, resolve RTTI (`CompleteObjectLocator` / `_ZTI`) if present, and map adjacent fields (position, velocity, flags, team).
4. **Stripped / No-RTTI Strategy**: When symbols and RTTI are absent, cluster types by vtable size/slot signatures, constructor initialization order (vtable writes followed by field zeroes/defaults), known floating-point constants (gravity, FOV radians, tick dt), error/log strings, and call-graph dominance.
5. Cross-reference the vtable or constructor to find the owning pool, linked list, `std::vector`, or global manager singleton instead of relying on brittle deep pointer chains.

## 3. Emulated / VM Targets (e.g., Motorola 68000, MIPS, Custom Bytecode)
- **Guest Address Space**: Locate the host emulator's mapped guest RAM base and verify total guest address space size, memory mirroring, and bank-switching rules.
- **Endianness Verification**: Confirm guest vs. host byte order (e.g., M68000 is big-endian on a little-endian x86 host; 16/32-bit reads require byte-swapping or matching the emulator's internal word representation).
- **Deterministic Frame Sync**: Synchronize memory snapshots and input handling strictly to the emulator's emulated frame/tick boundary, never an unsynchronized wall-clock sleep loop.
- **Rollback Netcode Trap (GGPO / Fightcade)**: Online rollback emulators routinely restore prior save-states and fast-forward multiple frames inside a single host render tick. Frame counters are **not** monotonically increasing—never assume `frame == prev_frame + 1`. Key derived history/state machines by `(emulated_frame, state_hash)` and explicitly detect and reset/rewind local state whenever the emulated frame number decreases or jumps.