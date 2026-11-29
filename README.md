<p align="center">
  <img src="assets/logo.png" alt="native-game-re" width="720">
</p>

# native-game-re

An Agent Skill (`SKILL.md` + modular engine and discipline playbooks) for cross-genre binary reverse engineering, disk archive & replay unpacking, network packet capture and wire-protocol dissection, cipher/codec interoperability recovery, clean-room local/offline server emulation, crash forensics, and real-time diagnostic tooling across both **active online games** and **legacy/end-of-life (EOL) titles**.

It forces coding agents to work from verified artifacts instead of fabricating offsets, opcodes, packet schemas, or crypto parameters—separating measured facts from reconstructed server logic and enforcing falsification gates before marking anything verified.

## What It Enforces

When generating unpackers, protocol dissectors, instrumentation harnesses, local server emulators, diagnostic overlays, or crash analyses, LLMs fail in predictable ways. `native-game-re` turns those failure modes into explicit engineering gates:

- **Lowest-friction path & first-use plain-language bridge**: Evaluates solutions in ascending order of complexity before acting—official scripting/addon APIs and offline replays first, then read-only disk unpacking, passive capture/proxy, local application-boundary instrumentation, and finally full static binary RE or server emulation. Introduces unfamiliar RE/protocol concepts in 1–2 plain sentences on first use in a session without repeating primers later.
- **Zero fabricated target data & four-way epistemic separation**: Memory offsets, AOBs, archive TOCs, packet opcodes, wire bit-widths, Protobuf tags, and cipher keys must trace back to a supplied binary, archive, replay, `.pcapng`, instrumentation log, or live local test run; anything unverified stays `UNKNOWN`. Explicitly separates (1) user-provided facts, (2) measured facts, (3) `SYNTHESIZED` server-only gameplay logic (externalized to editable configs), and (4) assumptions. Build-dependent constants live in one build-pinned config/resolver file.
- **Mandatory Phase-0 triage & cross-platform ABI contracts**: Fingerprints OS/arch (`x64`/`x86`/`ARM64`), PE/ELF/Mach-O build ID and patch cadence, official scripting/replay surfaces, archive containers, runtime protection tier, game genre/network topology, and serialization/crypto layers before touching engine-specific chains. Enforces both Windows x64 MSVC ABI (`XMM6`–`XMM15`, shadow space, hidden-return registers, `vtable[-1]` preservation) and Linux/Android ARM64 AAPCS64 rules.
- **Read-only unpacking, plaintext-boundary capture & protocol gates**: Treats game archives and replays strictly read-only with bounds and decompression-bomb checks. Prefers offline replays (`.dem`/`.replay`) and passive capture before escalating to local diagnostic proxies or application-boundary logging; prohibits blind guessing on high-entropy ciphertext. Dissectors must achieve `0` unexplained trailing bytes and bit-exact round-trip identity (`memcmp == 0`), with cross-patch semantic anchors for active online titles.
- **Clean-room server emulation ladder (`M0`–`M3`)**: Supports dual-track acquisition (baseline captures when a live/listen server exists, or static `S->C` recovery from client receive handlers for EOL titles) and enforces strict staged convergence—`M0` connectivity/framing, `M1` auth/lobby, `M2` empty world entry with movement and keepalive (`>= 3` cycles), and `M3` data-driven gameplay seeded from unpacked client tables plus tagged `SYNTHESIZED` rules.
- **Modular playbook load cap & 144Hz diagnostic overlay discipline**: Caps context loading to at most **1 engine playbook + 1 current-phase discipline playbook** per phase to prevent instruction dilution and stack conflicts. Real-time graphics/UI overlays (`references/rendering-overlay.md`) enforce a `6.9 ms` 144Hz frame budget (`<= 1.5 ms` overlay CPU), zero per-frame heap churn, double-buffered read-only `Present` snapshots, and strict UI focus arbitration.
- **Closed-loop human-in-the-loop workflow & grounded reporting**: When no CLI/MCP access is available, outputs one minimal copy-pasteable extraction command instead of stalling. Code deliverables report exact `Files`, `Build` (command + real exit code), `Isolated checks`, and `Live target verification`. Protocol/archive specs, crash forensics, and paused tasks follow standardized schemas—including a fixed 6-section `HANDOFF.md` for seamless multi-session resumption.

## Repository Layout

```text
.
├── LICENSE                                      # MIT License
├── README.md
├── SKILL.md                                     # Core rules: lowest-friction ladder, anti-hallucination, Phase-0, cross-platform ABI, gates & handoff
├── assets/
│   └── logo.png                                 # Project banner logo
└── references/
    ├── ue.md                                    # Engine — UE4/UE5: version gates, IoStore/.pak, GC/GameThread safety, UNetDriver replication, replays
    ├── unity.md                                 # Engine — Unity IL2CPP & Mono: Windows/Android ARM64 ABI, MethodInfo*, DOTS/ECS, AssetBundles, C# net stacks
    ├── source2.md                               # Engine — Source 2: runtime Schema, CEntityIdentity stride, .vpk, .dem replays, Protobuf/NetChan, server.dll
    ├── custom-emulated.md                       # Engine — Unknown/custom/retro/mobile/emulated: scripting APIs, stripped clustering, Android ELF, GGPO rollback
    ├── asset-unpacking.md                       # Discipline — Read-only archive/APK/replay unpacking, VFS loader tracing, hash recovery, JSON/SQLite export
    ├── net-capture-instrumentation.md           # Discipline — Replays/Wireshark triage, entropy checks, local diagnostic proxies, plaintext-boundary logging
    ├── game-protocols.md                        # Discipline — TCP framing, KCP/RakNet/ENet stripping, bitstreams, Protobuf, cross-patch opcode anchoring
    ├── crypto-codecs.md                         # Discipline — Standard & customized cipher fingerprinting (x86/ARM64), custom LZ, pure-code vs. emulation
    ├── server-emulation.md                      # Discipline — Dual-track local/offline server emulation, reversible 127.0.0.1 redirection, M0–M3 milestones
    └── rendering-overlay.md                     # Discipline — Diagnostic HUD / Mod UI / replay visualizer 144Hz hot-path bans, snapshots & W2S gates
```

