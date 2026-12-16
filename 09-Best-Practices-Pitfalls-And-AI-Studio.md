# 09. Best Practices, Common Pitfalls, Cautions & Do-Nots

> **CRITICAL FOR EXTERNAL AI ASSISTANTS:** Read this page BEFORE writing any NHK4 Luau script! Most AI bugs happen when an assistant assumes `[APP]` games accept `[WEB]` background input, uses `drawRect` instead of `drawBatch`/`createOverlay`, leaks `captureFrame` memory, or misunderstands `JPG 1280` vs Training `Image Size`.

---

## 1. Background `[WEB]` vs Foreground `[APP]` Input (Roblox & 3D Games)

Different client types process mouse and keyboard inputs completely differently:

| Client Type | Transport | True Background Input (Covered / Unfocused)? | Best APIs to Use |
| :--- | :--- | :--- | :--- |
| **`[WEB]` (Browser)** | Chrome DevTools Protocol (CDP) | **YES** (works even when covered or unfocused) | `nhk.pressKey`, `nhk.holdKey`, `nhk.mouseClick`, `nhk.webClick`, `nhk.webType` |
| **`[APP]` (Standard Win32 UI)** | Win32 HWND messages / UIA | **Partial** (UI buttons work via UIA) | `nhk.appClickControl`, `nhk.appReadText` |
| **`[APP]` (Roblox / Unity / Unreal / 3D Games)** | DirectInput / RawInput / OS Hardware | **NO** — OS games ignore Win32 `PostMessage` background input | `nhk.focusPressKey`, `nhk.focusClick`, `nhk.focusMoveClick`, or `client = "global"` + `onlyWhenFocused = true` |

### Exact Solutions When an `[APP]` Rejects Background Input

1. **Multitasking / Auto-Focus & Restore (Best when user is on another window):**
   ```lua
   -- Temporarily brings Slot 1 to foreground, sends hardware key/click, then restores prior window & cursor!
   nhk.focusPressKey({ client = 1, key = "e", hold = 60, restoreFocus = true })
   nhk.focusClick({ client = 1, button = "left", rx = 0.50, ry = 0.80, restoreFocus = true })
   ```
2. **Foreground Play Only (User has the game open on screen):**
   ```lua
   local win = nhk.getWindowInfo(1)
   if win.online and not win.isMinimized then
       nhk.mouseClick({
           client = "global",
           windowClient = 1,
           onlyWhenFocused = true, -- Safety gate: skips if user alt-tabs away!
           relative = true,
           rx = 0.50, ry = 0.50
       })
   end
   ```
3. **3D Camera Pan / Smooth Mouse Drag (e.g., Roblox Right-Drag Rotate):**
   ```lua
   nhk.mouseDrag({
       client = "global",
       windowClient = 1,
       onlyWhenFocused = true,
       relative = true,
       button = "right",
       fromRx = 0.50, fromRy = 0.50,
       toRx   = 0.65, toRy   = 0.50,
       duration = 200,
       steps = 15
   })
   ```
4. **Multi-Step Sequence in One Focus Switch (`saveFocus` / `restoreFocus`):**
   ```lua
   local prev = nhk.saveFocus()
   nhk.focusWindow(1)
   nhk.wait({ ms = 30 })
   nhk.pressKey({ client = "global", key = "e", hold = 50 })
   nhk.wait({ ms = 40 })
   nhk.mouseClick({ client = "global", windowClient = 1, relative = true, rx = 0.5, ry = 0.6 })
   nhk.restoreFocus(prev)
   ```

### Advisory: `[WEB]` vs `[APP]` Input
- **Pros:** `[WEB]` supports simultaneous background bots across many clients; `[APP]` `focusClick` / `focusPressKey` cleanly solves DirectInput games with automatic focus & cursor restoration.
- **Cons:** `[APP]` 3D games steal foreground focus briefly during `focus*` or `global` input, so you cannot run silent multi-window background combat on Roblox simultaneously.
- **Cautions:**
  - Always check `win.online and not win.isMinimized` via `nhk.getWindowInfo(client)` before clicking `[APP]` windows.
  - Prefer normalized `rx` / `ry` (`0.0..1.0`) with `relative = true` so scripts still hit buttons after moving/resizing the game window.
  - Use `duration >= 150` and `steps = 12..20` on `nhk.mouseDrag` for 3D camera rotation so the game engine registers mouse delta movement.
- **Do-Nots:**
  - **DO NOT** write `nhk.pressKey(1, "E")` or `nhk.mouseClick(1, ...)` expecting silent background input on Roblox — `[APP]` DirectInput games silently drop non-focused messages.
  - **DO NOT** use `client = "global"` inside a recurring `nhk.setTimer` without `onlyWhenFocused = true` (or an explicit `nhk.isWindowFocused(slot)` check), otherwise it clicks your desktop/browser/IDE whenever the game loses focus.
  - **DO NOT** set `steps = 1` on `nhk.mouseDrag` for 3D camera panning.
  - **DO NOT** minimize `[APP]` windows (minimizing makes `clientWidth`/`clientHeight` invalid and breaks capture).

