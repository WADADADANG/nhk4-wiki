# 03. REST API, Webhooks & External Events

## Local YOLO training

Install a Training Runtime (`DirectML + CPU`, `NVIDIA CUDA`, `AMD ROCm / WSL2`, or `CPU`) from the **Assets** sidebar tab (`Assets & Runtimes`), then open **AI Studio → Training**, select the installed runtime, and click **Check devices** (Probe). Choose the probed device explicitly. Use CUDA for compatible NVIDIA GPUs, ROCm for supported AMD GPUs with the default WSL2 Ubuntu distribution prepared with ROCm and python3-venv, or CPU. On Windows x64 the experimental DirectML option runs the network forward and backward on the GPU with CPU loss, optimizer and validation. The GPU probe checks a convolution and gradient, not full model compatibility. The installer needs network access for packages and first-use model weights. Training uses local files.

- `GET /api/ai/trainer` returns `{installed, runs, weights, models, historyCount, presets, job}`. Installed entries indicate a Python environment exists. Probe it to check readiness. `runs` lists unpublished checkpoints, `weights` lists cached `.pt` base weights, `models` lists existing `.onnx` model names (used for auto-versioning `_v2`, `_v3`), and `historyCount` reports persisted history entries. Each entry in `presets` is an array ordered as `[epochs, batchSize, imageSize]`.
- `POST /api/ai/trainer` takes JSON. Supports `probe`, `check`, `cleanup`, `start`, `stop`, `resume` (plus legacy `install`/`remove` for backends `cuda`, `rocm`, `directml`, `cpu`; UI installs/removals route through `/api/assets/install` and `/api/assets/remove`). Removal deletes only that runtime; images, weights, shared Python, and checkpoints remain.
- `GET /api/ai/trainer/history` returns `{ok, entries}` with persisted run history (`ai/trainer/history.json`: timestamp, duration, dataset, base, epochs/batch/size, device, metrics, status, error, output path).
- `POST /api/ai/trainer/history/delete` accepts `{"id": "..."}` to delete one entry or `{"all": true}` to clear all history.
- Start example, replacing device and index with the exact probe result and supplying your own settings

```json
{"action":"start","backend":"directml","device":"AMD Radeon RX 6600 XT","index":0,"dataset":"sample","name":"sample_v1","base":"yolov8n","epochs":20,"batch":4,"size":640}
```

Select **Model Version** (YOLOv8, YOLO11, YOLO26), **Model Size** (Nano, Small, Medium, Large, Extra Large), and **Task** (**Detect (Box)** or **Segment (Mask)** `-seg`). The API still takes one `base` string (`yolov8n`, `yolo11n-seg`, `yolo26s-seg`, etc.). Local training ALWAYS copies **original lossless dataset images** directly from your dataset and lets YOLO resize to your chosen `size` (`imgsz`) — the Datasets **JPG 1280** option applies only to `.zip` exports!

All fields are required (`outputDir` is optional custom `.onnx` output folder). Use positive epoch and batch counts, and an image size divisible by 32 (minimum 64). Use unique names and at least two labeled images. Actions include:
- `{"action":"check","name":"..."}` — checks for conflicting existing run/model files before starting (returns `hasConflicts`, `runDir`, `modelPath`, etc.).
- `{"action":"cleanup","name":"..."}` — unloads active ONNX session and removes prior conflicting run/model files before retry.
- `{"action":"start",...}` — snapshots labeled pairs (every 5th image -> `val`), normalizes mixed Box/Polygon rows cleanly when training `-seg`, and runs training (`{"action":"stop"}` stops at batch boundary; `{"action":"resume","name":"..."}` resumes from last checkpoint).

Accepted requests return HTTP 202 `{"ok":true}`. A conflicting operation returns 409 `{ok:false,error}`. Watch `GET /api/ai/trainer/events` (SSE) or `/api/profiles/stream?trainer=true` for live status including `active, stage, devices, epoch, epochs, elapsed, eta, precision, recall, map50, stopping, model, error`, and a Pure-ASCII 200-line `logs` ring buffer.

