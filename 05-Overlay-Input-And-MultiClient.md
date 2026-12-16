# 05. Overlay Input & Multi-Client Control

## 1. Dynamic Overlay UI Inputs
Luau scripts can expose live interactive controls (sliders/numbers, toggles/booleans, text inputs) directly in the NHK4 Overlay UI without hardcoding values.

### Registering a Control (`nhk.registerOverlayInput`)
```lua
nhk.registerOverlayInput({
    name = "heal_threshold",
    text = "Heal HP %",
    type = "number",
    default = 70,
    min = 10,
    max = 95,
    step = 5,
    client = 2,
    group = "Healer",
    order = 1,
    onChange = function(val)
        nhk.log("info", "Heal threshold updated to " .. tostring(val))
    end
})
```
- **Supported `type` values:** `"button"`/`"btn"`, `"number"`, `"boolean"` / `"bool"`, `"string"` / `"text"`.
- **Grouping & Ordering:** Pass `group` (e.g. `"Smart Hunt"`, `"Boost Clicker"`) to group controls from multiple profiles into one collapsible section on the Status Overlay, sorted by numeric `order` (ascending) then `name`.
- **Persistence:** Values are stored in `engine.variables_map[name]`. If a value already exists in `variables_map`, `registerOverlayInput` preserves it instead of overwriting with `default`.
- **External Updates:** Can also be updated via HTTP `POST http://127.0.0.1:3088/api/overlay/input` with `{ "name": "heal_threshold", "value": 80 }`.

### Subscribing Separately (`nhk.onOverlayInput`)
```lua
nhk.onOverlayInput("heal_threshold", function(val)
    -- Called immediately with current value, and whenever user changes it
end)
```

### 1.2 Visual Node Mode Overlay Input Triggers (`triggerType: "overlay_input"`)
Visual Node Mode (`mode: "node"`) supports placing interactive **Button** (`overlayInputType: "button"`) and **Toggle (ON/OFF)** (`overlayInputType: "toggle"`) controls directly on the **Status Overlay** via the standard `trigger` node (`triggerType: "overlay_input"`, `triggerValue: "<Label>"`).

- **Automatic Lifecycle:** Registers automatically under `__node_trigger_<node.id>` when the profile activates (only if `enabled !== false`) and unregisters cleanly on profile unload/stop (`clear_profile_overlay_inputs`).
- **Zero Ghost Variables:** Never pollutes `engine.variables_map` and never writes temporary control entries into `profile.variables` on disk.
- **Button Mode (`overlayInputType: "button"`):** Fires `exec_out` on every click.
- **Toggle Mode (`overlayInputType: "toggle"`):** Fires `exec_out` on every state change, PLUS `onTrue` when toggled `ON` (`true`) and `onFalse` when toggled `OFF` (`false`).
- **Emergency Stop Safety:** `emergency_stop_all_actions` automatically resets all active `__node_trigger_*` toggles back to `OFF` (`false`) and syncs the Status Overlay immediately.

### Trigger Selection Decision Guide (When to Recommend Overlay Input vs Hotkeys)

| Trigger Type | Best Used For | Key Advantage / Rule |
| :--- | :--- | :--- |
| **Keyboard / Mouse Hotkey** | Rapid combat reflexes, instant macros | Use `home`, `insert`, `delete`, or mouse side buttons `4`/`5`. **Avoid** binding `F1`–`F12` as bot toggle hotkeys (reserved for in-game skill bars). |
| **Overlay Button** (`overlay_input` + `button`) | One-shot manual actions (Party Buff burst, Emergency recall, Snapshot report) | Avoids running out of keyboard keys or accidentally triggering in-game shortcuts. Fires `exec_out` cleanly on click. |
| **Overlay Toggle** (`overlay_input` + `toggle`) | Stateful modes/loops (Auto Farm, Auto Heal, Buff Mode) | Displays live `ON`/`OFF` state on Status Overlay, lets you wire separate `onTrue` (start) and `onFalse` (stop) flows, and auto-resets to `OFF` on Emergency Stop. |
| **Custom Event / Webhook** | Cross-profile orchestration or Stream Deck / external script integration | Triggered programmatically via `emit_event`, `nhk.emitEvent`, or `POST /api/webhook/{route}`. |

