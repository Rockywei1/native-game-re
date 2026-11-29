# Disk Asset, Mobile Container & Replay Unpacking Playbook

Use this playbook when extracting game tables, localization strings, scripts, map geometry, audio, models, or match telemetry from local game archives, mobile packages, or replay files across both active online games and legacy/EOL titles—or when seeding static ID databases for local/offline server emulation (`M3`). Preface unfamiliar archive concepts (magic bytes, TOC, compression headers, filename hashes) with 1–2 plain-language sentences on first use in a session.

## 1. Read-Only Safety & Community-Tool-First Rule
- **Strict Read-Only Discipline**: Never modify, truncate, or repack original installation archives in place. Copy sample archives to an isolated working directory or keep verified backups before any experimental edit.
- **Reuse Proven Unpackers First**: Before writing a custom binary parser, check whether the container matches a well-known engine, mobile, or replay format with mature open-source tooling:
  - **Unreal Engine (`.pak` / `.utoc` / `.ucas`)**: FModel, `repak`, UnrealPak.
  - **Unity (`.assets` / `.bundle` / `global-metadata.dat`)**: AssetStudio, UABEA, UnityPy.
  - **Source / Source 2 (`.vpk`)**: Source 2 Viewer (VRF / ValveResourceFormat), GCFScape.
  - **Android Mobile Containers (`.apk` / `.xapk` / `.obb`)**: Standard `unzip` / 7-Zip, `apktool`, `jadx` (for DEX/manifest inspection), then route extracted engine bundles (`assets/bin/Data/`, `lib/<abi>/`) to the matching engine unpacker.
  - **Offline Replays & Demos (`.dem` / `.replay`)**: Source 2 demo parsers (`ValveResourceFormat`, `manta`, `clarity`) and Unreal replay parsers for extracting match tables, string tables, and entity baselines read-only.
  - **Bethesda / ZOS / Blizzard / Retro**: BAE (`.ba2`/`.bsa`), EsoExtractData (`.mnf`/`.dat`), CascView / Ladik's MPQ Editor (`.mpq`), QuickBMS (broad script library for legacy/custom containers).
  Only write a custom Python/Rust unpacker when the format is proprietary, customized, or unsupported by existing tools.

## 2. Phase-1 Archive Fingerprinting
Inspect the first 64 bytes and the last 64 bytes of the archive (many containers place the Table of Contents at the **footer**, not the header):
1. **Magic Bytes & Version**: Record exact leading ASCII/hex signatures (e.g., `PK\x03\x04`, `VPK`, `MES2`, `MPQ\x1A`) and the immediately following `uint16`/`uint32` version fields.
2. **Header vs. Footer TOC Discovery**: Look for fields matching file size, entry count, or valid offsets pointing inside `[header_size, file_size)`. If the first bytes look random, check the last 16–64 bytes for a footer magic + TOC offset.
3. **Shannon Entropy & Compression Triage**:
   - Low entropy with visible paths/XML/JSON/Lua -> uncompressed container or plain metadata index.
   - Standard stream headers inside entries -> `78 01`/`78 9C`/`78 DA` (zlib), `28 B5 2F FD` (Zstd), `04 22 4D 18` (LZ4), `8C`/`CC` (Oodle).
   - Uniform high entropy (`> 7.9`) across both header and TOC -> whole-archive encryption or XOR masking; locate the loader in the binary before guessing (pair with `references/crypto-codecs.md`).

## 3. Reverse Engineering Custom Containers (Binary -> Unpacker)
When an archive is proprietary or obfuscated, trace the game's own Virtual File System (VFS) loader instead of guessing byte layouts:
1. **Locate File Openers**: Search imports or cross-reference platform file-I/O APIs and archive extension strings (e.g., `.pak`, `.dat`, `.bin`, `.mnf`):
   - *Windows*: `CreateFileW`, `ReadFile`, `SetFilePointerEx`, `MapViewOfFile`, `fopen`.
   - *Linux / Android ARM64*: `open`, `openat`, `read`, `pread`, `mmap`, `fopen`, `AAssetManager_open`.
2. **Trace the Index Loader**: Follow the first read of the archive handle to capture the exact struct layout of the header and TOC entry (`offset`, `compressed_size`, `uncompressed_size`, `flags`, `checksum`, `name_or_hash`).
3. **Handle Hashed Filenames**: Many games store 32-bit or 64-bit hashes (CRC32, FNV-1a, MurmurHash, Jenkins) instead of plaintext paths inside the TOC. Identify the hash function in the client's `OpenAsset(const char* path)` routine, then harvest candidate path strings from executable strings, scripts, or logs to build a hash-to-name dictionary.

## 4. Defensive Unpacker Engineering (Python / Rust / Kaitai Struct)
- **Bounds & Integer Safety**: Validate every TOC entry (`entry_offset + comp_size <= archive_size`) before reading. Reject negative counts, directory traversal paths (`../` or absolute drive paths when writing extracted files), and suspicious decompression ratios (`> 100x` or uncompressed size exceeding a safe cap).
- **Schema Documentation**: For reusable formats, express the layout in a declarative spec (Kaitai Struct `.ksy` or typed Python `dataclasses` / Rust structs) with explicit endianness (`LE`/`BE`) and any `UNKNOWN` header fields preserved and reported.
- **Downstream Export for Analysis & Server Emulation**: When extracting static game tables (items, skills, maps, NPC/hero templates, localization), normalize outputs into clean, queryable **JSON** or **SQLite** tables stamped with the exact client build ID—keep these strictly separated from `SYNTHESIZED` server logic.

## 5. Verification Gate
Never mark an archive or replay parser "verified" until it passes all three checks:
1. Header, TOC offsets, and checksums (if present) parse cleanly across >= 2 distinct sample entries with `0` out-of-bounds reads.
2. Extracted payloads open cleanly as valid target formats (readable UTF-8/CSV/JSON tables, valid PNG/DDS/OGG/WAV headers, or loadable meshes/telemetry records) rather than corrupted bytes.
3. Format version, header magic, and any decryption/hash parameters are recorded alongside the pinned client build ID so active game patches immediately flag schema drift.