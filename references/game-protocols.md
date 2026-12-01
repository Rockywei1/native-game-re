# Game Wire-Protocol Dissection Playbook

Use this playbook to turn `.pcapng` captures, offline replay/demo files (`.dem`, `.replay`), local testbed serialization logs, or client packet handlers into verified binary protocol specs, Python/Rust codecs, and Wireshark Lua dissectors across client-server, LAN, and legacy/EOL builds. Preface unfamiliar protocol concepts (stream framing, reliable UDP headers, bitstreams, delta baselines) with 1–2 plain sentences on first use in a session.

## 1. Layer 1: Transport & Framing Boundaries (Resolve First)
Never guess opcodes before frame boundaries are 100% deterministic:
- **Offline Replay / Demo Shortcut**: When the engine supports local replays (`.dem`, `.replay`), inspect replay frame headers first—replays preserve pre-framed net-messages, string tables, and entity schemas without TCP fragmentation noise.
- **TCP Byte-Stream Reassembly**: One `recv()` call may deliver half a message (fragmentation) or multiple concatenated messages (coalescing). Resolve the outer frame header first:
  - *Length-prefixed*: Test 2-byte/4-byte `LE` and `BE` integers plus varints against payload length; verify explicitly whether `length` **includes** or **excludes** the header bytes themselves.
  - *Fixed header*: Common layout `[length | opcode | flags_or_seq | checksum]`—record exact byte offsets and endianness.
- **Reliable-UDP Transport Header Stripping**: Action, shooter, and strategy engines often layer reliability atop UDP. Strip the transport header before parsing game messages:
  - **KCP**: 24-byte LE header: `conv` (4B), `cmd` (1B: `0x51`/81 push, `0x52`/82 ack, `0x53`/83 wask, `0x54`/84 wins), `frg` (1B), `wnd` (2B), `ts` (4B), `sn` (4B), `una` (4B), `len` (4B).
  - **RakNet**: Unconnected probes carry 16-byte magic `00ffff00fefefefefdfdfdfd12345678`; connected datagrams use `0x80`–`0x8F` flags + 3-byte `uint24_le` sequence number + reliability encapsulation headers.
  - **ENet**: Peer/flag header (2B/4B) followed by command blocks (`command`, `channelID`, `reliableSequenceNumber`).
  - **Custom Reliable UDP**: Identify leading 16/32-bit sequence counters, ACK bitmasks, and fragment `(index, total)` fields across consecutive datagrams.

## 2. Layer 2: Compression & Payload Serialization
- **Payload Compression**: Check magic bytes right after framing/decryption—`78 01`/`78 9C`/`78 DA` (`zlib`), `1F 8B` (`gzip`), `28 B5 2F FD` (`Zstd`), `04 22 4D 18` (`LZ4`), `8C`/`CC` (`Oodle`). Enforce a hard decompression ceiling (e.g., ratio `<= 100x` and output `<= 16 MB`).
- **Byte-Aligned Binary Structs**: Confirm endianness (`LE`/`BE`), string representation (`NUL`-terminated UTF-8, `uint16`/`uint32` length-prefixed UTF-8 or UTF-16LE), IEEE-754 floats vs. fixed-point integers, and array count prefixes before element loops.
- **Bitstreams (Unaligned Sub-Byte Packing)**:
  - Confirm **bit order** (`LSB-first` vs. `MSB-first`) on known booleans or small enums before decoding multi-field records.
  - Account for variable-bit integers (`ReadUBitVar`), quantized coordinates (`min + (raw / max_int) * span`), and optional presence bits (`if (read_bit()) val = read_bits(k)`).
- **Protobuf / FlatBuffers / MsgPack**:
  - Protobuf tags pack `(field_number << 3) | wire_type` (`0`=varint, `1`=64-bit, `2`=length-delimited, `5`=32-bit).
  - Scan client binaries for embedded `FileDescriptorProto` blobs (`protodump` / `pbtk`) or RTTI class names before resorting to blind `protoc --decode_raw` field numbering.

## 3. Static Opcode Dispatcher Recovery & Cross-Patch Anchors
When captures are partial or servers are shut down, recover wire schemas from the client binary:
1. Trace socket/transport dequeue buffers forward into the central packet router (`switch(opcode)` jump table, function-pointer table, or `RegisterHandler(opcode, fn)` map; normalize `RVA = StaticVA - DefaultImageBase`).
2. Follow every sequential `ReadUInt8`/`ReadUInt32`/`ReadString`/`ReadBits` call inside each handler—**document every `if/else` or loop branch** (`if (flags & 0x04) ReadFloat()`), as skipped conditional reads cause immediate stream desynchronization.
3. **Cross-Patch Anchor Rule (Frequently Updated Builds)**: Frequent game updates renumber numeric opcodes. Always pair each build-pinned numeric opcode with a durable semantic anchor (log/debug string xref, embedded Protobuf message name, RTTI symbol, or unique handler call-graph fingerprint).

## 4. Stateful Session FSM & Delta Snapshots
- Model sessions as explicit state machines (`Connect -> Handshake -> Auth -> Endpoint/Zone Handoff -> World Sync -> Keepalive`), never stateless isolated packets.
- **Delta Baselines**: When world ticks transmit only changed properties against prior entity baselines, maintain a per-entity state table in the dissector—decoding delta frame `N` requires applying frames `0 .. N-1` in order.

## 5. Parser Standards & Verification Gates
- **Bounds & Trailing-Byte Accounting**: Every reader must check `offset + needed <= len(buf)` (raising `TruncatedFrameError` on short reads) and record exact `unread_trailing_bytes`. A message schema remains incomplete until `unread_trailing_bytes == 0`.
- **Wireshark Lua Dissectors**: Register on `DissectorTable.get("tcp.port")` / `"udp.port"`, reassemble split TCP PDUs via `pinfo.desegment_len` / `pinfo.desegment_offset`, redact auth tokens in exported text summaries, and render any `UNKNOWN` trailing bytes explicitly in the packet tree.
- **Verification Gate**: Mark a protocol schema "verified" only when (1) it decodes `100%` of targeted frames from real captures/replays with `0` unexplained trailing bytes across `>= 2` message types, (2) `encode(decode(raw)) == raw` (`memcmp == 0`) holds on fixture frames, and (3) build ID and semantic anchors are recorded.
