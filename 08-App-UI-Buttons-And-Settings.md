# 08. App UI, Buttons & Settings Guide

> **Purpose:** Exact inventory of NHK4's Desktop Launcher buttons, Client Control Matrix, System Settings, Floating Overlays (`Status Overlay` & `PiP`), and Workflow Studio (`Visual Node` & `Luau Code`). External AIs should cite **only** the real controls, tabs, and settings listed here when guiding users.

---

## 1. Desktop Launcher Navigation (Left Sidebar & Topbar)

### Left Sidebar (`Main Workspace` / `Configuration` / `Documentation`)
| Tab / Control | Element ID | Purpose |
| :--- | :--- | :--- |
| **Dashboard** | `#tab-nav-dashboard` | Shows live Engine/Client status cards, the **Client Control Matrix** (Slots `1..N`), and the **Console Output & Real-time Logs** viewer. Displays active client count badge (`0/8`). |
| **Action Node** | `#tab-nav-editor` | Embeds the **Action Node & Luau Code Studio**. Badge shows `Studio`. If the Bot Engine is stopped, shows the **Bot Engine Offline** panel with **`Start Bot Engine Now`**. |
| **AI Studio** | `#tab-nav-ai` | Three sub-tabs: **`Models & Runtime`** (compact ONNX Runtime status bar linking to **Assets**, collapsible/searchable `.onnx` model library, Live Test Detection with `scanMode` & fullscreen preview), **`Datasets & Teach`** (Roboflow-style Box & YOLO-Seg Polygon/Brush annotator, Per-Class Eye visibility, Contextual Tool Guide, Single-button Auto-Label Preview modal, Selective Dataset Clone, Team `.zip` Import/Merge & Multi-Select Transfer, Safe Class Rename/Reassign/Delete, and YOLO `.zip` + Colab export), and **`Training`** (side-by-side 2-column layout for local YOLOv8/11/26 Detect & `-seg` training with Device Probe, Presets, Smart Auto-Fill, Auto-Versioned Naming, Live Elapsed Timer, Training History modal, Browse `.onnx` output folder, Conflict Check, and Live Training Log). See **Section 5.5**. |
| **Assets** | `#tab-nav-assets` | Central **Assets & Runtimes Manager** (`configs/assets_catalog.json`) to download, reinstall, inspect folders, or uninstall ONNX Runtime DirectML, Training Runtimes (`DirectML`, `CUDA`, `ROCm`, `CPU`), Decision AI ML Pack, and YOLO base weights with live SSE progress and cancel support. Displays installed count badge (`installed/total`). See **Section 5.6**. |
| **Settings** | `#tab-nav-settings` | Opens License Activation, Global Emergency Pause Hotkey, Desktop Overlay HUD, PiP Screen, Hardware/GPU Acceleration, Ghost Mouse Jitter, Target URL Filter, and Storage Cleanup. |
| **Docs** | `#tab-nav-docs` | Opens the built-in Interactive Node & Luau Documentation (`Wiki`). |
| **Start / Stop Engine** *(Bottom)* | `#btn-toggle-engine` | Master Engine toggle (`Start Engine` / `Stop Engine`). Starts or stops the core engine, hotkeys, and active profile loops (`Ctrl`/hotkey engine control). |

### Topbar Controls
- **`Reload`** *(visible in `Action Node` tab)* — Reloads the Studio iframe. Prompts the **Unsaved Changes Warning** modal if edits have not been saved (`Ctrl+S`).
- **`Logs`** — Opens the daily `logs/` folder in Windows Explorer.
- **`Update`** — Checks for updates and opens the System Update modal (always auto-updates on startup if a newer version exists; live Level 1 optional / Level 2 mandatory alerts support an on-demand **`Translate`** button in the modal).
- **`TH` / `EN`** — Switches Launcher UI language between Thai and English.
- **Window Controls (`_`, `□`, `×`):** Minimize, Maximize, and Close (`×` hides NHK4 to the **Windows System Tray** without killing background automation unless stopped).

### License Guard Gatekeeper (`#license-guard-overlay`)
- Before activating a License Key (`NHKV4-XXXX-XXXX-XXXX-XXXX`), the main controls remain locked. Paste the key and click **`Activate`** (or go to `Settings -> License Activation & Status`).
- If a key is temporarily suspended, click **`Refresh Status`** to re-verify.

