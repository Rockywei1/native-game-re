# Online Game Wire-Protocol Dissection Playbook

Use this playbook to turn raw network captures, offline replay/demo files (`.dem`, `.replay`), plaintext instrumentation logs, or client receive handlers into verified binary protocol specifications, Python/Rust codecs, and Wireshark Lua dissectors across both active online games and legacy/EOL titles. Explain unfamiliar protocol concepts (framing, endianness, bitstreams, delta sync) in 1–2 plain sentences on first use in a session.

## 1. Layer 1: Transport & Framing Dissection (Always First)
Never decode opcodes until framing boundaries are 100% resolved:
- **Offline Replay / Demo Streams (Zero-Risk Shortcut)**: For active online titles supporting local replays (e.g., Source 2 `.dem`, Unreal `.replay`), parse the replay container's frame headers first—replays carry pre-framed message streams and string/send tables without requiring live socket reassembly.
- **TCP Stream Reassembly**: TCP is a byte stream, not a packet boundary. One `recv()` may contain half a game message (fragmentation) or five messages glued together (coalescing). Identify the framing header first:
  - *Length-prefixed*: Check the first 2 or 4 bytes (both LE and BE, plus varint) against total frame length. Explicitly verify whether `length` **includes** or **excludes** the header bytes themselves.
  - *Fixed header*: Typical layout is `[length | opcode | flags/seq | checksum]`. Record exact byte offsets and endianness.
- **Reliable UDP Layer Stripping**: Many action/MOBA/FPS games implement reliability over UDP. Fingerprint and strip the transport header before analyzing game payloads:
  - **KCP**: 24-byte header starting with `conv` (4B), `cmd` (1B: `81` push / `82` ack / `83` wask / `84` wins), `frg` (1B), `wnd` (2B), `ts` (4B), `sn` (4B), `una` (4B), `len` (4B).
  - **RakNet**: Unconnected handshake packets carry the 16-byte offline magic `00ffff00fefefefefdfdfdfd12345678`; connected frames use `0x80–0x8F` data-packet flags + 3-byte LE sequence number.
  - **ENet**: 2-byte or 4-byte peer/flags header followed by command headers (`cmd`, `channelID`, `reliableSequenceNumber`).
  - **Custom Reliable UDP**: Look for 16/32-bit sequence numbers, ACK bitfields (`uint32`), and fragmentation indices at the head of every datagram.

## 2. Layer 2: Compression & Serialization Identification
- **Compression Signatures** (check immediately after framing/decryption):
  - `78 01` / `78 9C` / `78 DA`: zlib (RFC 1950); `1F 8B`: gzip; `28 B5 2F FD`: Zstd; `04 22 4D 18`: LZ4 frame; `8C` / `CC` (first byte): Oodle Kraken/Mermaid/Selkie.
  - Always enforce an upper bound on decompressed size (e.g., reject ratio > 100x or size > 16 MB) to prevent malformed-input memory exhaustion.
- **Byte-Aligned Binary Structs (MMORPG / Classic / LAN)**:
  - Verify endianness (LE vs. BE), string encoding (null-terminated ASCII/UTF-8, 2/4-byte length-prefixed UTF-8/UTF-16LE), IEEE-754 floats vs. fixed-point integers, and array count prefixes (`uint8`/`uint16`/`uint32`).
- **Bitstreams (FPS / MOBA / Source / Unreal)**:
  - Individual fields do not align to 8-bit boundaries. Verify **bit packing order** (`LSB-first` vs. `MSB-first`) by comparing known small integers or boolean flags against raw hex.
  - Watch for variable-bit integers (`ReadUBitVar`), quantized coordinates (`min + (bits / max_val) * range`), and presence bits (`if (reader.read_bit()) field = reader.read_bits(N)`).
- **Protobuf / FlatBuffers / MsgPack**:
  - For Protobuf, check wire types (`tag = (field_num << 3) | wire_type`; `0`=varint, `1`=64-bit, `2`=length-delimited, `5`=32-bit).
  - Before guessing field names via `protoc --decode_raw`, scan the client binary for embedded `FileDescriptorProto` blobs (extractable via `protodump` / `pbtk`) or reflection/RTTI strings—this often recovers exact `.proto` field names verbatim.

## 3. Static Opcode Dispatcher Recovery & Cross-Patch Anchoring
When live captures are incomplete or a server is offline, derive schemas directly from the client binary:
1. Trace the receive loop forward from `recv`/`WSARecv`/`recvfrom`/`recvmsg` or reliable-UDP dequeue to the central packet router.
2. Identify the dispatch pattern: `switch(opcode)` jump table, function-pointer array indexed by opcode, or hash-map/factory registry (`RegisterHandler(opcode, &OnLoginResp)`).
3. For each handler, trace every sequential `ReadUInt8`/`ReadUInt32`/`ReadString`/`ReadBits` call in execution order. Record conditional branches (`if (flags & 0x04) ReadFloat()`)—missing a conditional branch is the #1 cause of parser desynchronization.
4. **Cross-Patch Opcode Stability Rule (Active Online Games)**: Active online titles frequently shift or renumber numeric opcode IDs across patches. Never treat raw numeric IDs as durable anchors—document each handler's stable semantic anchor (debug/log strings, Protobuf descriptor name, RTTI class name, or distinct call-graph signature) alongside the build-pinned numeric opcode.

## 4. Stateful Lifecycle & Delta-Compressed Snapshots
Model protocols as finite state machines, never as isolated stateless packets:
- Map mandatory phase transitions: `Connect -> Version/Crypto Handshake -> Auth/Token -> Shard/Zone Transfer -> World Enter -> Heartbeat Loop`.
- **Delta Snapshots**: If world updates only transmit changed fields (common in Source, UE, and modern MMOs), maintain a per-entity baseline dictionary in the parser. Never attempt to decode frame `N` without applying baseline/delta frames `0..N-1` first.

## 5. Deliverable Standards (Parsers & Dissectors)
- **Defensive Bounds**: Every reader helper must check `offset + size <= len(buf)` before reading and raise a structured `TruncatedFrameError` (never crash silently or read garbage).
- **Trailing-Byte Accounting**: Every decoded message must explicitly report `unread_trailing_bytes`. A schema is **not** complete while unexplained trailing bytes remain.
- **Wireshark Lua Dissector**: Register cleanly on `DissectorTable.get("tcp.port")` or `udp.port`, handle TCP reassembly via `pinfo.desegment_len`, and display `UNKNOWN` trailing slices explicitly in the dissection tree so visual inspection catches drift immediately.

## 6. Verification Gates
Never mark a packet schema or dissector "verified" until it passes all three checks:
1. **Capture / Replay Coverage Gate**: Decodes 100% of targeted frames from a real `.pcapng`, `.dem`/`.replay`, or instrumentation log with `0` unexplained trailing bytes across >= 2 distinct message types.
2. **Round-Trip Identity Gate**: `encode(decode(raw_bytes)) == raw_bytes` (bit-for-bit `memcmp == 0`) on captured fixture frames before wiring the schema into any client or server emulator.
3. **Build & Protocol Version Pinning**: Every verified schema file records the exact target build ID / protocol version and semantic handler anchors.