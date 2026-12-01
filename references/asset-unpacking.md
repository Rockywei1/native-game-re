# Disk Archives, Save/Profile Formats & Replay Unpacking Playbook

Use this playbook when extracting game data tables, localization strings, scripts, map assets, save/profile records, or match telemetry from local disk containers, mobile packages, or offline replay files—or when seeding static ID tables for localhost server emulation (`M3`). Preface unfamiliar container concepts (magic bytes, footer TOC, filename hashes, checksum seals) with 1–2 plain sentences on first use in a session.

## 1. Read-Only Safety & Community-Tool-First Rule
- **Strict Read-Only & Backup Discipline**: Never modify, truncate, or repack original game archives or user save files in place. Work on isolated copies and write atomic `.bak` backups before testing any repacked container or save file.
- **Reuse Proven Unpackers First**: Check whether the container matches an established engine, mobile, or replay format with mature open-source tooling before writing custom parsers:
  - **Unreal Engine (`.pak` / `.utoc` / `.ucas`)**: `FModel` (supplying a build-matched `.usmap` when unversioned properties are active), `repak`, `UnrealPak`.
  - **Unity (`.assets` / `.bundle` / `global-metadata.dat`)**: `AssetStudio`, `UABEA`, `UnityPy`.
  - **Source / Source 2 (`.vpk`)**: `ValveResourceFormat` (Source 2 Viewer / CLI `Decompiler`), `GCFScape`.
  - **Android Packages (`.apk` / `.xapk` / `.obb`)**: Standard `unzip` / 7-Zip, `apktool`, `jadx` (DEX/manifest inspection), then route inner engine bundles (`assets/bin/Data/`, `lib/<abi>/`) to the matching engine unpacker.
  - **Offline Replays & Demos (`.dem` / `.replay`)**: Source 2 demo parsers (`ValveResourceFormat`, `manta`, `clarity`) and Unreal `.replay` readers for read-only extraction of string tables, send-table schemas, and entity baselines.
  - **Proprietary & Classic Containers**: `BAE` (`.ba2`/`.bsa`), `EsoExtractData` (`.mnf`/`.dat`), `CascView` / MPQ editors (`.mpq`), `QuickBMS` (legacy/custom container scripts).
  Write a custom Python or Rust unpacker only when existing tools lack support for a proprietary or customized format.

## 2. Phase-1 Container Fingerprinting
Inspect both the **first 64 bytes** and the **last 64 bytes** of the file (many archive formats store their Table of Contents at the **footer**, not the header):
1. **Magic Bytes & Version**: Record exact leading or trailing signatures (`PK\x03\x04`, `VPK`, `MES2`, `MPQ\x1A`, `UnityFS`) and adjacent `uint16`/`uint32` format versions.
2. **Header vs. Footer TOC Discovery**: Identify fields matching file size, entry count, or valid byte offsets inside `[header_size, file_size)`. If leading bytes lack structure, inspect the final 16–64 bytes for footer magic + TOC offset.
3. **Shannon Entropy & Compression Signatures**:
   - Low entropy (`< 5.5`) with readable paths/XML/JSON/Lua -> uncompressed container or plaintext index.
   - Standard stream magic inside entries -> `78 01`/`78 9C`/`78 DA` (`zlib`), `28 B5 2F FD` (`Zstd`), `04 22 4D 18` (`LZ4`), `8C`/`CC` (`Oodle`).
   - Uniform high entropy (`> 7.9`) across both header and TOC -> whole-container encryption or XOR/stream masking; trace the VFS loader in the binary instead of guessing (pair with `references/crypto-codecs.md`).

## 3. Tracing Custom VFS Loaders & Hashed Filenames
When an archive format is proprietary, derive the exact byte layout from the binary's Virtual File System (VFS) loader:
1. **Locate File-Open Callers**: Cross-reference platform I/O imports and archive extension strings (`.pak`, `.dat`, `.bin`, `.mnf`, `.vfs`):
   - *Windows*: `CreateFileW`, `ReadFile`, `SetFilePointerEx`, `MapViewOfFile`, `fopen`.
   - *Linux / Android ARM64*: `open`, `openat`, `read`, `pread`, `mmap`, `fopen`, `AAssetManager_open`.
2. **Map Header & TOC Structs**: Follow the initial header/footer read to recover exact TOC entry fields (`offset`, `compressed_size`, `uncompressed_size`, `flags`, `checksum`, `name_or_hash`).
3. **Resolve Hashed Paths**: When TOC entries store 32/64-bit hashes (`CRC32`, `FNV-1a`, `MurmurHash`, `Jenkins`) rather than string paths, extract the exact hash routine and seed from `OpenAsset(const char* path)` disassembly and build a dictionary from binary strings, scripts, and logs.

## 4. Local Save-File & Profile Container Integrity Seals
Save files and local profile binaries commonly combine multi-layer wrapping with strict corruption checks:
- **Two-Stage Wrapping**: Check for outer `zlib`/`LZ4`/`Zstd` compression or Base64/XOR framing around an inner structured payload (JSON, MsgPack, SQLite, PropertyBag, or versioned binary chunks).
- **Exact Checksum Seal Bounds (`[start_offset .. end_offset)`)**: Modifying a single byte invalidates the save if a header or footer integrity seal (`CRC32`, `Adler32`, `CityHash`, `SHA-256`, or keyed `HMAC`) fails. Trace `LoadSave` / `VerifySave` in disassembly to verify the **exact covered byte slice `[start..end)`**, initial seed, polynomial, and endianness (notably whether the checksum field itself is zeroed or excluded during calculation).
- **Readback != Semantic Proof**: Passing checksum and parser round-trip proves container validity only—verify field value clamps, enum ranges, and progression invariants separately on a disposable `.bak`-backed save copy.

## 5. Defensive Unpacker Engineering & Verification Gate
- **Overflow & Traversal Guards**: Check `entry_offset + comp_size <= file_size` using overflow-safe integers before slicing; reject negative counts, path traversal (`../` or rooted drive paths), and decompression bombs (ratio `> 100x` or unbounded output size).
- **Declarative Schemas & Clean Export**: Document reusable formats via Kaitai Struct (`.ksy`), Python `dataclasses`, or Rust structs with explicit `LE`/`BE` annotations and preserved `UNKNOWN` fields. Export static game tables into build-stamped **JSON** or **SQLite** databases strictly separated from `SYNTHESIZED` server rules.
- **Verification Gate**: Mark a container or save spec "verified" only when (1) header, TOC/chunk bounds, and `[start..end)` checksums validate cleanly across `>= 2` samples with `0` out-of-bounds reads, (2) extracted payloads decode into valid target formats (UTF-8/JSON, PNG/DDS/OGG, or verified save structs), and (3) magic, version, and hash/cipher parameters are pinned to the exact client build ID.