---

## 2. Dashboard View (Client Control Matrix & Live Logs)

### Top 4 Diagnostic Cards
1. **Engine Process Status** — Running state, PID, and Uptime.
2. **Core Engine** — `Online (Ready)` status of the local protected engine.
3. **Active Profiles** — Currently active profile name(s) and count (`activeProfiles`).
4. **Detected Game Clients** — Count of attached browser/app windows.

### Client Control Matrix Toolbar
| Button | Purpose |
| :--- | :--- |
| **Overlay** (`#btn-matrix-overlay`) | Manually toggles the floating **Status Overlay HUD** window. |
| **PiP Screen** (`#btn-matrix-pip`) | Manually toggles the floating **PiP Screen** multi-client monitor window. |
| **Launch All** (`#btn-matrix-launch-all`) | Launches all offline configured client slots sequentially (with a 1.2s stagger between launches). |
| **Stop All** (`#btn-matrix-stop-all`) | Closes all running browser clients or detaches all APP-mode windows. |

### Per-Client Card Controls (Fixed Slot IDs)
Client slots keep permanent numbers (`1`, `2`, `3`, ...). Removing an unused slot turns it into an empty placeholder (`Add Slot {i}`) **without re-indexing other slots**, so existing node targets remain intact.
- **Mode Badge:** `WEB` (Browser CDP Mode) or `APP` (Win32 Desktop App Mode).
- **Alias Input (`#c-alias-{i}`):** Inline text box to give the slot a short custom label (press `Enter` or click away to save; also updates browser tab titles in WEB mode).
- **Settings Gear (`⚙`):** Opens **Client Individual Settings** for that specific slot.
- **Delete Slot (`🗑`):** Shown only when the slot is offline/not launching; removes the slot after confirmation without shifting other client IDs.
- **Action Buttons (`WEB` Mode):**
  - When offline: **`Start`** launches that slot's browser.
  - When running: **`Pause`** / **`Resume`** toggles `disabledClients` for that slot without closing the window; **`×`** closes that browser window.
- **Action Buttons (`APP` Mode):**
  - When detached: **`Attach`** binds the selected Win32 window.
  - When attached: **`Detach`** disconnects NHK4 without closing the target desktop program.
- **Trailing Card (`Add New Slot (Slot N+1)`):** Adds the next sequential client slot dynamically.

### Client Individual Settings Modal (`⚙` on a Client Card)
1. **Target Mode Switch:** Choose **`Browser [WEB]`** (CDP background web automation) or **`App Window [APP]`** (Win32 desktop program / `.exe`).
2. **When `Browser [WEB]` is selected:**
   - **Browser Engine & Mode:** Choose `Google Chrome (Standard)`, `Google Chrome (Single Window / Frameless)`, `Microsoft Edge (Standard)`, `Microsoft Edge (Single Window / Frameless)`, or `Mozilla Firefox`.
   - **User-Agent (Anti-Detect):** Custom UA string per slot (`Random` / `Clear`). *Requires closing and reopening that browser window to take effect.*
   - **Network / Proxy Settings:** Per-slot proxy (`http://ip:port`, `socks5://ip:port`, or `ip:port:user:pass`) + `Clear`.
   - **Target Web URL:** Per-slot startup URL (leave blank to use default `https://universe.flyff.com/play`) + `Default`.
   - **Window Position & Bounds:** Shows saved coordinates and offers **`Reset Position`** to bring off-screen browser windows back to the center of the main display.
   - **Browser Cache & Profile (`Clear Data`):** Clears cookies, cache, and login state for that specific client slot.
3. **When `App Window [APP]` is selected:**
   - Click **`Pick Window`** (crosshair picker — click any open desktop window on screen), click **`Refresh`** to update open windows, or choose from **`Select Open Program Window`**.
   - Displays bound `Process`, `Window Title`, and `PID / HWND`.
   - **Click `Save Settings`** to persist changes.

