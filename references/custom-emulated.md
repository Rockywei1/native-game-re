# Unknown, Custom, or Emulated Engine Playbook

Attack unknown binaries from both external OS boundaries and internal runtime invariants simultaneously.

## 1. Top-Down (OS, Graphics, Input & Network Boundaries)
- **Graphics Pipeline**: Inspect `ID3D11DeviceContext::Map`/`UpdateSubresource`, `ID3D12` root constants/CBVs, `vkCmdUpdateBuffer`, or `glUniformMatrix4fv` (or single-frame RenderDoc/PIX capture where permitted) to spot per-frame 4x4 View/Projection matrix uploads, then unwind the call stack to the camera object.
- **Input Path**: Break on `GetRawInputData`, `IDirectInputDevice8::GetDeviceState`, `XInputGetState`, or `WndProc` dispatch to locate normalized input buffers and the player/controller singleton.
- **Network / Serialization**: Trace `WSASend`/`WSARecv` or middleware (`ENet`, `SteamNetworkingSockets`, custom UDP wrappers) to locate opcode dispatch tables and entity replication handlers.

## 2. Bottom-Up (Runtime Invariants -> Structures)
1. Locate one indisputable scalar (local coordinate, health, yaw/pitch, frame counter).
2. Set a hardware write/access breakpoint (`DR0`–`DR3`) to capture the updating instruction (e.g., `movss [rcx+0x??], xmm0`).
3. Inspect the base register in ReClass.NET: check `[base+0]` for a vtable pointer, resolve RTTI (`CompleteObjectLocator` / `_ZTI`) if present, and map adjacent fields (position, velocity, flags, team).
4. Cross-reference the vtable or constructor to find the owning pool, linked list, `std::vector`, or global manager singleton instead of relying on brittle deep pointer chains.

## 3. Emulated / VM Targets (e.g., Motorola 68000, MIPS, Custom Bytecode)
- Locate the host emulator's mapped guest RAM base and verify total guest address space size, memory mirroring, and bank-switching rules.
- **Endianness Verification**: Confirm guest vs. host byte order (e.g., M68000 is big-endian on a little-endian x86 host; 16/32-bit reads require byte-swapping or matching the emulator's internal word representation).
- **Deterministic Frame Sync**: Synchronize memory snapshots and input injection strictly to the emulator's emulated frame/tick boundary, never an unsynchronized wall-clock sleep loop.