---

## 2. Custom Status Badges on Overlay (`setStatusOverlay`)
Display live bot state (e.g., `"Buffing"`, `"Healing"`, `"Idle"`) on the client's overlay card:
```lua
nhk.setStatusOverlay({
    client = 2,
    name = "rm_bot",
    status = "Active",
    detail = "Scanning Party HP",
    type = "loop"
})

-- Clear later:
nhk.clearStatusOverlay({ client = 2, names = { "rm_bot" } })
-- Or clear all overlays across all clients:
nhk.clearStatusOverlay()
```

### Advisory: Overlay Inputs & Status HUD
- **Pros:** Built-in UI toggles/sliders/badges without writing HTML; cross-profile `group` + `order` keep controls clean; auto-reset on Emergency Stop.
- **Cons:** Fixed NHK4 bar layout (use `createOverlay` for custom multi-column tables or rich HTML layouts).
- **Cautions:** Keep control `name` values distinct across unrelated profiles; prefer Overlay Toggles/Buttons over `F1`–`F12` hotkeys when skills use `F1`–`F12`.
- **Do-Nots:** Do NOT re-call `nhk.registerOverlayInput` inside a timer loop — register once at startup.

---

## 3. Multi-Client Window & Focus Helpers
- **Check if client is online:** `nhk.isClientOnline(1)`
- **Get window geometry & focus state:**
```lua
local info = nhk.getWindowInfo(1)
if info.online and not info.isMinimized then
    nhk.log("info", string.format("Client 1 size: %dx%d", info.clientWidth, info.clientHeight))
end
```
- **Save & restore active foreground window:**
```lua
local prev = nhk.saveFocus()
nhk.focusWindow(2)
nhk.wait({ ms = 50 })
nhk.restoreFocus(prev)
```
- **Background Fake Focus (`nhk.fakeFocus(slot)`):** Sends a fake Win32 `WM_SETFOCUS` message to basic Win32 apps without stealing OS foreground focus (*note: DirectInput games like Roblox ignore fake focus — use `focusClick` / `focusPressKey` or `client = "global"` + `onlyWhenFocused = true` instead*).
- **Focus Click (`nhk.focusClick`, alias `nhk.focusMoveClick`):** Focuses the window, sends an OS hardware click, and restores the previous foreground window + cursor position automatically (`restoreFocus = true` by default).
- **Focus Key (`nhk.focusPressKey`):** Focuses the window, sends a Hardware ScanCode keypress, and restores the previous foreground window automatically.
- **Pros:** Safe multi-client switching with automatic focus restoration and geometry inspection (`clientX`, `clientY`, `clientWidth`, `clientHeight`).
- **Cons:** `focusWindow` / `focusClick` briefly steal foreground focus; `"global"` input stops working when user alt-tabs if `onlyWhenFocused = true` (intentional safety).
- **Cautions:** Always verify `info.online and not info.isMinimized` before clicking `[APP]` coords; pass normalized `rx`/`ry` (`0..1`) with `relative = true`.
- **Do-Nots:** Do NOT rely on `fakeFocus` or `pressKey(slot, ...)` expecting silent background input on Roblox, and do NOT minimize `[APP]` windows.

---

## 4. Native Vector Draw (`web/draw.rs`) & Custom HTML Overlays (`custom_overlay.rs`)