### Console Output & Real-time Logs
- **Search (`#log-search-input`):** Filter live log lines by keyword.
- **Filter Pills:** `All`, `Action`, `Message Log`, `System`, `Error`, `Warning`.
- **Actions:** `Auto-scroll` toggle and `Clear` (clears terminal display). Footer shows daily folder (`logs/YYYY-MM-DD/`) and total line count.

---

## 3. System Settings View (`Settings` Tab)

| Setting Card | What It Controls | Default / Notes |
| :--- | :--- | :--- |
| **License Activation & Status** | Activate (`NHKV4-XXXX-...`), view tier/expiry, Copy key, Disconnect key, or Refresh status if suspended. | Required before starting the Engine or Studio. |
| **Global Emergency Pause Hotkey** | Instantly halts all active loops/timers/queues, releases all held keys/mouse buttons, and resets Node `Overlay Toggle` switches to `OFF` (while leaving Engine ready). | Default: **`END`**. Click input to record a key, click keyboard icon for **Visual Key Picker & Editor** (100% keyboard + Manual Typing), or `×` to clear. |
| **Desktop Overlay HUD** (`enableOverlay`) | Automatically shows/hides the floating Status Overlay when the Bot Engine starts/stops. | Off (`false`) by default; checkbox saves immediately. |
| **PiP Floating Screen Overlay** (`enablePipOverlay`) | Automatically opens/closes the floating Picture-in-Picture monitor when the Bot Engine starts/stops. | Off (`false`) by default; checkbox saves immediately. |
| **Hardware & GPU Acceleration** (`gpuAcceleration`) | Forces dedicated GPU (NVIDIA/AMD) + D3D11 canvas acceleration in managed browser windows to lower CPU lag. | On (`true`) by default. |
| **Anti-Detect & Ghost Mouse Jitter** (`ghostMouseJitter`) | Subtle random cursor movements and key timing jitter when active. Sub-settings: `Interval Min - Max` and `Max Pixel Offset`. | Default Interval: **`8000`–`25000` ms**; Max Offset: **`±12` px**. |
| **Target Game URL Filter** (`targetUrlKeyword`) | Substring used to detect matching game browser tabs for automatic CDP attach. | Default: **`universe.flyff.com/play`**. |
| **Storage & Data Cleanup** | Inspect disk usage of `System Logs` (`logs/`) and `Screenshots` (`screenshots/`), open folders in Explorer, or clear logs / screenshots / all data permanently. | Includes Refresh size button + confirmation modal before deletion. |

---

## 4. Floating Windows (`Status Overlay` & `PiP Screen`)

### Status Overlay HUD (`launcher/ui/overlay.html`)
- **Draggable Always-on-Top Bar:** Shows `NodeHotkey`, engine badge (`STOPPED` / `RUNNING` / `PAUSED`), and **two independent collapsible sections**:
  - **`Clients`**: Active client status rows (hidden/collapsed separately from inputs).
  - **`Inputs`**: Interactive **Overlay Inputs** (from `nhk.registerOverlayInput` in Code Mode and `Trigger -> Overlay Input` / `Party Buff` in Node Mode), automatically organized into **collapsible cross-profile groups** via `Overlay Group` (`group`) and sorted by numeric `Order` (`order`).
- **Header Buttons:** Toggle Details (`⌄`) collapses/expands detail rows; Close (`×`) hides the overlay.

### PiP Floating Screen (`launcher/ui/pip.html`)
- **Draggable Live Monitor:** Lets you watch background game windows while working in other apps.
- **Screen Tabs Row:** Switch between `All` (CCTV grid of all running clients) or individual running slot tabs (`1`..`N`).
- **Header Controls:**
  - **Opacity (`#btn-opacity`):** Cycle transparency (`100%`, `80%`, `60%`, `40%`).
  - **Minimize (`-`):** Shrinks PiP into a small floating bubble (`#pip-bubble`); click the bubble to restore.
  - **Close (`×`):** Closes the PiP window.

---

## 5. Action Node & Luau Code Studio (`Action Node` Tab)

