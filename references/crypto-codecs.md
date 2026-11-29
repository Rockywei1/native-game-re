# Cipher, Signing & Codec Interoperability Recovery Playbook

Use this playbook when network traffic, offline replays, saved files, or local game archives are encrypted, obfuscated, signed, or encoded with custom binary codecs across both active online games and legacy/EOL titles. Operate strictly within technical interoperability, format analysis, and local diagnostic boundaries. Preface unfamiliar cryptographic terms (S-box, IV/nonce, key schedule, stream state) with 1–2 plain-language sentences on first use in a session.

## 1. Constant & Primitive Fingerprinting (Standard First)
Before reverse engineering math line-by-line, scan the binary (via IDA FindCrypt / Ghidra scripts / signature search) for standard algorithmic constants and hardware crypto instructions:
- **Block & Stream Ciphers**:
  - **AES**: Forward S-box `63 7C 77 7B F2 6B 6F C5`, inverse S-box `52 09 6A D5`, x86 hardware instructions (`AESENC`/`AESDEC` via `AES-NI`), or ARM64/ARMv8 Crypto Extension instructions (`AESE`, `AESD`, `AESMC`, `AESIMC`).
  - **ChaCha20 / Salsa20**: ASCII constant `"expand 32-byte k"` (`65 78 70 61 6E 64 20 33 32 2D 62 79 74 65 20 6B`).
  - **TEA / XTEA / XXTEA**: Delta constant `0x9E3779B9` (or `0x61C88647` / `0xC6EF3720`).
  - **RC4**: Loop initializing a 256-byte array `S[i] = i`, followed by a KSA swap loop `j = (j + S[i] + key[i % len]) & 0xFF` and PRGA XOR loop.
  - **Blowfish**: Initial P-array / S-boxes derived from hex digits of Pi (`0x243F6A88`, `0x85A308D3`).
- **Hashes & Checksums**:
  - **MD5**: `0x67452301`, `0xEFCDAB89`, `0x98BADCFE`, `0x10325476`.
  - **SHA-256**: Initial `H0..H7` (`0x6A09E667`, `0xBB67AE85`, ...), `K[0] = 0x428A2F98`, or ARM64 `SHA256H`/`SHA256H2`/`SHA256SU0`/`SHA256SU1` instructions.
  - **CRC32 / Adler32 / Murmur / FNV-1a**: Polynomial `0xEDB88320` (IEEE) / `0x82F63B78` (Castagnoli); FNV offset basis `0x811C9DC5` + prime `0x01000193`.

## 2. Auditing for Custom Modifications (Never Assume Standard)
Game engines frequently customize standard primitives for payload compactness, performance, or proprietary framing. Even when a known constant appears, audit every one of these five points in disassembly before implementing:
1. **Modified Tables or Constants**: Altered AES S-boxes, swapped TEA delta constants, non-standard CRC initial seed or final XOR mask.
2. **Round Count & Operation Order**: Fewer/more rounds (e.g., 8-round TEA or 12-round ChaCha), swapped shift/XOR order, or extra pre/post XOR whitening passes.
3. **Endianness & Block Mode**: Little-endian vs. big-endian word packing; ECB vs. CBC vs. CTR vs. CFB vs. GCM; custom padding instead of PKCS#7.
4. **Key Derivation & Session State**: Distinguish static embedded keys from handshake-derived session keys (Diffie-Hellman, ECDH, RSA-wrapped AES key, or password/salt KDF).
5. **Stream-Cipher Synchronization**: Stateful ciphers (RC4, persistent CTR/CBC chains) mutate internal state on every byte encrypted/decrypted. Document whether send (`C->S`) and receive (`S->C`) use **separate cipher instances** and whether each packet resets or advances the keystream—dropping or re-ordering one frame will corrupt all subsequent frames if stateful.

## 3. Custom Codecs & Lightweight Game Compression
Not all unreadable payloads are encrypted; check for custom non-cryptographic transforms:
- **Varints & Bit Packing**: LEB128 unsigned varints, ZigZag signed encoding (`(n << 1) ^ (n >> 31)`), and bit-packed delta streams.
- **Custom LZ / RLE Variants**: Look for tight sliding-window loops reading flag bytes/bits that switch between literal byte copies and `(distance, length)` back-references into an output ring buffer.
- **Payload Wrapping Order**: Explicitly record exact pipeline order on both directions (e.g., `Serialize -> Compress -> Compute Checksum -> Encrypt -> Prepend Plaintext Length Header`). Reversing Compress vs. Encrypt produces total failure.

## 4. Implementation Strategy: Pure-Code vs. Local Emulation Harness
Explicitly evaluate and state which path gives the best reliability-to-maintenance ratio:

| Strategy | When to Choose | Tradeoffs |
| :--- | :--- | :--- |
| **Clean-Room Pure-Code ("Pure-Calc")** | Standard or lightly modified cipher/codec; clear disassembly; needed for standalone cross-platform servers or high-throughput tools | Zero external binary dependency, fastest execution, portable to Python/Rust/C#; higher upfront reverse-engineering effort if heavily obfuscated |
| **Local Emulation / RPC Harness** (Unicorn, Unidbg, Frida RPC) | Heavily virtualized/obfuscated routine (OLLVM/VM) or rapid prototyping where validating protocol flow matters before full deobfuscation | Fast time-to-working prototype without decompiling thousands of flattened blocks; slower throughput and tied to the original binary build |

## 5. Verification Gate
Never label a recovered cipher, hash, signature, or codec "verified" until it passes all three falsification checks:
1. **Bit-Exact Round-Trip (`memcmp == 0`)**: Running the clean-room encoder/encryptor on a real captured plaintext + known key/nonce reproduces the exact captured wire/file bytes bit-for-bit, and decoding reproduces the exact plaintext.
2. **Multi-Sample Generalization**: Verified across >= 2 distinct packets, nonces, or sessions (confirming no hardcoded single-session artifact leaked into the implementation).
3. **Build-Pinned Parameter Record**: Recovered keys, custom S-boxes, cipher modes, and wrapping pipeline order are stamped with the exact target build ID / patch version so active online game updates immediately flag stale parameters for re-verification.