# Real-Time Diagnostic Overlay, Mod UI & 144Hz Performance Playbook

Use this playbook when building or refactoring diagnostic HUDs, local mod UIs, replay/telemetry visualizers, or native rendering toolbars (D3D9/11/12, DXGI, Vulkan, OpenGL, ImGui), as well as World-to-Screen (W2S) math and per-frame engine callbacks. Preface unfamiliar graphics or synchronization terms (swapchain, NDC, double buffering, SDF) with 1–2 plain-language sentences on first use in a session.

## 1. Environment Gate, Graphics & Input Triage
Before hooking any presentation path, confirm both the runtime environment and active backends:
- **Runtime Protection Check (Active Online Titles)**: If Phase-0 triage identifies active kernel or runtime protection on an online title, do **not** attach live rendering hooks—fall back to official addon/UI APIs, offline replay visualization (e.g., `.dem`/`.replay` viewers), or standalone external window diagnostics.
- **Active Graphics Backend**: Confirm `d3d9`, `d3d11`, `d3d12`, `dxgi`, `vulkan-1`, or `opengl32`, plus the exact swapchain owner process and fullscreen-exclusive vs. borderless-windowed behavior.
- **UI Input Path**: Identify how the host window processes user input (`RawInput`, `DirectInput`, `XInput`, or `WndProc`) so diagnostic UI panels do not corrupt host focus or drop keys.

## 2. Math, Rendering & Overlay UI Focus Contracts
- **Coordinate System Declaration**: Always state the target engine's coordinate system explicitly (up axis, left/right handedness, row-major vs. column-major matrices, degrees vs. radians).
- **World-to-Screen (W2S) Safety**: Reject points behind the camera (`w <= 0`); guard against NaNs, infinities, and out-of-range world coordinates; account for viewport bounds, DPI scaling, and dynamic window resize.
- **GPU Resource Lifecycle**: Release and cleanly recreate render targets, buffers, and device objects on `ResizeBuffers`, window resize, or GPU device loss (`DXGI_ERROR_DEVICE_REMOVED` / `D3DERR_DEVICELOST`).
- **Overlay Focus & Hotkey Arbitration**: Isolate diagnostic UI input cleanly from the host viewport. Route mouse and keyboard events to the overlay (e.g., ImGui `WantCaptureMouse` / `WantCaptureKeyboard`) only when an interactive debug panel is explicitly focused; release UI capture immediately on window focus loss, Alt-Tab, or panel toggle so host controls never stay stuck.

## 3. Real-Time Performance & 144Hz Hot-Path Budget (Strict)
Treat per-frame callbacks (`Present`, `FrameStageNotify`, main loop, entity/scene iteration) as hard real-time hot paths targeting **144Hz** (`6.9 ms` total frame budget; diagnostic overlay total CPU budget **`<= 1.5 ms`** at worst-case peak).

- **Hot-Path Hard Bans** — inside per-frame render or tick loops, never introduce:
  - **Heap churn**: `std::string` construction/concatenation, `std::ostringstream`, reallocating `std::vector`, or per-frame container rebuilds. Use `std::string_view`, stack buffers (`char[64]` + `std::to_chars`/`snprintf`), and reused pre-allocated buffers.
  - **Per-item locks & tree lookups**: `std::mutex`/`std::recursive_mutex` or `std::map<std::string, ...>` config/localization lookups per widget or scene element. Snapshot flags to `std::atomic` or per-frame POD structs once per frame; bypass localization for pure numbers and static keys.
  - **Heavy CPU procedural geometry**: Per-vertex `std::erfc`, iterative binary-search `std::sqrt`, sub-pixel over-tessellation (e.g., 96–160 segments on 24px icons), or 8–10x multi-pass text halos. Prefer pre-baked 9-slice/SDF textures with vertex tinting, analytic polygon clipping (`<= 8–24` vertices), and 1–2 pass text/shadows.
  - **Unfiltered callback re-entry & unbounded scans**: Filter callbacks to the exact required stage/event (never run per-frame work across every `FrameStageNotify` phase); enforce hard per-frame budgets on fallback scans; gate inactive menu or idle telemetry panels completely off during heavy 3D scene rendering.

## 4. Thread & Engine-Mutation Contracts
- **Double-Buffered Immutable Snapshots**: Separate simulation/game-thread writes from render-thread reads via double-buffered immutable POD snapshots (`Present` is strictly read-only).
- **No Cross-Thread Engine Mutation**: Never call native engine setters, particle/scene mutators, or non-thread-safe engine functions from the render thread or during stages concurrent with engine worker-thread jobs.
- **Tiered Update Cadence**: Split work by frequency—60/144Hz visuals vs. 10–30Hz slow state polling vs. event-driven triggers.

## 5. Equivalence vs. Approximation & Observability
- **Equivalence vs. Approximation Rule**: Distinguish bit-exact/pixel-exact refactors from performance-driven architectural replacements. When performance is the primary goal, do not cling to exact vertex/mesh equivalence at the expense of order-of-magnitude gains; state the visual/numeric tolerance explicitly and confirm if unclear.
- **Lightweight Telemetry**: Expose low-overhead metrics (mean/peak microseconds, per-stage call rate/s, cache/atlas reset counters) using consistent sampling windows so FPS and mean frame time agree. Throttle and aggregate hot-path logs so logging never saturates queues.

## 6. View / Projection Matrix Verification Gate
Never label a View/Projection matrix or W2S transform "verified" until it passes all five falsification checks on the pinned build ID:
1. Produces a consistent screen projection basis under both yaw and pitch camera rotation.
2. Cleanly rejects behind-camera world points (`w <= 0`).
3. Survives window resize and aspect-ratio changes without drift.
4. Confirmed not to be a shadow-map, reflection, or minimap camera pass.
5. Recorded alongside the exact target module timestamp/build ID so patch drift is detected immediately.