### Top Studio Bar (`public/index.html`)
| Control | Purpose |
| :--- | :--- |
| **PROFILE Multi-Dropdown** | Checkboxes toggle which profiles run simultaneously (`activeProfiles`); clicking a profile loads it for editing. Quick actions: `Current`, `Select All`, `Clear All`. |
| **Cursor Coordinate HUD** (Crosshair button) | Toggles real-time cursor coordinates overlay (`Screen X,Y`, Window Relative, and `rx,ry` ratio). |
| **Community Hub** | Browse, search, and install profiles shared by the community. |
| **+ New Profile** | Opens creation modal where you choose **`Visual Node`** (drag-and-drop blueprint, convertible to Luau later) or **`Luau Code`** (Monaco IDE, one-way mode), optionally copying from an existing profile. |
| **Actions ▾** | Dropdown menu: `Rename Profile`, `Convert to Luau Code`, `Share to Community`, `Export Profile (.json)`, `Import Profile (.json)`, `Delete Profile`. |

### Visual Node Canvas Controls (`public/js/canvas.js`)
- **Floating Toolbar:**
  - Side Drawers: **Action Outliner** (`Ctrl+O`), **Blueprint Variables** (`Ctrl+B`), **Edit History** (`Ctrl+H`, click an entry to restore timeline).
  - Edit Controls: **Undo** (`Ctrl+Z`), **Redo** (`Ctrl+Y`), **Save Profile** (`Ctrl+S`).
  - View Controls: **Zoom In** (`+`), **Zoom Out** (`-`), **Reset View** (`1:1`), **Fit to Content** (`F`), **Live Energy Pulses** toggle, **Wire Style** toggle (Curved Bezier / Orthogonal 90°).
- **Mouse Interactions:**
  - **Left-Click Drag (Background):** Marquee box selection of multiple nodes.
  - **Left-Click Drag (Node):** Move single or all selected nodes together.
  - **Right-Click Drag:** Pan the canvas viewport.
  - **`Delete` / `Backspace`:** Delete selected nodes.
- **Bottom Palette Dock:** Click **`+ Add Node`** for the searchable node catalog or use quick-add buttons (`Trigger`, `Repeat Loop`, `Cast Sequencer`, `Single Key`).

### Luau Code Studio Controls
- **Toolbar:** `Coords` toggle, `Save & Reload (Ctrl+S)`, and `API Explorer` toggle.
- **Right Sidebar (`nhk.* API Explorer`):** Searchable list of all `nhk.*` SDK functions; click any entry to insert ready-to-use code into the Monaco editor.
- **Status Bar:** Shows `Luau Sandbox (mlua 0.10)`, `0ms Interrupt Hook: Armed`, clickable syntax/runtime **Problems badge** (`✓ 0 Errors`), and cursor `Ln, Col`.

---

## 5.5 AI Studio (`Models & Runtime`, `Datasets & Teach`, `Training`)

### 1. `Models & Runtime` Sub-Tab
- **Compact ONNX Runtime & Hardware Row:** Displays `INSTALLED` / `NOT INSTALLED` badge, recommended provider, GPU/VRAM/RAM summary, and a direct **`Install in Assets` / `Manage in Assets`** button (opens the **Assets** tab filtered to `Runtime`).
- **Compact ONNX Models Library:** Collapsible via chevron toggle, scrollable (`max-height: 230px`), and searchable (`Filter models or classes...`) with `.onnx` Import/Drag-and-Drop, Copy Luau snippet, and Delete.
- **Live Test Detection:** Test any `.onnx` model against `[WEB]`, `[APP]`, or `Desktop Monitor 0` with selectable **Scan Mode** (`Fast` / `Balanced` / `Accurate` / `Ultra`), Confidence slider, and **Fullscreen preview** button (or click canvas to zoom). Dropdown selections persist across sub-tab switches.

### 2. `Datasets & Teach` Sub-Tab
- **Annotation Tools (`B`, `C`, `S`, `P`, `M`):**
  - `Box [B]` & `Circle [C]`: Rectangular bounding boxes + center-radius boxes.
  - `Smart [S]`: Single-click pixel flood-fill tight box.
  - `Polygon [P]`: Dual-mode **Click-by-Click** (`Enter` / double-click / click start to close, `Backspace` undo point, `Esc` cancel) OR **Freehand Drag Lasso** (`Simplify` contour) for YOLO-Seg masks; drag white vertices after closing.
  - `Brush [M]`: Exact pixel-level mask painting (`E` or hold `Alt` to Erase, `[` / `]` brush size `4..120px`, `Ctrl+Z` undo 10 steps) converted to clean closed polygons.
