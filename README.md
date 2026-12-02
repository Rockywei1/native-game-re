<p align="center">
  <img src="assets/logo.png" alt="native-game-re" width="720">
</p>

# native-game-re

An Agent Skill (`SKILL.md` + composable engine and discipline playbooks) for cross-platform game binary reverse engineering, archive/save/replay unpacking, network wire-protocol dissection, cipher/codec interoperability recovery, clean-room localhost (`127.0.0.1`) server emulation, crash forensics, and 144Hz real-time diagnostic overlays across standalone, client-server, frequently patched, mobile, and legacy/end-of-life (EOL) builds.

It keeps coding agents grounded in verified artifacts rather than hallucinated offsets, opcodes, or crypto parameters—enforcing static `ImageBase -> RVA` normalization, ABI/hook invariants, falsification gates, and clean epistemic separation between measured client facts and `SYNTHESIZED` server rules.

## What It Enforces

When generating unpackers, protocol dissectors, local instrumentation, server emulators, diagnostic overlays, or crash reports, LLMs fail in predictable ways. `native-game-re` turns those failure modes into deterministic engineering gates:

- **Dual activation (auto-discovery + `/native-game-re` slash routing)**: Activates automatically via progressive disclosure when matching game-engine or binary artifacts appear, or explicitly via `/native-game-re [mode] [target]` (`$native-game-re` in Codex CLI) with subcommand shortcuts (`triage`, `unpack`, `proto`, `codec`, `emu`, `overlay`, `crash`) that never collide with built-in CLI slash commands.
- **Lowest-friction escalation ladder & 2-attempt circuit breaker**: Evaluates official scripting/replay APIs first, then read-only disk/save unpacking, passive wire capture or testbed proxies, local serialization-boundary logging, and finally full static binary RE or `127.0.0.1` server emulation. Auto-escalates to the next tier after 2 consecutive failed falsification attempts instead of looping blindly, and explains unfamiliar RE/protocol concepts in 1–2 plain sentences on first use.
- **Zero fabricated constants, `ImageBase -> RVA` normalization & credential redaction**: Every offset, AOB, TOC layout, save checksum slice, opcode, Protobuf tag, and cipher parameter must trace to a verified artifact or stay gated as `UNKNOWN`. Enforces `RVA = StaticVA - DefaultImageBase` (`0x140000000` PE64 / `0x00400000` PE32 / `0x00100000` ELF64 PIE) inside a typed build-pinned config, separates measured facts from `SYNTHESIZED` server logic, and scrubs auth tokens/session tickets (`[REDACTED]`) from logs and `HANDOFF.md`.
- **Cross-platform ABI, `/LTCG`, hook & disassembler MCP contracts**: Covers Windows x64 MSVC (`XMM6`–`XMM15`, shadow space, hidden struct-return pointers, plus raw caller disassembly checks for MSVC `/GL + /LTCG` custom register ABIs) and Linux/Android ARM64 AAPCS64. Enforces `±2 GB` near-page x64 hook allocation, `rel8 -> rel32` branch widening, `vtable[-1]` RTTI preservation, and surgical IDA/Ghidra MCP queries cross-checked against raw assembly.
- **Engine-specific & container anti-crash gates**: Guards against Unreal `.usmap` unversioned properties, `TSparseArray` (`TMap`/`TSet`) hole slots, and UE5 `Iris` vs. `UNetDriver`; Unity IL2CPP hidden `MethodInfo*`, `List<T>._size` vs. `_items->max_length`, and `HybridCLR` hot-update assemblies; Source 2 `CUtlStringToken` (`MurmurHash2`), `m_bDormant`, and `subtick` fractional timestamps; rollback emulator frame rewinds; and `[start..end)` save-file checksum seals.
- **Protocol round-trips, `M0`–`M3` localhost server emulation & 144Hz D3D12/Vulkan HUD rules**: Requires `0` unexplained trailing bytes and bit-exact round-trip identity (`memcmp == 0`), drives localhost `127.0.0.1` server emulators through `M0 -> M3` milestones with structured wire logs, and enforces `<= 1.5 ms` 144Hz overlay budgets alongside D3D12 host `ID3D12CommandQueue` binding, per-backbuffer `CommandAllocator + Fence` gating, full RTV release before `ResizeBuffers`, and non-sRGB RTV gamma correctness.
- **Three-layer composable playbook routing**: Combines **Layer 1** (`SKILL.md`), **Layer 2** (`<= 1` engine playbook), and **Layer 3** (`1` primary discipline + `<= 1` optional crypto/overlay add-on) so multi-discipline tasks compose cleanly without context bloat.

