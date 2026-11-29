# Network Capture & Application-Boundary Instrumentation Playbook

Use this playbook when inspecting live, offline-replay, or local testbed traffic, isolating unknown game packets, or logging plaintext buffers before transport encryption across both active online games and legacy/EOL titles. Preface unfamiliar tools or instrumentation steps with 1–2 plain-language sentences on first use in a session.

## 1. Acquisition Strategy Ladder (Least Invasive First)
Select the lowest tier that yields readable payloads; escalate only when the current tier is unavailable or produces opaque encrypted bytes:
1. **Offline Replays / Demos & Passive Wire Capture (Wireshark / tshark / Npcap / tcpdump)**: Zero modification to the target process. For active online games that support local match replays (e.g., Source 2 `.dem`, Unreal `.replay`), inspect replay files first as risk-free protocol ground truth. Otherwise run passive capture to map remote IPs, zone-handoff endpoints, ports, TCP vs. UDP transport, packet sizes, timing cadence, and payload entropy.
2. **Local Diagnostic Proxy (mitmproxy / Fiddler)**: Best for HTTP/HTTPS/HTTP2, REST APIs, launcher patchers, and WebSocket-based mobile/web/card games.
3. **Application-Layer Boundary Instrumentation (Frida / local C++ loader DLL)**: Preferred for proprietary encrypted binary protocols in user-controlled local or offline test environments without active kernel protection. Logs `(plaintext, wire_bytes, callstack)` right before encryption and right after decryption instead of guessing high-entropy ciphertext. **Hard Fallback**: If an active online title runs kernel-level runtime protection, do not attach live socket hooks—stop at Tier 1/2 and switch to static disassembly or offline replay parsing.

## 2. Passive Wire Capture & Traffic Triage
Before dissecting a single byte, isolate the target process cleanly:
- **Process-to-Socket Mapping**: On Windows, use `netstat -ano` or System Informer to bind the game PID to exact local/remote ports and protocol (`TCP` vs. `UDP`); on Linux/Android test devices, use `ss -tunap` or `adb shell` + `tcpdump`. Filter captures immediately by endpoint (`ip.addr == <host> && (tcp.port == <p> || udp.port == <p>)`) and track secondary IP/port handoffs during login-to-world or zone transitions.
- **Shannon Entropy Triage** (measure over payload bytes after stripping IP/TCP/UDP headers):
  - `< 5.5`: Plaintext, ASCII/JSON, or uncompressed binary structs with repeating zeros/headers.
  - `5.5 – 7.5`: Lightly compressed data, dense bitstreams, Protobuf, or weak/repeating-key XOR obfuscation.
  - `> 7.8`: Strong compression (zlib/LZ4/Zstd/Oodle) or stream/block encryption (TLS, AES, ChaCha20, RC4). Escalate to Tier 2, Tier 3 (where permitted), or static analysis immediately.
- **Cadence & Size Fingerprinting**:
  - Fixed small packets repeating every 5–60 seconds -> heartbeat / keepalive.
  - High-frequency small UDP bursts (20–128 Hz) -> tick/input/snapshot sync.
  - Large burst right after login/zone change -> initial world state or entity baseline dump.

## 3. HTTP/S & WebSocket Local Diagnostic Proxy
When Phase-0 shows standard web APIs (launcher, login auth, mobile/turn-based game):
- Configure a local diagnostic proxy (`mitmproxy` or Fiddler) and install the proxy's local test CA into the test machine or emulator trust store.
- For desktop clients that ignore Windows system proxy settings, route the target binary's traffic to the local proxy via TUN mode (`mitmproxy --mode wireguard` / `local`) or Proxifier rules scoped strictly to the target executable.
- If the client enforces strict TLS certificate validation against a bundled CA inside a local diagnostic and test environment, identify the TLS stack first (Schannel, OpenSSL, BoringSSL, UnityWebRequest, Cronet, OkHttp) and apply a reversible local test-environment trust configuration or log plaintext directly at the TLS API boundary (`SSL_write`/`SSL_read`) rather than patching permanent certificates.

## 4. Application-Layer Plaintext Boundary Instrumentation
For encrypted TCP/UDP game protocols in unprotected local or offline test setups, passive captures only show ciphertext. Locate the unencrypted serialization boundary inside the local client process:

1. **Stage A — Socket/TLS Callstack Discovery (Temporary)**:
   Instrument OS socket or TLS entry points matching the target platform:
   - *Windows*: `ws2_32!WSASend`, `ws2_32!WSARecv`, `send`, `recv`, `sendto`, `recvfrom`, `SSL_write`/`SSL_read`, `secur32!EncryptMessage`/`DecryptMessage`.
   - *Linux / Android ARM64*: `libc.so` POSIX `send`/`recv`/`sendto`/`recvfrom`/`sendmsg`/`recvmsg`, `libssl.so` / BoringSSL `SSL_write`/`SSL_read`.
   Do **not** stop at socket hooks if the buffer is already encrypted—capture the **return-address callstack** for 3–5 packets.
2. **Stage B — Walk Up to the Serialization Boundary**:
   Open the caller RVAs in IDA/Ghidra. Walk 2–5 frames upward from the socket/crypto call to locate the engine's own `SendPacket` / `SerializeMessage` / `DispatchPacket` function where the opcode ID and unencrypted struct/bitstream buffer are still intact.
3. **Stage C — Structured Telemetry Logging**:
   Move instrumentation to the plaintext boundary and dump every packet as structured JSONL or framed binary logs:
   ```json
   {"ts_ms": 1732841021450, "build": "1.2.3", "dir": "C->S", "sock": 1024, "caller_rva": "game.exe+0x1A4F20", "len": 28, "hex": "1c000500..."}
   ```
   Always record `build`, `direction`, `caller_rva`, `buffer_length`, and raw hex. Never print formatted strings directly inside high-rate socket hooks—push fixed-size copies to a lock-free ring buffer and flush on a background writer thread so timing-sensitive games do not disconnect.

## 5. Differential Controlled Capture Method
Isolate unknown opcodes and fields rapidly before deep disassembly:
1. **Idle Baseline**: Stand completely still for 30 seconds in a local lobby or game world. Record recurring opcodes (heartbeats, server time sync, ambient world ticks) and add them to an ignore list during analysis.
2. **Single-Action Isolation**: Perform exactly **one** atomic action (e.g., send chat string `"AAAA"`, then `"AAAB"`; take one step north; cast one ability; equip/unequip one known item) and repeat 3 times.
3. **Byte-Level Diff**: Align the resulting frames by opcode/length. Fields that increment monotonically across actions are sequence numbers or timestamps; fields matching your test strings or known coordinates reveal exact wire offsets and endianness.

## 6. Verification Gate
A capture setup is verified only when:
- Every logged packet or replay frame includes direction (`C->S` or `S->C`), length, and pinned client build ID.
- Repeating a controlled single action produces deterministic, reproducible opcode and length patterns across >= 2 trials.
- Logging overhead introduces `0` socket timeouts or client disconnects during a >= 60-second local test session.