---

## 2. Choosing the Right Overlay System (3 Specialized Layers)

| Overlay Layer | Core Functions | Target | Best Used For |
| :--- | :--- | :--- | :--- |
| **1. Native Vector Draw** | `drawRect`, `drawCircle`, `drawLine`, `drawText`, `drawPolygon`, `drawBatch`, `setDrawVisible`, `clearDraw` | `[WEB]` (CDP Canvas) & `[APP]` (Native Win32 Click-Through Layer, zero DWM shadow) | Fast AI bounding boxes, YOLO-Seg polygons, target reticles, paths |
| **2. Custom HTML Overlay** | `createOverlay`, `sendOverlay`, `onOverlayMessage`, `closeOverlay` | OS Topmost WebView Window (FiveM NUI style, draggable) | Dense telemetry tables, rich dashboards, multi-line logs, custom buttons |
| **3. Status HUD & Inputs** | `setStatusOverlay`, `clearStatusOverlay`, `registerOverlayInput`, `onOverlayInput` | Built-in NHK4 Status Overlay Window | Quick ON/OFF switches, delay sliders, compact buff/loop badges |

### Advisory: Overlays
- **Pros:** Native Draw is 100% click-through with near-zero overhead on both `[WEB]` and `[APP]`; Custom HTML Overlay isolates complex text/UI in its own draggable window without cluttering the game viewport.
- **Cons:** Drawing 20+ lines of dense text via `drawText` covers gameplay and causes clutter; clickable Custom Overlays (`focusable = true`) take OS focus when clicked.
- **Cautions:**
  - Use a single `nhk.drawBatch({ client = 1, clear = true, items = { ... } })` per tick instead of calling `drawRect` / `drawPolygon` 20 times separately — eliminates flicker and cuts IPC overhead.
  - Keep `shadow = false` (default) on `createOverlay` so transparent windows have zero grey DWM border shadow.
  - Custom HTML Overlays already include a native close (`X`) button — do not add redundant close buttons unless custom behavior is required.
- **Do-Nots:**
  - **DO NOT** draw dense multi-line reports or tables directly onto the game screen with `drawText`; move rich text into `createOverlay` + `sendOverlay`.
  - **DO NOT** call `nhk.createOverlay` inside a recurring timer loop — create it **once** at startup and push lightweight JSON updates with `nhk.sendOverlay(id, event, data)` *(or 2-arg shorthand `nhk.sendOverlay(id, data)` which defaults `event = "data"`)*.
  - **DO NOT** forget `nhk.clearDraw(client)` when disabling an overlay toggle or stopping your bot.

---

## 3. AI Studio: Assets, Datasets, YOLO-Seg, Training & SAHI `scanMode`

### Key Architecture Facts (Zero Guessing)
- **Unified `Assets & Runtimes` Workflow:**
  - Install **ONNX Runtime DirectML**, **Training Runtimes** (`DirectML`, `CUDA`, `ROCm`, `CPU`), **Decision AI ML Pack**, and **YOLO Base Weights** from the **Assets** sidebar tab first.
  - Then in **AI Studio → Training**, choose the installed runtime and click **Check devices** (Probe) to verify GPU convolution & gradient before starting a run. Use **Training History** (`History` popup) to compare metrics, reload settings, open output folders, or jump straight to **Live Test Detection**.
- **Training Preset vs Real-Time Inference Speed (`.onnx`):**
  - **Epochs** and **Batch Size** affect **training duration & model quality only** — they do **not** slow down the exported `.onnx` model at runtime.
  - **Image Size (`imgsz`, e.g. `640` vs `960` vs `1280`)** IS baked into the exported `.onnx` input tensor: higher `imgsz` detects smaller/distant objects more accurately, but increases real-time inference latency (roughly quadratic with pixel area).
- **Export `JPG 1280` vs Local Training `Image Size`:**
  - The `JPG 1280` / `JPG Full` / `Original` dropdown in **Datasets -> Export YOLO .zip** ONLY compresses exported `.zip` archives (for smaller uploads to Google Colab or team sharing).
  - The built-in **Training** tab (`trainer/train.py`) ALWAYS copies **original lossless images** from your dataset and lets Ultralytics YOLO automatically letterbox-resize to your selected **Image Size** (`imgsz`) and **Training Preset**.