### AI Studio Dataset & Inference REST Endpoints
| Method | Endpoint | Purpose |
| :--- | :--- | :--- |
| `GET` / `POST` | `/api/ai/status`, `/api/ai/runtime/download\|delete`, `/api/ai/models/import\|delete` | ONNX Runtime DirectML status/install and `.onnx` model management |
| `POST` | `/api/ai/test-detect` | Live Test Detect (`scanMode`: `"fast"` / `"balanced"` / `"accurate"` / `"ultra"`, `tileOverlap`) |
| `GET` / `POST` | `/api/ai/datasets`, `/api/ai/datasets/create\|delete\|rename\|import-zip\|classes` | Dataset CRUD, rename, NHK4/Roboflow `.zip` import/merge with class remapping & SHA-256 dedupe |
| `POST` | `/api/ai/datasets/{name}/clone` | Selective clone (`newName`, optional `images[]`, optional `classes[]`) — copies selected samples & remaps class IDs cleanly |
| `GET` | `/api/ai/datasets/{name}/images\|health\|image/{file}\|download-zip` | List images, health diagnostics, raw image / `?thumb=1`, Colab ZIP download |
| `POST` | `/api/ai/datasets/{name}/capture\|upload\|labels\|delete-image\|transfer-images\|smart-box\|export` | Capture/upload, save Box/Polygon labels, Copy/Move across datasets, Smart Click, Export YOLO `.zip` (`JPG 1280` / `JPG Full` / `Original` + Colab `.ipynb`) |
| `POST` | `/api/ai/datasets/{name}/auto-label`, `/auto-label-all` | Single-image Auto-Label (`preview: true` runs read-only without mutating files/classes) & batch Auto-Label (`onlyUnlabeled: true`) |
| `POST` | `/api/ai/datasets/{name}/classes/usage\|rename\|delete\|reassign` | Safe class rename, usage inspection, reassign, and safe delete (removes deleted class marks & shifts higher IDs) |

### Assets & Runtimes Manager REST & SSE Endpoints
| Method | Endpoint | Purpose |
| :--- | :--- | :--- |
| `GET` | `/api/assets` | Lists all catalog assets (`configs/assets_catalog.json`) with install status, version, disk size, `recommended`, `missingRequires`, `openDir`, and current `job` |
| `GET` | `/api/assets/events` | SSE stream pushing live asset download/extract/install progress (`active`, `assetId`, `stage`, `percent`, `downloadedBytes`, `totalBytes`, `speedBps`, `detail`, `error`, `cancelling`) |
| `POST` | `/api/assets/install` | Starts background installation (`{"id": "onnx-directml" | "trainer-directml" | "trainer-cuda" | "trainer-rocm" | "trainer-cpu" | "decision-ml-pack" | "yolo11n-seg-weights" | "yolo11n-det-weights"}`; returns `202 Accepted`) |
| `POST` | `/api/assets/cancel` | Cancels the currently active asset download/install |
| `POST` | `/api/assets/remove` | Uninstalls an asset (`{"id": "..."}`; returns `409 Conflict` if actively installing) |

During runtime installation, `downloadedBytes` and `totalBytes` describe the current file when byte counters are available. `totalBytes` may be zero or null when the file size is unknown. Progress resets between files and installation stages.

The Launcher uses `GET /api/profiles/stream?trainer=true` to receive named `trainer` events in its existing telemetry stream. The first event carries the current training state, and later events carry changes using the same JSON shape as `/api/ai/trainer/events`.

## Server

NHK4 runs a local HTTP & Server-Sent Events (SSE) server on **`http://127.0.0.1:3088`**. External scripts (Python, Node.js, AutoHotkey, Stream Deck, OBS, Discord bots, curl) can control NHK4, trigger Luau callbacks, update overlay inputs, and subscribe to live status/events.

---

## 1. Triggering Events & Inbound Webhooks

### Trigger Hotkey / Event / Webhook
- **Endpoint:** `GET` or `POST /api/trigger/{event_name}`
- **Behavior:**
  1. Processes `{event_name}` as a hotkey trigger (if payload contains `{"is_down": true|false}`, dispatches key down/up; otherwise fires a 40ms pulse).
  2. Dispatches both `"webhook"` and `"event"` flows with the optional JSON or plain-text request body as payload.
- **Response:** `{ "success": true, "triggered": "<event_name>" }`

### Direct Inbound Webhook
- **Endpoint:** `GET` or `POST /api/webhook/{route}`
- **Behavior:** Directly invokes matching `nhk.onWebhook({ route = "..." })` listeners in Luau Code Mode and Webhook Trigger nodes in Visual Node Mode.
- **Example (curl):**
```bash
curl -X POST http://127.0.0.1:3088/api/webhook/heal-now \
  -H "Content-Type: application/json" \
  -d '{"client": 2, "reason": "low_hp"}'
```
- **Matching Luau Handler:**
```lua
nhk.onWebhook({
    route = "heal-now",
    callback = function(payload)
        local cid = (payload and payload.client) or 2
        nhk.pressKey({ client = cid, key = "F1" })
    end
})
```