- **Viewport & Visibility Controls:**
  - `Zoom (- / 100% / +)` (`Scroll` wheel, `0` reset), `Right-Drag` pan, and **`Fullscreen [F]`** (expands below the 38px app titlebar so window controls and top sliders never collide).
  - **Per-Class & Toggle-All Eye Icons:** Temporarily hide occluding classes on the canvas (`hiddenClassIds`) so overlapping objects can be marked without accidental selection.
  - **Contextual Active Tool Guide:** Shows only the active tool's shortcuts/controls directly below `Boxes on Image`.
- **Single-Button `Auto-Label` Preview & Review Modal:**
  - Select model, confidence, and Merge/Replace mode; pick specific images (`Unlabeled`, `Current`, `All`, `Clear`) with thumbnail badges.
  - Inspect live AI detections (both Box and YOLO-Seg Polygon) against dashed existing marks before clicking **Accept & Next**, **Skip & Next**, or **Accept All Remaining**. Nothing writes to disk until confirmed.
- **Team Workflow, Selective Clone, Safe Classes & Export:**
  - **Selective Dataset Clone (`Clone` button):** Clone a dataset into a new profile while choosing specific **Images** (`All` / `Labeled` / `Unlabeled` / `Clear`, checkboxes preserve scroll position) and specific **Classes** (auto-remaps class IDs cleanly and drops excluded boxes).
  - **Import ZIP / Merge**, **Rename Dataset**, and **Multi-Select (`Shift+Click`) Transfer (Copy/Move)** across datasets with class-name remapping & SHA-256 deduplication.
  - **Safe Class Management:** Rename class (updates metadata without corrupting labels), Reassign class marks to another class, and Safe Delete (warns with affected image list/IDs, removes deleted class marks, and shifts higher IDs down cleanly). Deleting a box preserves the filmstrip scroll position.
  - **Export YOLO `.zip` (`JPG 1280` / `JPG Full` / `Original`):** Compresses exported `.zip` + generates smart `data.yaml` and `<dataset>_train_colab.ipynb` (auto-selects `-seg` when polygons exist).

### 3. `Training` Sub-Tab
- **2-Column Side-by-Side Layout:** Top 4-tile Hardware strip (`Graphics`, `VRAM`, `RAM`, `Free Disk`); left **Training Settings** + right **Training Progress & Log** (automatically stacks to 1 column on narrow windows `<= 1060px`).
- **Runtime Selection & Device Probe:** Training Runtime installation/removal lives centrally in the **Assets** tab. Training shows a compact `Runtime` selector (enabled only for installed backends), a **`Check devices` (Probe)** button (verifies GPU convolution & gradient before first use), a **`Manage in Assets`** icon button, and a warning banner with **`Install in Assets`** if no training runtime is installed yet.
- **Smart Auto-Fill & Auto-Version Naming:** Picking a Dataset auto-fills empty `Runtime`, `Device`, `Model Version` (YOLOv8 / YOLO11 / YOLO26), `Model Size` (n/s/m/l/x), `Task` (`Segment` if polygons exist, else `Detect`), `Training Preset` (sorted by `imgsz`, `epochs`), and generates an auto-versioned model name (`<dataset>`, `<dataset>_v2`, `<dataset>_v3`, ...).
- **Important:** Local Training always uses original lossless dataset images and resizes via `Image Size` (never affected by Export `JPG 1280`).
- **Live Elapsed Timer & Training History Modal:**
  - Live `MM:SS` / `H:MM:SS` timer badge next to the training stage pill.
  - **`History` button** (with run count badge) opens the persistent **Training History** modal (`ai/trainer/history.json`) showing date/time, duration, dataset, base model, epochs/batch/size, metrics (`Precision`, `Recall`, `mAP50`), device, and error text, with one-click **`Open Folder`**, **`Load Settings`**, **`Test Model`** (jumps straight to Live Test Detection), **`Copy Error`**, and delete entry / clear all.
- Includes native Win32 Browse Output Folder, Duplicate Name Conflict Check (with **Open Folder** + **Delete Existing**), Checkpoint Resume, and Live ASCII Training Log panel.

