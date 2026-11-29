# Clean-Room Server Emulation Playbook (Offline, Local & EOL Game Revival)

Use this playbook when rebuilding a standalone local/offline server (`127.0.0.1`)—either for a local/frozen build of an active online game or for reviving a shut-down end-of-life (EOL) title. All server reconstruction follows clean-room protocol interoperability: wire formats are derived from local captures or the user's client binary, while server-only gameplay logic is authored independently and explicitly marked `SYNTHESIZED`.

## 1. Phase-0 Feasibility & Dual-Track Protocol Acquisition
Before writing server code, inspect the client to classify its network topology and available evidence:
- **Multi-Server Split**: Most MMORPGs and online games split traffic into at least two services: an **Auth / Login Server** (account check, patch version, realm/lobby list) and one or more **World / Zone / Match Servers** (actual gameplay). Verify whether the client switches IP/port after login or on zone transitions.
- **Dual-Track Protocol Acquisition**:
  - *Track A — Active Server or Local Listen-Server Available*: Record complete, build-pinned baseline captures (login, lobby, zone enter, single controlled actions, and >= 3 heartbeat cycles) while a real server or local listen-server is reachable; archive `.pcapng`/plaintext logs alongside the exact client build ID.
  - *Track B — Client Binary Only (EOL / Shut-Down Server)*: Proceed directly to Section 3 static `S->C` recovery from the client's receive handlers, supplemented by unpacked client archives (`references/asset-unpacking.md`) and any historical community captures.

## 2. Reversible Local Endpoint Redirection (Non-Destructive First)
Point the client—including any secondary zone/world handoff endpoints—to `127.0.0.1` using the least invasive reversible method available:
1. **Configuration / CLI Arguments**: Inspect `.ini`, `.cfg`, `.json`, `.xml`, registry keys, or launcher command-line flags (`-host`, `-server`, `-ip`) first.
2. **Local Hosts & Loopback Binding**: If the client connects to a domain name (e.g., `login.game.example`), map it to `127.0.0.1` via the local `hosts` file and listen on the exact expected port.
3. **Minimal Reversible Loader Proxy DLL**: If the IP, port, TLS trust anchor, or server public key is hardcoded inside the binary, prefer a small proxy DLL (e.g., `version.dll` / `dinput8.dll`) that redirects `connect`/`getaddrinfo` to `127.0.0.1` and swaps the test public key in memory at startup—keep the original executable untouched on disk.

## 3. Static `S->C` Packet Recovery (When No Official Server or Capture Exists)
When no live server or historical capture is available, treat the **client binary as the authoritative specification** for what the local server must send:
1. Locate the client's network receive path (`recv`/`WSARecv`/socket wrapper) and trace it forward into the central packet dispatcher (`switch(opcode)`, jump table, or handler map).
2. Reverse the **client's receive handlers** (`OnLoginResult`, `OnRealmList`, `OnEnterWorld`, `OnSpawnEntity`) rather than guessing from memory. Every `ReadInt`/`ReadString`/`ReadBits` in the client defines the exact field the local server must serialize in `S->C` responses.
3. **Hunt for Silent-Drop Guards**: Clients rarely show helpful error dialogs when a malformed server packet arrives; they usually fail a validation check (`if (pkt.len < 0x18 || pkt.version != 0x0706) return false;`) and freeze or close the socket silently. Document every length, version, checksum, and state precondition inside each client handler.

## 4. Mandatory Four-Stage Milestone Ladder (Never Skip Ahead)
Build and verify the server emulator strictly in order. Never write combat, quests, or AI before `M2` is rock-solid:

- **M0 — Connectivity, Framing & Handshake**:
  - Bind local listener(s) on `127.0.0.1` and log raw hex of the very first `C->S` frame.
  - Match framing header, version check, compression, and handshake/session-key exchange until the socket stays open cleanly.
- **M1 — Authentication, Realm List & Character/Hero Lobby**:
  - Back accounts and characters with a simple local SQLite database or JSON store.
  - Return realm/world/match server descriptors pointing back to `127.0.0.1:<world_port>` (watch out for byte-order traps on IPv4 addresses and ports).
  - Verify login, character/hero listing, creation/selection, and entering the loading screen with zero client error popups.
- **M2 — Empty World Entry, Movement & Keepalive**:
  - Send the minimal packet sequence required to finish the loading screen, load one target map/zone, and spawn the player's own entity at a valid coordinate.
  - Echo or acknowledge player movement packets and respond to heartbeat/ping frames with a monotonic server tick/timestamp.
  - **Exit Gate**: Player can move around the empty map and survive >= 3 full heartbeat cycles with `0` disconnects or client crashes.
- **M3 — Data-Driven World & `SYNTHESIZED` Gameplay**:
  - Seed static IDs (map IDs, item IDs, skill IDs, NPC/hero display models, localization strings) from unpacked client archives (`references/asset-unpacking.md`)—mark these as **measured client data**.
  - Author missing server-only systems (monster spawns, loot tables, damage formulas, cooldown rules, NPC AI, quest triggers) in external editable JSON/TOML/SQLite configs—explicitly tag all such files and logic as `SYNTHESIZED` so they are never confused with recovered official server truth.

## 5. Server Architecture & Wire-Level Diagnostics
Choose a clean async stack matching project needs (`Python asyncio`, `C# .NET`, `Go`, `Rust`, or `C++17` with Standalone/Boost.Asio when extending C++ open-source cores or reusing native codecs—pin build configs to `/std:c++17` or `CMAKE_CXX_STANDARD 17` and avoid C++20 coroutines/modules unless required by an upstream repo) and enforce strict layer separation:
- `transport/`: TCP/UDP listener, framing reassembly, compression, and cipher codec.
- `protocol/`: Centralized build-pinned opcode enum and strictly typed `C->S` / `S->C` packet codecs (shared with unit tests).
- `handlers/`: Session state machine (`UNAUTH -> LOBBY -> LOADING -> IN_WORLD`) enforcing valid transitions.
- `world/`: Fixed-rate simulation tick loop + externalized `SYNTHESIZED` data loaders.

**Mandatory Wire Telemetry**: Every emulator run must emit a structured packet log (`timestamp | session_id | dir | opcode_hex | opcode_name | len | parse_status | trailing_bytes`). Whenever an unhandled or unknown opcode arrives, dump its full hex payload and print a clear `UNHANDLED OPCODE 0xXXXX` line. When the client freezes or disconnects, correlate the **last exchanged packet in this log** directly with the client's disassembly handler—never guess blindly.

## 6. Verification Gate & Milestone Reporting
When reporting emulator progress, always state:
1. Exact client build ID / executable timestamp tested.
2. Highest verified milestone (`M0`, `M1`, `M2`, or `M3`) supported by real local run logs.
3. Heartbeat/keepalive stability result (`>= 3` cycles with `0` fatal client errors).
4. Explicit boundary table separating **measured wire protocol rules** from **`SYNTHESIZED` gameplay configs**.