---

## 2. Outbound Webhooks (From NHK4 to External Services)
Use `nhk.sendWebhook` inside Luau to POST JSON, plain text (`content`), or multipart image files (e.g., Discord webhooks):
```lua
local imgPath = nhk.takeScreenshot({ client = 1, prefix = "boss" })
nhk.sendWebhook({
    url = "https://discord.com/api/webhooks/...",
    message = "Boss spawned on Client 1!",
    image = imgPath
})
```
*Note: If `message` starts with `{`, NHK4 parses/sends it as raw JSON (or `payload_json` when attached with an image).*

---

## 3. Engine, Client & Overlay Control Endpoints

| Method | Endpoint | Description |
| :--- | :--- | :--- |
| `GET` | `/api/status` | Full engine status, running state, active profiles, clients, overlay inputs |
| `GET` | `/api/nodes` | Registered visual node definitions (`type`, `node_type`, `title`, `category`, ports) |
| `GET` | `/api/active-clients` | Client list & status (`clients`, `activeClients`, `disabledClients`, `enableOverlay`) |
| `POST` | `/api/engine/start` | Start the automation engine |
| `POST` | `/api/engine/stop` | Stop the automation engine |
| `POST` | `/api/suspend/toggle` | Toggle suspend/resume state |
| `POST` | `/api/overlay/disable` | Disable overlay |
| `POST` | `/api/overlay/input` | Update a registered Overlay Input value (`{ "name": "...", "value": ... }`) |
| `POST` | `/api/client/launch` | Launch a client slot |
| `POST` | `/api/client/close` | Close a client slot |
| `POST` | `/api/client/focus` | Focus a client window |
| `POST` | `/api/client/{id}/focus` | Focus specific client slot `{id}` |
| `GET` | `/api/client-frame/{id}` | Latest JPEG frame from client `{id}` stream |
| `POST` | `/api/community/install` | Install a community profile (`profileName`, `profileData`, optional `overwrite`; returns `409 Conflict` if exists and `!overwrite`) |
| `GET/POST` | `/api/window/pip/show` | Show PiP window for `client` / `clientId` (accepts number or string slot ID) |
| `GET/POST` | `/api/window/pip/hide` | Hide the PiP floating window |
| `GET/POST` | `/api/window/pip/toggle` | Toggle PiP visibility (accepts optional `client` / `clientId` number or string) |
| `POST` | `/api/window/pip/resize` | Resize PiP window (`{ "width": ..., "height": ... }`) |
| `POST` | `/api/window/pip/move` | Nudge PiP window position (`{ "dx": ..., "dy": ... }`) |

---

## 4. Server-Sent Events (SSE) Streams

| Method | Endpoint | Purpose |
| :--- | :--- | :--- |
| `GET` | `/api/signals/stream` | Real-time engine status, logs, and variable/overlay updates |
| `GET` | `/api/profile-events/stream` | Profile change notifications (`PROFILE_EXTERNAL_CHANGE` with both `action` & `changeType`, plus `STATUS_UPDATE`; handles broadcast lag recovery) |
| `GET` | `/api/profiles/stream` | Profile list/update stream |

---

## 5. Cross-Profile Communication (Internal Events)
Active Luau profiles and Visual Node profiles can communicate with zero polling using `nhk.emitEvent` and `nhk.onEvent`:
```lua
-- Profile A (Sender)
nhk.emitEvent({
    event = "BOSS_ALERT",
    payload = { client = 1, hp = 25 }
})

-- Profile B (Receiver)
nhk.onEvent({
    event = "BOSS_ALERT",
    callback = function(payload)
        nhk.log("info", "Boss alert from client " .. tostring(payload.client))
    end
})
```
*Note: Event names in `onEvent` are normalized to uppercase internally (`event_name.trim().to_uppercase()`).*

---

## 6. Advisory: REST API & Webhooks
- **Pros:** Event-driven SSE + inbound webhooks let external Stream Decks, Python scripts, and Discord bots integrate with zero polling overhead.
- **Cons:** Bound strictly to localhost (`127.0.0.1:3088`); remote access requires an authenticated tunnel.
- **Cautions:** Always pass `preview: true` on `/auto-label` when building external tooling so unconfirmed detections never overwrite existing labels; call trainer `action = "check"` before `start` to handle duplicate model names cleanly.
- **Do-Nots:** Do NOT poll `/api/status` or `/api/ai/trainer` every 50 ms — use `/api/signals/stream` and `/api/ai/trainer/events` SSE; do NOT expose port `3088` directly on untrusted public networks.