## 5.6 Assets & Runtimes Manager (`Assets` Tab)
- **Central Downloader (`configs/assets_catalog.json`):** Single unified place to manage all optional binaries, Python training environments, ML add-ons, and pretrained base weights:
  - **Runtime:** `ONNX Runtime DirectML` (`onnx-directml`), `Trainer Runtime (DirectML + CPU)` (`trainer-directml`), `Trainer Runtime (NVIDIA CUDA)` (`trainer-cuda`), `Trainer Runtime (AMD ROCm / WSL2)` (`trainer-rocm`), `Trainer Runtime (CPU)` (`trainer-cpu`).
  - **Decision AI:** `Decision AI ML Pack` (`decision-ml-pack` — `scikit-learn`, `lightgbm`, `onnxmltools`, `skl2onnx`; requires any installed Trainer Runtime).
  - **Base Weights:** `YOLO11n-Seg Base Weights` (`yolo11n-seg-weights`) and `YOLO11n Detect Base Weights` (`yolo11n-det-weights`).
- **Toolbar & Cards:** Category filter pills (`All`, `Runtime`, `Decision AI`, `Base Weights`), instant search by name/tags, live SSE download progress banner (bytes transferred, MB/s speed, percentage bar, **`Cancel`** button), and compact horizontal rows with status badges (`RECOMMENDED`, `INSTALLED`, `MISSING DEP`, `AVAILABLE`), disk size, and right-aligned **`Install` / `Reinstall`**, **Open Folder**, and **Uninstall** buttons.

---

## 6. Common User Q&A Troubleshooting (For AI Helpdesk)

| User Question / Issue | Verified Solution to Give User |
| :--- | :--- |
| **"Action Node tab says Bot Engine Offline"** | Click **`Start Bot Engine Now`** on the screen (or click **`Start Engine`** at the bottom-left sidebar) to start the core engine and Studio server. |
| **"A game browser window went off-screen / missing"** | Go to **`Dashboard` -> click `⚙` on that Client card -> `Browser [WEB]` -> `Reset Position`**, then `Save Settings`. |
| **"Changed User-Agent or Proxy in Client Settings, why didn't it apply?"** | Close (`×`) that specific client browser window and **`Start`** it again — browser launch flags apply on startup. |
| **"How do I pause/stop a running macro quickly?"** | Press the **Global Emergency Pause Hotkey** (default: **`END`**, customizable in **`Settings -> Global Emergency Pause Hotkey`**). It halts loops, releases held keys, and resets Node Overlay Toggle switches to `OFF`. |
| **"I pressed my macro key while the game window wasn't open/connected — why didn't it press keys?"** | Offline client slots safely skip execution (with a warning log) instead of leaking `SendInput` keystrokes into other desktop programs. Target `global` / `0` explicitly only when OS-level input is intended. |
| **"Closing the launcher window with `×` didn't stop the program"** | Clicking `×` minimizes NHK4 to the **Windows System Tray** to keep automation alive; stop the engine from the sidebar button or exit via the tray icon. |
| **"I want to switch a Client slot from Browser to a `.exe` desktop game"** | Go to **`Dashboard` -> `⚙` on the Client card -> switch Target Mode to `App Window [APP]` -> click `Pick Window` (or choose from dropdown) -> `Save Settings`**. |
| **"Roblox / `[APP]` game ignores `nhk.pressKey(1, ...)` or `mouseClick(1, ...)` in background"** | `[APP]` DirectInput games ignore Win32 background messages. Use `nhk.focusPressKey` / `nhk.focusClick` (auto-focus & restore) or `client = "global"` with `onlyWhenFocused = true`. For 3D camera drag, use `mouseDrag` with `duration >= 150` and `steps >= 12`. |
| **"Should I change `JPG 1280` before clicking Start Training locally?"** | No. `JPG 1280` applies **only** to **Export YOLO `.zip`** (for Colab uploads). Local Training always copies original dataset images and YOLO resizes them to your chosen **Image Size**. |
| **"How should I mark objects with another object sitting on top in YOLO-Seg?"** | Draw the base surface as a solid single-ring polygon (do NOT cut interior donut holes) and draw the foreground object as a separate overlapping class (use the **Eye** icon to hide the base class while marking!). |
