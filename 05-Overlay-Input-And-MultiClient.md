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
- **Background Fake Focus (`nhk.fakeFocus(slot)`):** Sends a fake focus message to the target window handle without stealing OS foreground focus.
- **Focus Click (`nhk.focusClick`):** Focuses the window, sends an OS click, and restores the previous foreground window + cursor position automatically (`restoreFocus = true` by default).

---

## 4. In-Game Canvas Debug Drawing Overlay (`web/draw.rs`) & Desktop App Overlays (`custom_overlay.rs`)
Draw lightweight non-blocking vector shapes directly on top of a `[WEB]` client viewport (click-through, auto-expiring via `durationMs`, or persistent by `id` when `durationMs = 0`):
- **`nhk.drawRect({ client, x, y, w|width, h|height, color?, thickness?, fill?, label?, dashed?, durationMs?, id? })`** -> `boolean`
- **`nhk.drawCircle({ client, x, y, r|radius, color?, thickness?, fill?, label?, dashed?, durationMs?, id? })`** -> `boolean`
- **`nhk.drawLine({ client, x1, y1, x2, y2, color?, thickness?, dashed?, durationMs?, id? })`** -> `boolean`
- **`nhk.drawText({ client, x, y, text, color?, size?, bg?, durationMs?, id? })`** -> `boolean`
- **`nhk.drawBatch({ client, clear?, visible?, items: [{ kind, ... }] })`** -> `number` *(Draws multiple `"rect"` / `"circle"` / `"line"` / `"text"` shapes in one CDP call)*
- **`nhk.setDrawVisible(client, visible)`** or **`nhk.setDrawVisible({ client, visible })`** -> `boolean` *(Toggles canvas visibility without clearing stored items)*
- **`nhk.clearDraw(client, [id])`** or **`nhk.clearDraw({ client, id? })`** -> `boolean` *(Omit `id` to clear all shapes on that client)*

```lua
nhk.drawRect({ client = 1, id = "mob_box", x = 770, y = 677, w = 80, h = 10, color = "#22c55e", label = "Small Samoset", durationMs = 2000 })
nhk.drawCircle({ client = 1, id = "click_pt", x = 810, y = 720, r = 8, color = "#38bdf8", durationMs = 2000 })
```

> **Drawing Overlays over Native Windows (`[APP]` HWND) Games:** `nhk.drawRect`/`drawBatch` target browser CDP viewports (`[WEB]`). To draw click-through highlight boxes over native Windows apps (e.g., Roblox), use `nhk.createOverlay({ id, x, y, width, height, html, css, js, transparent = true, alwaysOnTop = true, clickThrough = true, focusable = false, physical = true })` paired with `nhk.sendOverlay(...)` and `nhk.closeOverlay(id)`.

