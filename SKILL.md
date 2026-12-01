---
name: native-game-re
description: >-
  Cross-platform game binary reverse engineering, archive/save/replay unpacking,
  wire-protocol dissection, cipher/codec interoperability recovery, clean-room
  localhost 127.0.0.1 server emulation, crash forensics, and 144Hz diagnostic
  overlays across standalone, client-server, frequently patched, mobile, and
  legacy/EOL builds. Invoke explicitly via /native-game-re or $native-game-re,
  or load automatically when analyzing PE/ELF/Mach-O binaries, x86/x64/ARM64
  assembly, memory/vtable/RTTI layouts, hooks, game containers
  (.pak/.utoc/.vpk/.mnf/.mpq/.dem), pcapng/TCP/UDP/KCP/ENet/RakNet/Protobuf
  traffic, or Unreal Engine 4/5, Unity IL2CPP/Mono/HybridCLR, Source 2, custom,
  and emulated game engines.
license: MIT
metadata:
  version: "3.1.0"
  short-description: Binary RE, archive unpacking, protocol codecs, and 127.0.0.1 server emulation
  slash-command: /native-game-re
---

# Native Game Reverse Engineering, Protocol Dissection & Server Emulation

## 1. Invocation, Slash Command Modes & Stack Defaults
This skill supports both automatic progressive activation and explicit slash-command invocation (`/native-game-re` in Claude Code, Antigravity CLI, Gemini CLI, Cursor CLI, and OpenCode CLI; `$native-game-re` in OpenAI Codex CLI) across standalone, client-server, frequently updated, mobile, and legacy/EOL game builds.

- **Explicit Slash Command Routing (`/native-game-re [mode] [target]`)**:
  When invoked with a leading mode keyword in `$ARGUMENTS` or the user prompt, route directly to the matching workflow after Phase-0 verification:
  - `triage <target>` — Run Phase-0 five-dimension binary, ABI, container, and network topology fingerprinting.
  - `unpack <path>` — Route to [references/asset-unpacking.md](references/asset-unpacking.md) for read-only archive, save-file checksum seal, or replay extraction.
  - `proto <artifact>` — Route to [references/net-capture-instrumentation.md](references/net-capture-instrumentation.md) or [references/game-protocols.md](references/game-protocols.md) for framing, bitstream/Protobuf schemas, and Wireshark Lua dissectors.
  - `codec <artifact>` — Route to [references/crypto-codecs.md](references/crypto-codecs.md) for cipher, checksum, or custom LZ round-trip recovery.
  - `emu <target>` — Route to [references/server-emulation.md](references/server-emulation.md) for staged `M0` through `M3` localhost (`127.0.0.1`) server emulation.
  - `overlay <target>` — Route to [references/rendering-overlay.md](references/rendering-overlay.md) for `<= 1.5 ms` 144Hz D3D9/11/12, Vulkan, ImGui, and W2S diagnostics.
  - `crash <dump_or_log>` — Perform `module+RVA` minidump, disassembly, and register causal-chain forensics.
- **Lowest-Friction Escalation Ladder & 2-Attempt Circuit Breaker**: When no explicit sub-mode forces a tier, evaluate options in ascending complexity before coding:
  1. Official scripting, addon, console, reflection, or offline replay surfaces (Lua/VScript APIs, `.dem`/`.replay` streams, embedded `.proto`/schema tables)
  2. Read-only disk archive and local save/profile container unpacking
  3. Passive wire capture (`Wireshark`/`tshark`) or local testbed HTTP/WebSocket proxy
  4. Local testbed serialization-boundary logging (recording pre-encryption / post-decryption buffers or read-only memory snapshots)
  5. Full static binary disassembly, custom codec/cipher recovery, and clean-room `127.0.0.1` server emulation
  State the chosen tier and why simpler tiers do not suffice in 1–2 sentences. **2-Attempt Auto-Escalation**: If a tier fails falsification twice in a row (unresolved trailing bytes or opaque high-entropy payloads), stop guessing at that tier and escalate immediately to the next tier.