- **Dataset Safety Features:**
  - **Single Auto-Label Button (Preview First):** Opens a modal to pick model, confidence, and Merge/Replace mode, select images, and preview Boxes + YOLO-Seg Polygons live before accepting per-image or batch (`Accept All`). Nothing is written to disk until you confirm.
  - **Selective Dataset Clone:** Clone a subset of images and/or classes into a brand-new dataset (auto-remapping class IDs cleanly) to run focused experiments without touching your master dataset.
  - **Per-Class Eye Toggle:** Temporarily hide/show overlapping classes on the canvas (`hiddenClassIds`) so you can annotate layered objects without accidentally dragging background polygons.
  - **Safe Class Operations:** Renaming updates metadata without breaking labels; Safe Delete warns with affected image names/indices, deletes deleted-class marks cleanly, and shifts higher `class_id`s down by 1 so other classes never corrupt.
  - **Team Transfer & Sync:** Export/Import `.zip` (supports NHK4 & Roboflow `.zip` with automatic class-name remapping & SHA-256 deduplication) plus multi-select Copy/Move across datasets.

### Advisory: YOLO-Seg Annotation, DirectML VRAM & `nhk.aiDetect`
- **Pros:** YOLO-Seg polygons/brush accurately fit angled platforms, machines, and irregular 3D props; SAHI `scanMode` (`"balanced"` = 2x2, `"accurate"` = 3x3, `"ultra"` = 4x4 tiles) detects tiny distant objects cleanly.
- **Cons:** Larger `scanMode` grids increase latency linearly (up to 4–16 passes vs `"fast"` single pass); YOLO-Seg mask output resolution is coarser than raw pixels; DirectML `-seg` training uses higher VRAM than CUDA.
- **Cautions:**
  - **DirectML VRAM OOM (`RuntimeError: unknown error`):** On 8 GB VRAM GPUs (e.g. AMD RX 6600 XT), training `-seg` models at `1280px` can fail immediately with `RuntimeError: unknown error` even at `batch = 2`. Use `imgsz = 640..960` (`Balanced` / `Accurate`) for local DirectML `-seg`, or train `1280px` on NVIDIA CUDA / Google Colab.
  - 50 diverse angles/distances/lighting states at ~95% outline accuracy beats 10 pixel-perfect images.
  - If your dataset mixes Box and Polygon labels, always select **Task = `Segment (Mask)`** in Training.
  - Check `det.polygon` (`{ { x = ..., y = ... }, ... }`) when using `-seg` models; note `nhk.aiDetect` returns an **array table directly** (`local dets = nhk.aiDetect(...); #dets`).
- **Do-Nots:**
  - **DO NOT** carve interior donut holes inside a single YOLO-Seg polygon (e.g., cutting around a character in the middle of a floor) — draw a solid surface polygon and layer foreground object classes on top.
  - **DO NOT** include vertical side walls or floor shadows inside a flat ground surface polygon.
  - **DO NOT** call `nhk.aiDetect({ scanMode = "ultra" })` in a tight 50 ms loop; reserve `"accurate"` / `"ultra"` for low-frequency checks or small cropped regions.

---

## 4. Luau Sandbox, Frame Memory & Top AI Coding Mistakes

- **Pros:** Event-Driven execution (`nhk.setTimer`, `nhk.onHotkey`, `nhk.onEvent`) keeps idle CPU near 0% and reacts in 0 ms; `nhk.captureFrame` lets you run multiple vision checks on one snapshot without duplicate captures.
- **Cons:** OS filesystem/shell libraries (`io.*`, `os.execute`, `loadstring`, `dofile`) are blocked by the sandbox; frame buffers consume RAM if not released.
- **Cautions:**
  - **Frame Leak Prevention:** Whenever you call `local f = nhk.captureFrame(...)`, ALWAYS call `nhk.releaseFrame(f.id)` immediately after all checks finish (or on early return!).
  - **Stream Cleanup:** Always pair `nhk.startStream(client)` with `nhk.stopStream(client)` when your script stops.
  - **English Pure ASCII Logs:** Write `nhk.log(...)` messages in English Pure ASCII only.
  - **Dynamic Client Slots:** Slots are permanent fixed IDs (never auto-reindexed). Always check `nhk.isClientOnline(slot)` rather than assuming slots `1..N` all exist.
  - **Always Bind Emergency Stop:** Dedicate a stop key (e.g., `F12`) calling `nhk.emergencyStop("User stopped")`.
- **Do-Nots:**
  - **DO NOT** write `while true do end` without yielding (triggers `ERR_INSTRUCTION_LIMIT` at 200,000 instructions without `wait`). Always prefer `nhk.setTimer`.
  - **DO NOT** use `io.open`, `os.execute`, or `require()` for OS files — use `nhk.readFile`, `nhk.writeFile`, `nhk.readJson`, `nhk.writeJson`, `nhk.httpRequest`.
  - **DO NOT** guess or invent unlisted API names (check [`02-Luau-SDK-Reference.md`](02-Luau-SDK-Reference.md) or [`AI_CONTEXT_BUNDLE.md`](AI_CONTEXT_BUNDLE.md)).
