# Clean-Room Server Emulation Playbook (Localhost, Offline & EOL Revival)

Use this playbook when constructing a standalone localhost/offline server (`127.0.0.1`) for local development/testing builds or reviving shut-down end-of-life (EOL) titles. All server engineering follows clean-room protocol interoperability: wire formats come from archived captures, offline replays, or the local client binary's packet handlers, while server-only gameplay rules are written independently and tagged `SYNTHESIZED`.

## 1. Phase-0 Topology & Dual-Track Protocol Acquisition
Classify the client's service topology and available protocol evidence before writing server code:
- **Multi-Service Split**: Client-server titles typically separate **Auth / Directory Services** (version handshake, login session, realm/shard list) from **World / Zone / Instance Services** (entity state, movement, gameplay ticks). Confirm every IP/port handoff across login and map transitions.
- **Dual-Track Protocol Acquisition**:
  - *Track A — Archived Baseline Captures or Local Listen-Server*: Use build-matched `.pcapng` traces, `.dem`/`.replay` recordings, or local listen-server (`127.0.0.1`) sessions covering handshake, lobby, map entry, atomic actions, and `>= 3` keepalive cycles (scrubbing any real user tokens/credentials to `[REDACTED]`).
  - *Track B — Client Binary Static Recovery (EOL / Shut-Down Servers)*: Derive `S->C` wire schemas directly from the client's receive dispatcher (Section 3) paired with read-only unpacked client data tables (`references/asset-unpacking.md`).

## 2. Reversible `127.0.0.1` Testbed Routing (Non-Destructive)
Direct client auth and world/zone endpoints to `127.0.0.1` without modifying original installation binaries on disk:
1. **Engine Configs & Launch Flags**: Check `.ini`, `.cfg`, `.json`, `.xml`, environment variables, registry keys, and CLI flags (`-host`, `-server`, `-ip`, `-port`, `-dev`) first.
2. **Loopback & Local Name Resolution**: When the client resolves domain names, map test hostnames to `127.0.0.1` in an isolated test environment / loopback interface and bind listeners on the exact expected ports.
3. **User-Controlled Testbed Trust Configuration**: When handshake endpoints use TLS or custom session keys in an isolated local testbed, configure testbed CA trust / developer launch parameters or pair with local testbed codec configuration (`references/crypto-codecs.md`) while keeping original disk executables untouched.

## 3. Static `S->C` Packet Recovery from Client Handlers
When no server or packet capture exists, the **client binary is the ground-truth specification** for every `S->C` message:
1. Trace socket receive calls (`recv`/`WSARecv`/`recvfrom` or reliable-UDP dequeue) forward into the central packet dispatcher (`switch(opcode)`, handler array, or registration table; normalize `RVA = StaticVA - DefaultImageBase` and check `/LTCG` internal register conventions).
2. Read each handler (`OnAuthResult`, `OnRealmList`, `OnEnterWorld`, `OnSpawnEntity`) in execution order: every client `ReadUInt32`/`ReadString`/`ReadBits` defines the exact field the `127.0.0.1` server must write.
3. **Audit Silent-Drop Preconditions**: Clients rarely display descriptive popup errors on malformed `S->C` frames—they fail an early guard (`if (len < 0x18 || proto_ver != expected || state != WAITING_WORLD) Disconnect();`) and hang on loading screens. Record every length, version, state-machine, and checksum guard inside each handler.

## 4. Mandatory Four-Stage Milestone Ladder (`M0` -> `M3`)
Verify each stage completely before writing code for the next stage:
- **M0 — Connectivity, Framing & Handshake**: Bind `127.0.0.1` listener(s), log the raw hex of the initial `C->S` frame, and satisfy outer length framing, version negotiation, compression, and session handshake until the socket stays open cleanly.
- **M1 — Auth, Directory & Character Lobby**: Persist local test accounts/characters in SQLite or JSON; return world/zone endpoint descriptors pointing to `127.0.0.1:<world_port>` (verifying network vs. host byte order on IPv4 and `uint16` port fields); pass character selection into the map loading screen with zero client error dialogs.
- **M2 — Empty World Spawn, Movement & Keepalive**: Send the minimal `S->C` sequence required to finish map load and spawn the local player entity at valid coordinates; acknowledge movement updates and answer ping/heartbeat frames with monotonic server timestamps. **Exit Gate**: Player moves freely in the empty map and survives `>= 3` keepalive cycles with `0` disconnects or crashes.
- **M3 — Data-Driven World & `SYNTHESIZED` Gameplay**: Seed static IDs (maps, items, abilities, models, localization) from unpacked client archives (`references/asset-unpacking.md`) marked as **measured client data**; implement server-only systems (spawns, loot tables, damage formulas, cooldowns, AI, quests) in external JSON/TOML/SQLite configs explicitly marked `SYNTHESIZED`.

## 5. Modular Architecture, Wire Telemetry & Verification Gate
Use a clean async stack (`Python asyncio`, `C# .NET`, `Go`, `Rust`, or `C++17` with `/std:c++17` + `Asio`) split into four decoupled layers: `transport/` (framing, compression, cipher codec), `protocol/` (build-pinned opcode enums + typed `C->S`/`S->C` serializers with round-trip unit tests), `handlers/` (`UNAUTH -> LOBBY -> LOADING -> IN_WORLD` state machine), and `world/` (fixed-rate tick loop + `SYNTHESIZED` data loaders).

- **Mandatory Wire Telemetry**: Emit structured frame logs (`timestamp | session | dir | opcode_hex | name | len | parse_status | trailing_bytes`) with credentials redacted, printing `UNHANDLED OPCODE 0xXXXX` + full hex on unknown frames so any client stall maps immediately to the last exchanged packet.
- **Verification Gate**: Always report (1) exact client build ID / timestamp tested, (2) highest verified milestone (`M0`–`M3`) backed by local run logs, (3) keepalive stability (`>= 3` cycles with `0` fatal client errors), and (4) a clear table separating **measured wire schemas** from **`SYNTHESIZED` gameplay rules**.