### 4.1 Native Click-Through Vector Draw (Works on BOTH `[WEB]` & `[APP]`)
Draw lightweight non-blocking vector shapes directly over **both `[WEB]` client viewports (CDP `<canvas>`) AND `[APP]` native desktop windows (Win32 layered transparent overlay with zero DWM shadow)** — 100% click-through, auto-expiring via `durationMs` (default `1500` ms, `0` = persistent by `id`):
- **`nhk.drawRect({ client, x, y, w|width, h|height, color?, thickness?, fill?, label?, dashed?, durationMs?, id? })`** -> `boolean`
- **`nhk.drawCircle({ client, x, y, r|radius, color?, thickness?, fill?, label?, dashed?, durationMs?, id? })`** -> `boolean`
- **`nhk.drawLine({ client, x1, y1, x2, y2, color?, thickness?, dashed?, durationMs?, id? })`** -> `boolean`
- **`nhk.drawText({ client, x, y, text, color?, size?, bg?, durationMs?, id? })`** -> `boolean`
- **`nhk.drawPolygon({ client, points, color?, fill?, thickness?, dashed?, label?, durationMs?, id? })`** -> `boolean` *(Renders closed polygons with >= 3 points `{ { x, y }, ... }` — works directly with YOLO-Seg `det.polygon`)*
- **`nhk.drawBatch({ client, clear?, visible?, items: [{ kind, ... }] })`** -> `number` *(Draws `"rect"`, `"circle"`, `"line"`, `"text"`, `"polygon"` shapes in a single flicker-free batch)*
- **`nhk.setDrawVisible(client, visible)`** / **`nhk.setDrawVisible({ client, visible })`** -> `boolean` *(Toggles visibility without clearing items)*
- **`nhk.clearDraw(client, [id])`** / **`nhk.clearDraw({ client, id? })`** -> `boolean` *(Omit `id` to clear all shapes on that client)*

```lua
-- Works on BOTH [WEB] slots and [APP] (e.g., Roblox) windows!
nhk.drawBatch({
    client = 1,
    clear = true,
    items = {
        { kind = "rect", id = "mob_box", x = 770, y = 677, w = 80, h = 10, color = "#22c55e", label = "Target", durationMs = 2000 },
        { kind = "polygon", id = "seg_zone", points = {{ x = 300, y = 200 }, { x = 440, y = 210 }, { x = 410, y = 330 }}, color = "#fb923c", fill = "rgba(251,146,60,0.22)", durationMs = 2000 }
    }
})
```

### 4.2 Custom HTML/CSS/JS Desktop Overlays (`custom_overlay.rs`)
For dense data tables, rich dashboards, or interactive FiveM-NUI-style panels on top of any game:
- `nhk.createOverlay({ id, html, css?, js?, width?, height?, x?, y?, transparent? (true), alwaysOnTop? (true), clickThrough? (false), focusable? (true), physical? (false), shadow? (false), reload? })` -> `boolean`
- `nhk.sendOverlay(id, event, data?)` -> `boolean` *(updates live DOM data without recreating window)*
- `nhk.onOverlayMessage(id, callback)` -> `boolean` *(receives events from JS `window.nhkOverlay.send(event, data)`)*
- `nhk.closeOverlay(id)` -> `boolean`

- **Pros (`drawBatch` & `createOverlay`):** Zero DWM grey shadow (`shadow = false` default), true Win32 click-through over `[APP]` & `[WEB]`, clean separation between visual overlays (`drawBatch`/`drawPolygon`) and rich text dashboards (`createOverlay`).
- **Cons:** Calling `drawRect`/`drawPolygon` individually 20+ times per frame causes flicker and IPC overhead; `focusable = true` HTML windows take OS focus when clicked.
- **Cautions:** Use `drawBatch({ client, clear = true, items = ... })` for frame updates; custom HTML overlays already include a built-in close (`X`) button; create custom HTML overlays once and update via `sendOverlay`.
- **Do-Nots:**
  - **DO NOT** draw dense multi-line telemetry text over the game screen with `drawText` — use `createOverlay` + `sendOverlay`.
  - **DO NOT** call `nhk.createOverlay` inside a recurring timer loop.
  - **DO NOT** forget `nhk.clearDraw(client)` when toggling HUD overlays off.

