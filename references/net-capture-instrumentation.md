# Network Capture, Testbed Proxies & Serialization Logging Playbook

Use this playbook when triaging game network traffic, isolating unknown packet flows, or logging plaintext serialization buffers inside user-controlled local testbeds across client-server, LAN, and legacy/EOL builds. Preface unfamiliar capture or instrumentation steps with 1–2 plain sentences on first use in a session.

## 1. Least-Invasive Acquisition Ladder
Start at the lowest tier that produces readable payloads; escalate after **2 failed verification attempts** at the current tier:
1. **Offline Replays / Demos & Passive Wire Capture (`Wireshark` / `tshark` / `Npcap` / `tcpdump`)**: Zero target modification. Parse `.dem`/`.replay` files first whenever supported; otherwise run passive socket capture to map endpoints, handoff ports, TCP vs. UDP transport, frame cadence, and payload Shannon entropy.
2. **Local Testbed HTTP/WebSocket Proxy (`mitmproxy` / `Fiddler`)**: Suited for HTTP/1.1, HTTP/2, REST, patcher manifests, and WebSocket RPC traffic in local test environments.
3. **Local Testbed Serialization-Boundary Logging (`Frida` / local diagnostic loader)**: Used in user-controlled local/offline testbeds to record `(plaintext_bytes, wire_bytes, caller_rva)` right above encryption/compression rather than guessing opaque ciphertext. When live attachment is impractical or restricted, stay on Tier 1 offline replays, local listen-servers, and static disassembly.

## 2. Passive Traffic Isolation & Entropy Triage
Isolate the target process before inspecting payloads:
- **PID-to-Socket Binding**: Map PIDs to exact local/remote `(IP, port, proto)` tuples via `netstat -ano` or System Informer on Windows (`ss -tunap` / `tcpdump` on Linux/Android test devices). Apply strict capture filters (`ip.addr == <host> && (tcp.port == <p> || udp.port == <p>)`) and watch for secondary IP/port transitions between login and world/match sessions.
- **Payload Shannon Entropy Bands** (after stripping L3/L4 headers):
  - `< 5.5`: Plaintext JSON/XML/ASCII or uncompressed binary structs with zero-padded fields.
  - `5.5 – 7.5`: Dense bitstreams, Protobuf/MsgPack, light LZ compression, or simple XOR masking.
  - `> 7.8`: Strong compression (`zlib`/`LZ4`/`Zstd`/`Oodle`) or encrypted streams (`TLS`, `AES`, `ChaCha20`, `RC4`)—escalate to Tier 2, Tier 3 (in local testbeds), or static binary analysis.
- **Cadence Signatures**:
  - Small fixed-size frames every `5–60 s` -> keepalive / time-sync ping.
  - High-rate small UDP datagrams (`20–128 Hz`) -> client command ticks and delta world snapshots.
  - Large post-handshake burst -> initial world baseline, string tables, or character state dump.

## 3. HTTP/S & WebSocket Local Testbed Proxy
When Phase-0 identifies HTTP/REST or WebSocket transport in a local test environment:
- Route testbed traffic through `mitmproxy` or Fiddler with a user-installed local test CA on the isolated test machine/VM, using process-scoped routing (`mitmproxy --mode local` or per-executable proxy rules) when clients ignore OS proxy env vars.
- If the build uses an embedded TLS library (`Schannel`, `OpenSSL`, `BoringSSL`, `Cronet`, `OkHttp`) rather than the OS certificate store, inspect the plaintext request/response buffers at the serialization or TLS read/write boundary in the local testbed instead of patching binary files on disk.

## 4. Serialization-Boundary Telemetry & Mandatory Secret Redaction
When TCP/UDP payloads are encrypted in a local testbed, locate the engine's unencrypted serialization layer cleanly:
1. **Stage A — Callstack Discovery**: Temporarily observe OS socket or TLS calls (`ws2_32!WSASend`/`WSARecv`/`sendto`/`recvfrom`, `secur32!EncryptMessage`/`DecryptMessage`, or POSIX `send`/`recv` / `SSL_write`/`SSL_read`) solely to capture **3–5 return-address callstacks**.
2. **Stage B — Walk Up to Plaintext Serialization**: Normalize caller addresses (`RVA = StaticVA - DefaultImageBase`) in IDA/Ghidra and walk `2–5` frames upward to the engine's `SendPacket` / `SerializeMessage` / `DispatchPacket` routine where the opcode and unencrypted struct/bitstream are intact (verifying `/LTCG` register conventions on internal functions).
3. **Stage C — Non-Blocking Ring-Buffer Logging**: Copy fixed-size frame records into a lock-free ring buffer and flush on a background writer thread so socket threads never stall or time out:
   ```json
   {"ts_ms": 1732841021450, "build": "1.2.3", "dir": "C->S", "caller_rva": "client.exe+0x1A4F20", "len": 28, "hex": "1c000500..."}
   ```
4. **Mandatory Credential & Session-Ticket Redaction**: Before writing JSONL logs, `.pcapng` slices, test fixtures, or `HANDOFF.md` to disk, scrub `Authorization`, `Cookie`, `Set-Cookie`, OAuth/Bearer tokens, platform session tickets, and account passwords to `"[REDACTED]"`.

## 5. Differential Single-Action Capture & Verification Gate
Isolate unknown opcodes and wire offsets rapidly before full disassembly:
1. **30-Second Idle Baseline**: Stand completely idle in a local lobby/map for `30 s` to catalog background heartbeats and ambient sync opcodes into a filter-out list.
2. **Controlled Single-Action Trials**: Execute **one** atomic action (`3` repetitions: e.g., chat `"AAAA"` then `"AAAB"`, step `+X`, equip one known item ID) and diff frames by opcode and byte offset—monotonic fields reveal sequence/tick counters; controlled inputs pinpoint endianness and field offsets.
- **Verification Gate**: Capture tooling is verified only when (1) every record stamps `direction`, `length`, `caller_rva` (if instrumented), and `build_id` with secrets redacted, (2) single-action trials reproduce deterministic opcode/length deltas across `>= 2` runs, and (3) logging adds `0` disconnects over a `>= 60 s` local session.