## Installation

Repository: `https://github.com/Rockywei1/native-game-re`

Each command below clones (or fast-forward updates) the skill into `~/.agents/skills/native-game-re` and links it into the skill directories for **Claude Code**, **Cursor CLI**, **OpenCode CLI**, **Antigravity CLI**, and **Codex CLI**.

### macOS & Linux (One-Command Install)

```bash
bash -c '
set -euo pipefail
src="$HOME/.agents/skills/native-game-re"
if [ -d "$src/.git" ]; then
  git -C "$src" pull --ff-only
else
  mkdir -p "$(dirname "$src")"
  git clone https://github.com/Rockywei1/native-game-re.git "$src"
fi

for dst in \
  "$HOME/.claude/skills/native-game-re" \
  "$HOME/.cursor/skills/native-game-re" \
  "$HOME/.config/opencode/skills/native-game-re" \
  "$HOME/.gemini/antigravity/skills/native-game-re" \
  "$HOME/.gemini/antigravity-cli/skills/native-game-re" \
  "$HOME/.gemini/config/skills/native-game-re" \
  "$HOME/.codex/skills/native-game-re"
do
  mkdir -p "$(dirname "$dst")"
  if [ -L "$dst" ]; then
    rm "$dst"
  elif [ -e "$dst" ]; then
    rm -rf "$dst"
  fi
  ln -s "$src" "$dst"
  printf "[OK] %s -> %s\n" "$dst" "$src"
done
'
```

### Windows PowerShell (One-Command Install via NTFS Junctions)

```powershell
$ErrorActionPreference = "Stop"
$src = "$env:USERPROFILE\.agents\skills\native-game-re"

if (Test-Path (Join-Path $src ".git")) {
    git -C $src pull --ff-only
} else {
    $srcParent = Split-Path $src -Parent
    if (-not (Test-Path $srcParent)) {
        New-Item -ItemType Directory -Path $srcParent -Force | Out-Null
    }
    git clone https://github.com/Rockywei1/native-game-re.git $src
}

$targets = @(
    "$env:USERPROFILE\.claude\skills\native-game-re",                 # Claude Code
    "$env:USERPROFILE\.cursor\skills\native-game-re",                 # Cursor CLI
    "$env:USERPROFILE\.config\opencode\skills\native-game-re",        # OpenCode CLI
    "$env:USERPROFILE\.gemini\antigravity\skills\native-game-re",     # Antigravity
    "$env:USERPROFILE\.gemini\antigravity-cli\skills\native-game-re", # Antigravity CLI
    "$env:USERPROFILE\.gemini\config\skills\native-game-re",          # Antigravity CLI (Global Config)
    "$env:USERPROFILE\.codex\skills\native-game-re"                   # Codex CLI
)

foreach ($dst in $targets) {
    $parent = Split-Path $dst -Parent
    if (-not (Test-Path $parent)) {
        New-Item -ItemType Directory -Path $parent -Force | Out-Null
    }
    if (Test-Path $dst) {
        $item = Get-Item $dst -Force
        if ($item.Attributes -band [IO.FileAttributes]::ReparsePoint) {
            [IO.Directory]::Delete($dst) # Unlink old junction without touching source files
        } else {
            Remove-Item $dst -Recurse -Force
        }
    }
    New-Item -ItemType Junction -Path $dst -Target $src | Out-Null
    Write-Host "[OK] $dst -> $src"
}
```

## Task-Routed Defaults & Extending

- **Task-routed stacks**:
  - *Native instrumentation, binary loaders & diagnostic overlays (Windows)*: `C++17` / `MSVC` / `x64` / `Windows 10` (strictly defaulting to `C++17` with `/std:c++17` or `CMAKE_CXX_STANDARD 17` unless an upstream repo requires `C++20`), alongside `C`, `D3D9/11/12`, `DXGI`, `Vulkan`, `OpenGL`, and `ImGui`.
  - *Archive unpackers, replay/packet dissectors & protocol prototypes*: `Python 3`, `Rust`, and `Lua`/`Luau` (Wireshark dissectors, game addon scripting).
  - *Clean-room server emulators*: `Python`, `C# (.NET)`, `Go`, `Rust`, or `C++17` (`Asio`) with externalized data configs.
- **Tooling coverage**: `IDA`, `Ghidra` (headless/MCP), `Binary Ninja`, `x64dbg`, `Cheat Engine`, `ReClass.NET`, `System Informer`, `WinDbg`, `Frida`, `Wireshark`/`tshark`, `mitmproxy`, `Fiddler`, `Scapy`, `CyberChef`, `Kaitai Struct`, `QuickBMS`/`FModel`/`AssetStudio`/`EsoExtractData`, `Il2CppDumper`/`Cpp2IL`, `UE4SS`/`Dumper-7`, `Unicorn`/`Unidbg`, `Tracy`, and `RenderDoc`.
- **Extending**: Add a new engine or discipline playbook as a standalone file under `references/` and register it in **Section 8** of [SKILL.md](SKILL.md). Keep each active phase within the 1–2 playbook load cap so core verification rules stay focused.

## License

Released under the [MIT License](LICENSE).