## Repository Layout

```text
.
├── LICENSE
├── README.md
├── SKILL.md
├── assets/
│   └── logo.png
└── references/
    ├── ue.md
    ├── unity.md
    ├── source2.md
    ├── custom-emulated.md
    ├── asset-unpacking.md
    ├── net-capture-instrumentation.md
    ├── game-protocols.md
    ├── server-emulation.md
    ├── crypto-codecs.md
    └── rendering-overlay.md
```

## Installation

Repository: `https://github.com/Rockywei1/native-game-re`

Each one-command installer clones (or fast-forward updates) the skill into `~/.agents/skills/native-game-re` and installs only runtime skill files across **Claude Code**, **OpenAI Codex CLI**, **Google Gemini CLI**, **Google Antigravity (IDE / App / CLI)**, **Cursor CLI**, and **OpenCode CLI** (excluding `.git`, `assets/`, `README.md`, and `LICENSE`).

### macOS & Linux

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
  "$HOME/.codex/skills/native-game-re" \
  "$HOME/.gemini/skills/native-game-re" \
  "$HOME/.gemini/antigravity/skills/native-game-re" \
  "$HOME/.gemini/antigravity-cli/skills/native-game-re" \
  "$HOME/.gemini/config/skills/native-game-re" \
  "$HOME/.cursor/skills/native-game-re" \
  "$HOME/.config/opencode/skills/native-game-re"
