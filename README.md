<p align="center">
  <img src="assets/logo.png" alt="native-game-re" width="720">
</p>

# native-game-re

An Agent Skill (`SKILL.md` + per-engine playbooks) for Windows native systems programming, binary reverse engineering, real-time performance optimization, crash forensics, and game-engine tooling.

It forces coding agents to work from verified artifacts instead of guessing offsets, fabricating AOB signatures, ignoring ABI/thread boundaries, or reporting unverified builds and runtime behavior.

## What It Enforces

When generating native tooling, memory readers, hooks, overlays, or crash analyses, LLMs fail in predictable ways. `native-game-re` turns those failure modes into explicit gates:

- **Zero fabricated target data**: Offsets, AOBs, struct layouts, vtable indices, prototypes, and enum values must trace back to a supplied binary, dump, header, log, or live observation; anything unverified stays `UNKNOWN`. Build-dependent values live in one config/resolver module with Build ID and address kind (`file offset`, `RVA`, or `runtime VA`).
- **Mandatory Phase-0 triage**: Fingerprint architecture, PE/ASLR/CFG flags, CRT ABI, PDB/RTTI residue, packer/anti-debug tier (`DR0`–`DR3` / `PAGE_GUARD` traps vs. passive `.text` CRCs), graphics backend (`d3d11`, `d3d12`, `dxgi`, `vulkan-1`, `opengl32`), input path, and threading model before touching engine-specific chains.
- **Low-level ABI & hook contracts**: Enforce Windows x64 stack alignment, shadow space, `XMM6`–`XMM15` preservation, MSVC hidden-return registers (`RCX` = `this`, `RDX` = sret), RIP-relative trampoline relocation, `vtable[-1]` (`RTTICompleteObjectLocator*`) preservation on VMT clones, batched external reads, and rollback/quiescence on unload.
- **144Hz real-time hot-path discipline**: Targets a `6.9 ms` frame budget (`<= 1.5 ms` total CPU budget for overlay/tooling). Bans per-frame heap churn (`std::string`, `std::ostringstream`, reallocations), per-item mutexes or map lookups, heavy CPU procedural geometry, unfiltered hook re-entry, and off-thread engine mutations (`Present` reads double-buffered immutable snapshots only).
- **Two-phase design & falsification gates**: Major subsystems/hot-path refactors require a brief Phase-1 design (data flow, thread ownership, per-frame budget) first. Pointers/AOBs must match uniquely (`count == 1`) across ASLR restarts; `ViewMatrix` must pass yaw/pitch, `w <= 0` rejection, resize, and non-shadow/minimap checks; entity lists must survive spawn, despawn, map reload, and slot recycling.
- **Grounded reporting**: Every code deliverable reports exact `Files`, `Build` (command + real exit code), `Isolated checks`, and `Live target verification` (`not verified on live target` + shortest next step if unrun). Crash forensics reports require module timestamp/build ID, exact `module+RVA`, faulting disassembly with register causal chain, and an explicit line between crash-site evidence and async/race hypotheses.

## Repository Layout

```text
.
├── LICENSE                       # MIT License
├── README.md
├── SKILL.md                      # Core rules: anti-hallucination, Phase-0 triage, x64 ABI/hooks, 144Hz hot-path bans, reports
├── assets/
│   └── logo.png                  # Project banner logo
└── references/
    ├── ue.md                     # UE4/UE5: version gates, IoStore, pointer indirection, GC flags, GameThread affinity, camera/skeletons
    ├── unity.md                  # Unity IL2CPP & Mono: m_CachedPtr, hidden MethodInfo* ABI, GC/thread attach, DontDestroyOnLoad, DOTS/ECS
    ├── source2.md                # Source 2: runtime Schema, dynamic CEntityIdentity stride, CHandle serials, worker safety, DX11/Vulkan NDC
    └── custom-emulated.md        # Unknown/custom/emulated: DX12/Vulkan ring buffers, stripped/no-RTTI clustering, endianness, rollback netcode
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

## Defaults & Extending

- **Default stack**: New native Windows projects default to `C++17` (or `C++20` where the repo uses it) / `MSVC` / `x64` / `Windows 10`, alongside `C`, `C#`, `Rust`, `Python`, `Lua/Luau`, `D3D9/11/12`, `DXGI`, `Vulkan`, `OpenGL`, `ImGui`, and workflows across `IDA`, `Ghidra`, `Binary Ninja`, `x64dbg`, `Cheat Engine`, `ReClass.NET`, `System Informer`, `WinDbg`, `Tracy`, `RenderDoc`, `Il2CppDumper`/`Cpp2IL`, `UE4SS`/`Dumper-7`, `Frida`, and `Wireshark`.
- **Extending**: Add engine-specific notes as a standalone file under `references/` and register it in Section 7 of [SKILL.md](SKILL.md).

## License

Released under the [MIT License](LICENSE).