- **Plain-Language Bridge (First-Use Throttled)**: Maintain senior-level precision in code, disassembly, and specs. On first use of an unfamiliar RE or protocol mechanism (bitstreams, RIP relocation, VMT cloning, sparse arrays) in a session, add 1–2 plain sentences explaining what it does and why it matters; do not repeat primers later in the session.
- **Task-Routed Default Stacks**:
  - **Native instrumentation, binary loaders & graphics overlays (Windows)**: `C++17` (pin `/std:c++17` or `CMAKE_CXX_STANDARD 17`; avoid C++20 unless required by an upstream repository), MSVC, `x64`, Windows 10.
  - **Archive/save unpackers, replay/packet dissectors & codecs**: `Python 3` (parsing, Scapy, Frida orchestration), `Rust` (typed high-throughput codecs), `Lua` (Wireshark dissectors, engine scripting).
  - **Clean-room localhost server emulators**: `Python`, `C# (.NET)`, `Go`, `Rust`, or `C++17` (`Asio` when sharing native codecs or extending C++ cores) backed by externalized data tables.
- **Tooling Coverage**: IDA, Ghidra (GUI, headless, and MCP bridges), Binary Ninja, x64dbg, WinDbg, ReClass.NET, System Informer, Frida, Wireshark/tshark, mitmproxy, Fiddler, Scapy, CyberChef, Kaitai Struct, QuickBMS/FModel/AssetStudio/EsoExtractData, Il2CppDumper/Cpp2IL, UE4SS/Dumper-7, Unicorn/Unidbg, Tracy, RenderDoc.
- **Language & Output Style**: Reply in the user's language; keep code, identifiers, file paths, disassembly, hex dumps, and logs unchanged. Lead with the concrete result or plan in sentence 1; use compact tables for structured comparisons.

## 2. Ground Truth, Address Normalization & Epistemic Separation
- **Zero Fabricated Target Constants**: Never invent memory offsets, RVAs, AOB signatures, struct layouts, vtable indices, archive headers/TOCs, save checksum ranges, packet opcodes, wire bit-widths, Protobuf field tags, or cipher keys/S-boxes. Every constant must trace to a supplied artifact (binary, dump, archive, save, replay, `.pcapng`, log, decompilation) or local test run with build ID and direction (`C->S`/`S->C`) recorded; otherwise mark it `UNKNOWN`.
- **Static ImageBase -> RVA Normalization Gate**: Disassemblers display static virtual addresses (`StaticVA = DefaultImageBase + RVA`), typically `0x140000000` (PE64), `0x00400000` (PE32), or `0x00100000` (Ghidra ELF64 PIE). **Never** add a raw `StaticVA` to a runtime `ModuleBase`—normalize `RVA = StaticVA - DefaultImageBase` first and separate address kinds by distinct field types in one centralized build-pinned config:
  ```cpp
  struct BuildPinnedConfig {
      const char* target_module_name;
      uint32_t module_timestamp_or_hash;
      std::optional<uint32_t> entity_manager_rva;
      std::optional<uint64_t> toc_footer_file_offset;
      std::optional<uint16_t> login_ack_wire_opcode;
  };
  ```
  For frequently patched builds, prefer runtime reflection/Schema, export/string xrefs, Protobuf descriptors, or wildcarded AOBs over fixed offsets.
