# Cipher, Checksum & Custom Codec Interoperability Playbook

Use this playbook when network frames, offline replays, local save containers, or disk archives use encryption, integrity hashes, or proprietary binary compression across standalone, client-server, and legacy/EOL builds. Preface unfamiliar cryptographic or coding terms (S-box, IV/nonce, key schedule, ring-buffer back-reference) with 1–2 plain sentences on first use in a session.

## 1. Constant & Instruction Fingerprinting (Standard Primitives First)
Before reversing arithmetic line-by-line, scan the binary (IDA FindCrypt, Ghidra scripts, or byte signatures) for standard constants and hardware crypto opcodes:
- **Block & Stream Ciphers**:
  - **AES**: Forward S-box `63 7C 77 7B F2 6B 6F C5`, inverse S-box `52 09 6A D5`, x86 `AES-NI` (`AESENC`, `AESENCLAST`, `AESDEC`), or ARM64 Crypto Extensions (`AESE`, `AESD`, `AESMC`, `AESIMC`).
  - **ChaCha20 / Salsa20**: 16-byte sigma string `"expand 32-byte k"` (`65 78 70 61 6E 64 20 33 32 2D 62 79 74 65 20 6B`).
  - **TEA / XTEA / XXTEA**: Golden-ratio delta `0x9E3779B9` (or negated `0x61C88647`, 32-round sum `0xC6EF3720`).
  - **RC4**: 256-byte identity fill `S[i] = i`, KSA swap `j = (j + S[i] + key[i % len]) & 0xFF`, and PRGA stream XOR.
  - **Blowfish**: Initial P-array / S-boxes seeded from hex digits of Pi (`0x243F6A88`, `0x85A308D3`).
- **Hashes & Integrity Checksums**:
  - **MD5**: Initial state `0x67452301`, `0xEFCDAB89`, `0x98BADCFE`, `0x10325476`.
  - **SHA-256**: Initial `H0..H7` (`0x6A09E667`, `0xBB67AE85`, ...), `K[0] = 0x428A2F98`, or ARM64 `SHA256H`/`SHA256H2`/`SHA256SU0`/`SHA256SU1`.
  - **CRC32 / Murmur / FNV-1a**: CRC polynomials `0xEDB88320` (IEEE reflected) and `0x82F63B78` (Castagnoli); 32-bit FNV-1a offset basis `0x811C9DC5` with prime `0x01000193`.

## 2. Five-Point Audit for Engine Customizations (Never Assume Stock)
Game runtimes routinely tweak textbook primitives for speed or custom framing. Even after matching a known constant, verify all five dimensions in raw disassembly (cross-checking SIMD instructions that decompilers often mangle):
1. **Permuted Tables or Seeds**: Custom S-boxes, altered TEA deltas, or non-standard CRC initial seed / final XOR-out masks.
2. **Round Counts & Whitening**: Reduced rounds (e.g., 8-round TEA, 8/12-round ChaCha), swapped shift/XOR order, or extra pre/post XOR key-whitening passes.
3. **Word Endianness & Block Mode**: Little-endian vs. big-endian 32-bit lane packing; `ECB` vs. `CBC` vs. `CTR` vs. `CFB` vs. `GCM`; zero-padding or custom length-padding in place of PKCS#7.
4. **Key Schedule & Session Derivation**: Separate static embedded keys from handshake-derived session keys (ephemeral Diffie-Hellman / X25519 / ECDH, RSA key transport, or KDF over handshake nonces).
5. **Stateful Keystream Continuity**: Stateful ciphers (`RC4`, chained `CBC`/`CTR`, rolling XOR states) mutate state on every processed byte. Confirm whether `C->S` and `S->C` maintain **independent cipher state instances** and whether state resets per frame or persists across the entire connection—missing one packet desynchronizes all later stateful frames.

## 3. Custom Non-Cryptographic Codecs & Wrapping Order
High-entropy or unreadable bytes are often custom compression rather than encryption:
- **Varints & ZigZag Bit-Packing**: Unsigned LEB128 varints, signed ZigZag mapping (`(n << 1) ^ (n >> 31)`), and quantized float bitfields.
- **Custom LZ / RLE Loops**: Tight loops reading control flag bits/bytes that branch between literal byte copies and `(lookback_distance, copy_length)` ring-buffer copies.
- **Pipeline Ordering**: Document the exact stage sequence per direction (e.g., `Serialize -> Compress -> Compute Checksum -> Encrypt -> Prepend Plaintext Length`). Swapping `Compress` and `Encrypt` invalidates every downstream check.

## 4. Clean-Room Pure-Code vs. Local Binary Emulation
Select and justify the implementation path with the best accuracy-to-maintenance balance:

| Strategy | Best Fit | Tradeoffs |
| :--- | :--- | :--- |
| **Clean-Room Pure-Code** | Standard or lightly modified cipher/LZ/checksum with readable disassembly; standalone cross-platform tools or `127.0.0.1` servers | Zero target-binary dependency, fast execution in Python/Rust/C#/C++17, portable across OSes; higher upfront RE time if heavily obfuscated |
| **Local Emulation Harness** (`Unicorn`, `Unidbg`, `Frida` RPC) | Heavily flattened/virtualized codec functions or rapid protocol verification before full deobfuscation | Rapid validation of end-to-end framing without manually lifting thousands of obfuscated blocks; lower throughput and pinned to a specific binary build |

## 5. Verification Gate
Mark a recovered cipher, checksum, or codec "verified" only when all three checks pass:
1. **Bit-Exact Round-Trip (`memcmp == 0`)**: Clean-room encoding/encrypting a captured plaintext with the known key/nonce reproduces the exact wire or container bytes bit-for-bit, and decoding reproduces the exact plaintext.
2. **Multi-Sample Generalization**: Passes across `>= 2` distinct packets, nonces, or container entries so single-frame constants cannot mask state-advancement bugs.
3. **Build-Pinned Parameter Record**: Keys (excluding live user credentials, which must be redacted), custom tables, modes, and pipeline stage order are recorded alongside the exact target build ID.