do
  rm -rf "$dst"
  mkdir -p "$dst"
  for item in "$src"/*; do
    name="$(basename "$item")"
    case "$name" in
      assets|README.md|LICENSE) continue ;;
    esac
    ln -s "$item" "$dst/$name"
  done
  printf "[OK] %s -> %s\n" "$dst" "$src"
done
'
```

### Windows PowerShell

```powershell
$ErrorActionPreference = "Stop"
$src = "$env:USERPROFILE\.agents\skills\native-game-re"

if (Test-Path (Join-Path $src ".git")) {
    git -C $src pull --ff-only
    if ($LASTEXITCODE -ne 0) { throw "git pull failed with exit code $LASTEXITCODE" }
} else {
    $srcParent = Split-Path $src -Parent
    if (-not (Test-Path $srcParent)) {
        New-Item -ItemType Directory -Path $srcParent -Force | Out-Null
    }
    git clone https://github.com/Rockywei1/native-game-re.git $src
    if ($LASTEXITCODE -ne 0) { throw "git clone failed with exit code $LASTEXITCODE" }
}

$targets = @(
    "$env:USERPROFILE\.claude\skills\native-game-re",
    "$env:USERPROFILE\.codex\skills\native-game-re",
    "$env:USERPROFILE\.gemini\skills\native-game-re",
    "$env:USERPROFILE\.gemini\antigravity\skills\native-game-re",
    "$env:USERPROFILE\.gemini\antigravity-cli\skills\native-game-re",
    "$env:USERPROFILE\.gemini\config\skills\native-game-re",
    "$env:USERPROFILE\.cursor\skills\native-game-re",
    "$env:USERPROFILE\.config\opencode\skills\native-game-re"
)

foreach ($dst in $targets) {
    $parent = Split-Path $dst -Parent
    if (-not (Test-Path $parent)) {
        New-Item -ItemType Directory -Path $parent -Force | Out-Null
    }
    $item = Get-Item -LiteralPath $dst -Force -ErrorAction SilentlyContinue
    if ($null -ne $item -and ($item.Attributes -band [IO.FileAttributes]::ReparsePoint)) {
        [IO.Directory]::Delete($dst)
    }
    if (-not (Test-Path -LiteralPath $dst)) {
        New-Item -ItemType Directory -Path $dst -Force | Out-Null
    }
    & robocopy $src $dst /MIR /XD .git assets /XF README.md LICENSE /NFL /NDL /NJH /NJS /NC /NS | Out-Null
    if ($LASTEXITCODE -ge 8) {
        throw "robocopy failed for $dst with exit code $LASTEXITCODE"
    }
    Write-Host "[OK] $dst <= $src"
}
```

### Quick Install via `skills` CLI

```bash
npx skills add Rockywei1/native-game-re -g -y
```

## Slash Command & Mode Reference

`/native-game-re` (and `$native-game-re` in OpenAI Codex CLI) uses a hyphenated domain namespace that never collides with built-in CLI commands (`/help`, `/clear`, `/compact`, `/model`, `/mcp`, `/review`, `/plan`, `/init`, `/skills`).

| CLI Surface | Explicit Trigger | Discovery Mode |
| :--- | :--- | :--- |
| **Claude Code** | `/native-game-re [mode] [target]` | Progressive auto-discovery + explicit slash command |
| **Antigravity CLI / IDE** | `/native-game-re [mode] [target]` | Progressive auto-discovery + explicit slash command |
| **Google Gemini CLI** | `/native-game-re [mode] [target]` | Progressive auto-discovery + explicit slash command |
| **Cursor CLI / OpenCode CLI** | `/native-game-re [mode] [target]` | Progressive auto-discovery + explicit slash command |
| **OpenAI Codex CLI** | `$native-game-re [mode] [target]` | Progressive auto-discovery + `$` skill mention |

| Subcommand Mode | Example | Routed Playbook |
| :--- | :--- | :--- |
| `triage` | `/native-game-re triage GameClient.exe` | `SKILL.md` Phase-0 five-dimension target triage |
| `unpack` | `/native-game-re unpack pakchunk0.utoc` | `references/asset-unpacking.md` |
| `proto` | `/native-game-re proto session.pcapng` | `references/game-protocols.md` |
| `codec` | `/native-game-re codec payload.bin` | `references/crypto-codecs.md` |
| `emu` | `/native-game-re emu LegacyClient.exe` | `references/server-emulation.md` |
| `overlay` | `/native-game-re overlay dx12_hud` | `references/rendering-overlay.md` |
| `crash` | `/native-game-re crash crash.dmp` | `SKILL.md` Section 7 crash forensics schema |

## Task-Routed Defaults & Extending

- **Task-routed stacks**:
  - *Native instrumentation, binary loaders & diagnostic overlays (Windows)*: `C++17` / `MSVC` / `x64` / `Windows 10` (pinning `/std:c++17` or `CMAKE_CXX_STANDARD 17` unless an upstream repo requires `C++20`), alongside `C`, `D3D9/11/12`, `DXGI`, `Vulkan`, `OpenGL`, and `ImGui`.
  - *Archive/save unpackers, replay/packet dissectors & protocol prototypes*: `Python 3`, `Rust`, and `Lua`/`Luau` (Wireshark dissectors, engine scripting).
  - *Clean-room localhost server emulators*: `Python`, `C# (.NET)`, `Go`, `Rust`, or `C++17` (`Asio`) with externalized data configs.
- **Tooling coverage**: `IDA`, `Ghidra` (GUI/headless/MCP), `Binary Ninja`, `x64dbg`, `WinDbg`, `ReClass.NET`, `System Informer`, `Frida`, `Wireshark`/`tshark`, `mitmproxy`, `Fiddler`, `Scapy`, `CyberChef`, `Kaitai Struct`, `QuickBMS`/`FModel`/`AssetStudio`/`EsoExtractData`, `Il2CppDumper`/`Cpp2IL`, `UE4SS`/`Dumper-7`, `Unicorn`/`Unidbg`, `Tracy`, and `RenderDoc`.
- **Extending**: Add new engine or discipline playbooks under `references/` and register them in **Section 6** of [SKILL.md](SKILL.md) under Layer 2 or Layer 3.

## License

Released under the [MIT License](LICENSE).