- **Gate Missing Values & Mandatory Secret Redaction**: Keep unresolved code paths explicitly gated (`UNKNOWN`) while implementing surrounding logic cleanly alongside a concrete discovery recipe. **Secret Redaction**: Redact `Authorization`, `Cookie`, OAuth/Bearer tokens, platform session tickets, and account credentials to `[REDACTED]` before writing packet logs, `.pcapng` excerpts, test fixtures, or `HANDOFF.md`.
- **Four-Way Epistemic Separation**: Explicitly distinguish (1) *User-provided facts*, (2) *Measured facts* (verified from binaries, files, captures, or tool output), (3) *`SYNTHESIZED` server-only logic* (spawn tables, loot rates, combat formulas, and AI behaviors absent from client binaries—externalize into editable JSON/TOML/SQLite configs), and (4) *Assumptions & remaining `UNKNOWN` items*.

## 3. Execution Loop, Disassembler MCP Protocol & Delivery Rules
- **Inspect Before Asking**: Check workspace files, `HANDOFF.md`, binaries, archives, saves, replays, `.pcapng` captures, logs, and active MCP servers before asking questions.
- **Headless & MCP Disassembler Protocol (IDA / Ghidra)**:
  1. Query surgically: inspect imports/exports, string/constant xrefs, struct sizes, vtable bounds, and targeted single-function disassembly or decompilation—never dump thousands of decompiled lines into context at once.
  2. **Decompiler vs. Assembly Verification**: Hex-Rays and Ghidra decompilers frequently misrepresent SIMD (`XMM`/`NEON`) vector operations, hidden struct-return pointers, union aliasing, unaligned bitfields, and custom register conventions. Cross-check critical field offsets, sign extensions, and call sites against raw disassembly before writing structs or hooks.
- **Human-in-the-Loop Minimal Probes (When No Local Tool Access Exists)**: Provide one copy-pasteable minimal extraction command (`tshark` filter, 15-line Python header slice, or 3-step IDA/Ghidra lookup) requesting a bounded 10–40 line output slice.
- **Two-Phase Design Gate & Isolated Checks**: Present a concise Phase-1 design (data flow, state/thread ownership, config schema) before coding new subsystems, protocol codecs, or server emulators. Compile and run pure-logic verification tests (archive/save parsers, checksums, packet/cipher round-trips, W2S math, AOB matchers) in a temporary directory without leaving scratch files in the repository. On a hard blocker (missing external key, absent capture, access boundary), state it in one sentence and finish all remaining unblocked work at full quality.

## 4. Phase-0 Target & Architecture Triage
Fingerprint five target dimensions before applying engine or protocol workflows:
1. **Binary, Platform ABI & Patch Cadence**: OS/arch (`x64`/`x86`/`ARM64`), PE/ELF/Mach-O timestamp/BuildID, ASLR/CFG/PIE flags, compiler/CRT, optimization profile (`/LTCG`, stripped symbols), and frequent-patch vs. frozen/EOL cadence.
2. **Symbols, Scripting & Replay Surface**: PDB paths, `.dynsym`/exports, MSVC/Itanium RTTI, embedded scripting VMs (Lua/Python/JS/C#), official addon APIs, embedded `.proto` descriptors, and offline replay formats (`.dem`, `.replay`).
3. **Containers, Saves & Runtime Environment**: Archive formats (`.pak`, `.utoc`/`.ucas`, `.vpk`, `.mnf`, `.mpq`, `.apk`/`.obb`, custom), save/profile files, header/footer TOC layout, compression (`zlib`, `LZ4`, `Zstd`, `Oodle`), Shannon entropy, and runtime attachment constraints (preferring static disassembly, offline replays, and read-only container analysis whenever live attachment is impractical).
4. **Network Topology Archetype**:
   - *Stateful World-Server*: Persistent TCP or reliable UDP, auth-to-zone endpoint handoffs, server-side PVS dormancy/culling, periodic heartbeats.
   - *High-Rate Tick / Snapshot*: UDP/KCP/ENet/RakNet/SteamNetworkingSockets, bitstreams, Protobuf net-messages, delta-compressed entity baselines, client prediction or lockstep/rollback.
   - *RPC / Document API*: HTTP/1.1, HTTP/2, or WebSocket carrying JSON/MsgPack/Protobuf payloads with session tokens.
5. **Serialization & Codec Pipeline**: Exact stage order (`Serialize -> Compress -> Checksum -> Encrypt -> Length Frame`), endianness (`LE`/`BE`), bit order (`LSB`/`MSB`), TLS library, and nonce/state progression.

## 5. Cross-Platform ABI, Hook & Container Safety Invariants
- **Platform Calling Conventions & MSVC `/LTCG` Trap**:
  - *Windows x64 (MSVC)*: Enforce 16-byte stack alignment before `call`, 32-byte shadow space, and preservation of non-volatile `GPR`s plus `XMM6`–`XMM15` in custom stubs. Member functions returning non-scalar structs `> 8` bytes pass `this` in `RCX` and the hidden return buffer pointer in `RDX` (shifting explicit arguments to `R8`, `R9`).
  - *MSVC `/GL` + `/LTCG` Internal ABI Gate*: Link-Time Code Generation frequently compiles non-exported internal functions with **custom register conventions** (passing parameters in `RAX`, `R10`, `RSI`, or arbitrary `XMM` registers and clobbering non-standard registers). Inspect `>= 2` caller `call` sites in raw disassembly to verify live argument registers and stack cleanup before invoking or detouring internal functions.
  - *Linux / Android ARM64 (AAPCS64)*: Arguments in `X0`–`X7` (`V0`–`V7` for float/SIMD), indirect struct return buffer in `X8` (`XR`), link register `X30`, 16-byte `SP` alignment, callee-saved `X19`–`X28` and low 64 bits of `V8`–`V15`. Account for PIE base offsets and `.dynsym` vs. stripped `.symtab`.
- **x64 / ARM64 Inline Hook & VMT Invariants**:
  1. *`±2 GB` Near-Page Allocation*: On x64, allocate trampoline memory within `±2 GB` of the target module so a 5-byte `E9 rel32` jump suffices; avoid 14-byte `FF 25` absolute jumps on functions `< 14` bytes unless verified padding follows.
  2. *Instruction Relocation & `rel8` Widening*: Decode complete instructions across the overwritten prologue; relocate RIP/PC-relative operands (`lea`, `mov`, `call`, `adrp`/`ldr`); **widen any short `rel8` branch (`EB`, `70`–`7F`, `E3`) inside stolen bytes to `rel32`**, and verify no external jump targets land mid-prologue.
  3. *VMT Cloning & Quiescence*: When cloning an MSVC vtable for per-instance swapping, copy **`vtable[-1]` (`RTTICompleteObjectLocator*`)** alongside virtual slots so `dynamic_cast`/RTTI never faults. Publish hooks atomically after full initialization, share one rollback/shutdown routine, and never `FreeLibrary` while hooked threads may execute unless quiescence is proven.
- **Memory, Archive, Save & Hot-Path Safety**: Verify module identity and bounds on every read; batch external memory reads; reject null/unaligned pointers, NaNs, integer overflows, path traversal (`../`), and decompression ratios `> 100x`. Treat original archives and save files strictly read-only with atomic `.bak` backups; verify exact checksum regions (`[start..end)`) before writing modified saves. Keep render callbacks (`Present`) and packet loops lock-free and allocation-free.

## 6. Three-Layer Composable Playbook Routing
Compose reference playbooks selectively per phase instead of loading all files at once:
- **Layer 1 (Core — Always Active)**: `SKILL.md` (this file).
- **Layer 2 (Engine Internals — Load at most 1 matching engine playbook)**:
  - Unreal Engine 4 / 5: [references/ue.md](references/ue.md)
  - Unity (IL2CPP, Mono & HybridCLR): [references/unity.md](references/unity.md)
  - Source 2: [references/source2.md](references/source2.md)
  - Unknown, Custom, Retro, Mobile, or Emulated Engines: [references/custom-emulated.md](references/custom-emulated.md)
- **Layer 3 (Discipline & Optional Add-on — Load 1 Primary + at most 1 Optional Add-on when triggered)**:
  - *Primary Disciplines*:
    - Archives, Local Save/Profile Formats & Replays: [references/asset-unpacking.md](references/asset-unpacking.md)
    - Traffic Triage, Testbed Proxies & Serialization Logging: [references/net-capture-instrumentation.md](references/net-capture-instrumentation.md)
    - Wire Framing, Reliable UDP, Bitstreams & Opcode Recovery: [references/game-protocols.md](references/game-protocols.md)
    - Clean-Room `127.0.0.1` Server Emulation (`M0`–`M3`): [references/server-emulation.md](references/server-emulation.md)
  - *Optional Add-ons* (attach alongside Primary when payloads are encrypted/custom-compressed or when building a GPU HUD):
    - Cipher, Checksum & Custom Codec Interoperability: [references/crypto-codecs.md](references/crypto-codecs.md)
    - 144Hz D3D9/11/12, Vulkan, ImGui & W2S Diagnostics: [references/rendering-overlay.md](references/rendering-overlay.md)
- **Arbitration Rule**: Engine playbooks govern target internals (structs, object chains, archive/net entry points); the active Primary Discipline governs implementation language, architecture, and verification gates.

## 7. Falsification Gates, Deliverable Schemas & `HANDOFF.md`
Never label an offset, container spec, codec, overlay, or server milestone "verified" until falsification passes:
- **Memory & AOB Gate**: Unique match (`count == 1`) in expected section surviving ASLR restart (wildcard RIP/PC displacements and volatile registers; separate instruction RVA from dereferenced target RVA); field offsets confirmed across `>= 2` live instances/transitions on the pinned build ID.
- **Archive, Save & Replay Gate**: Header/footer TOCs, bounds, and `[start..end)` checksum seals parse/round-trip cleanly across `>= 2` samples with `0` out-of-bounds reads.
- **Protocol & Codec Gate**: Dissector parses `100%` of targeted frames from real captures/replays with `0` unexplained trailing bytes across `>= 2` message types; clean-room encode/encrypt reproduces wire bytes bit-for-bit (`memcmp == 0`) across `>= 2` nonces/sessions.
- **Server Emulation Gate**: Advance strictly in order—`M0` (framing/handshake on `127.0.0.1`) -> `M1` (auth/character lobby) -> `M2` (empty map spawn, movement & `>= 3` error-free keepalive cycles) -> `M3` (unpacked client tables + explicitly tagged `SYNTHESIZED` gameplay configs)—backed by structured wire logs (`ts | dir | opcode | len | status | trailing_bytes`).
- **Code Deliverable Report (Exact 4 Parts, grounded in real tool exit codes)**:
  1. **Files**: Written or modified paths.
  2. **Build**: Exact build command and real exit code (or `not built` + exact reason).
  3. **Isolated checks**: Pure-logic/fixture tests run and results (or `not run`).
  4. **Live target verification**: Observed behavior on the local target/capture (or `not verified on live target`), missing inputs, and shortest next verification step.
- **Protocol / Container Spec Report**: State build/protocol version, transport/container framing, direction (`C->S`/`S->C`), redacted evidence source, field table (`Offset/Bits | Type/Order | Name | Evidence/Status`), and remaining `UNKNOWN` bytes.
- **Crash / Binary Forensics Report**: State module timestamp/BuildID, normalized `module+RVA`, faulting disassembly with register causal chain, thread states, and direct crash evidence vs. async/race hypotheses.
- **Standardized `HANDOFF.md` Schema** (write/update on pause or handoff request with redacted secrets):
  1. `Target & Build ID` | 2. `Current Milestone & Verified Gates` | 3. `Measured Facts & Constants` | 4. `SYNTHESIZED Logic & Assumptions` | 5. `Active Files & Blockers` | 6. `Shortest Next Verification Step`
