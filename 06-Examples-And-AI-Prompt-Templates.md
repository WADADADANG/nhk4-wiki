# 06. Examples & AI Prompt Templates

## 1. Ready-to-Use Luau Script Examples

### Example A: Event-Driven Auto-Heal & Buff Toggle (Using Overlay Input + `setTimer`)
```lua
local HEALER_CLIENT = 2
local HEAL_KEY = "F1"

nhk.registerOverlayInput({
    name = "auto_heal_on",
    text = "Auto Heal",
    type = "boolean",
    default = false,
    client = HEALER_CLIENT,
    onChange = function(enabled)
        if enabled then
            nhk.setStatusOverlay({
                client = HEALER_CLIENT,
                name = "auto_heal",
                status = "Healing",
                detail = "Threshold 70%",
                type = "loop"
            })
            nhk.setTimer({
                name = "heal_timer",
                interval = 350,
                times = 0,
                callback = function()
                    nhk.partyHeal({
                        client = HEALER_CLIENT,
                        threshold = 70,
                        key = HEAL_KEY,
                        region = "right",
                        silent = true
                    })
                end
            })
        else
            nhk.killTimer("heal_timer")
            nhk.clearStatusOverlay({ client = HEALER_CLIENT, names = { "auto_heal" } })
        end
    end
})
```

### Example B: Stream Auto-Hunt & Combat State Machine (Production Pattern)
```lua
local CLIENT = 1
local MOB_NAME = "SmallHundurSharpfoot"
local ATTACK_KEY = "7"
local isRunning = false

-- Use "home" (or "insert"/"delete") for bot toggle; avoid F1-F12 (reserved for in-game skill bars)
nhk.onHotkey("home", function()
    isRunning = not isRunning

    if not isRunning then
        nhk.stopStream({ client = CLIENT })
        nhk.clearStatusOverlay({ client = CLIENT, names = { "auto_hunt" } })
        nhk.log("info", "Auto Hunt: STOPPED (Stream Closed)")
        return
    end

    nhk.log("info", "Auto Hunt: STARTED (Stream Mode)")
    nhk.startStream({ client = CLIENT, quality = 65 })
    nhk.sleep(200) -- Wait for first frame in RAM

    nhk.setStatusOverlay({
        client = CLIENT,
        name = "auto_hunt",
        status = "Auto Hunt",
        detail = "Searching " .. MOB_NAME,
        type = "loop"
    })

    while isRunning do
        -- 1. Scan nearest monster from RAM stream (<10ms)
        local scan = nhk.scanMonstersStream({
            client = CLIENT,
            name = MOB_NAME,
            priority = "nearest",
            maxDistance = 450,
            offsetY = 0,
            overlay = true,
            silent = true
        })

        if scan and #scan.monsters > 0 then
            local targetMob = scan.best or scan.monsters[1]
            local clickX = targetMob.clickX or (targetMob.x + math.floor(targetMob.width / 2))
            local clickY = targetMob.clickY or (targetMob.y + math.floor(targetMob.height / 2))

            -- 2. Click monster to select target
            nhk.mouseClick({
                client = CLIENT,
                button = "left",
                action = "single",
                x = clickX,
                y = clickY,
                overlay = true,
                silent = true
            })

            -- 3. Verify target bar appeared (up to 5 x 50ms)
            local locked = false
            for _ = 1, 5 do
                nhk.sleep(50)
                if not isRunning then break end

                local target = nhk.getTargetStream({ client = CLIENT })
                if target.hasTarget and (target.isMonster or not target.isDead) then
                    locked = true
                    break
                end
            end

            -- 4. Combat state machine: Engaging -> Fighting -> Target Dead
            if locked then
                nhk.pressKey({ client = CLIENT, key = ATTACK_KEY, silent = true })

                local initialTarget = nhk.getTargetStream({ client = CLIENT })
                local lastHp = initialTarget.hp or 100
                local isActivelyFighting = false
                local retryAttackTimer = 0

                while isRunning do
                    nhk.sleep(50)
                    if not isRunning then break end

                    local target = nhk.getTargetStream({ client = CLIENT })
                    if target.hasTarget then
                        local currentHp = target.hp or 100
                        if currentHp < lastHp then
                            isActivelyFighting = true
                            lastHp = currentHp
                        end

                        if isActivelyFighting then
                            nhk.setStatusOverlay({
                                client = CLIENT,
                                name = "auto_hunt",
                                status = "Fighting",
                                detail = string.format("HP: %.0f%%", currentHp),
                                type = "action"
                            })
                        else
                            retryAttackTimer = retryAttackTimer + 1
                            if retryAttackTimer >= 30 then
                                nhk.pressKey({ client = CLIENT, key = ATTACK_KEY, silent = true })
                                retryAttackTimer = 0
                            end
                            nhk.setStatusOverlay({
                                client = CLIENT,
                                name = "auto_hunt",
                                status = "Engaging",
                                detail = string.format("HP: %.0f%% (Approaching)", currentHp),
                                type = "action"
                            })
                        end
                    else
                        break -- Target bar vanished -> mob dead
                    end
                end
                nhk.sleep(50)
            else
                nhk.sleep(50)
            end
        else
            nhk.sleep(80)
        end
    end
end)
```

### Example C: External Python Script Triggering NHK4 via HTTP Webhook
```python
import requests

# Trigger nhk.onWebhook({ route = "emergency-buff", ... })
resp = requests.post(
    "http://127.0.0.1:3088/api/webhook/emergency-buff",
    json={"client": 2, "keys": ["F1", "F2", "F3"]}
)
print(resp.json())
```

### Example D: Web Extraction + HTTP + Local JSON Persistence
```lua
nhk.onHotkey("home", function()
    -- 1. Extract data from a normal website open in Client 2
    nhk.webNavigate({ client = 2, url = "https://www.wikipedia.org/" })
    if nhk.webWaitFor({ client = 2, selector = "#searchInput", timeoutMs = 5000 }) then
        nhk.webType({ client = 2, selector = "#searchInput", text = "Rust (programming language)" })
        nhk.webClick({ client = 2, selector = "button[type=\"submit\"]" })
        if nhk.webWaitFor({ client = 2, selector = "#firstHeading", timeoutMs = 8000 }) then
            local title = nhk.webQuery({ client = 2, selector = "#firstHeading" })
            nhk.writeJson({
                path = "C:/Users/%USERNAME%/Documents/NHK4/web_result.json",
                data = { heading = title, url = nhk.webInfo({ client = 2 }).url }
            })
        end
    end
end)
```

### Example E: WASM Next-Scan + Read Loop
```lua
local hits = nil
nhk.onHotkey("insert", function()
    -- Press once when HP=100, again when HP=80 (update targetVal each time)
    local targetVal = 100
    hits = nhk.wasmScan({ client = 1, value = targetVal, type = "i32", offsets = hits })
    nhk.log("info", "WASM scan hits=" .. tostring(hits and #hits or 0))
end)
```

### Example F: Visual Node Mode JSON — Overlay Button & Overlay Toggle (ON/OFF)
```json
{
  "version": "4.0.0",
  "name": "Overlay Controls Example",
  "mode": "node",
  "nodes": [
    {
      "id": "trig_btn",
      "type": "trigger",
      "title": "Quick Buff Button",
      "position": { "x": 80, "y": 100 },
      "data": {
        "enabled": true,
        "triggerType": "overlay_input",
        "overlayInputType": "button",
        "triggerValue": "Quick Buff"
      }
    },
    {
      "id": "act_buff_key",
      "type": "key_press",
      "position": { "x": 380, "y": 100 },
      "data": { "targetClient": "2", "key": "F3", "holdMs": 60 }
    },
    {
      "id": "trig_tgl",
      "type": "trigger",
      "title": "Auto Mode Switch",
      "position": { "x": 80, "y": 300 },
      "data": {
        "enabled": true,
        "triggerType": "overlay_input",
        "overlayInputType": "toggle",
        "triggerValue": "Auto Mode"
      }
    },
    {
      "id": "var_on",
      "type": "var_set",
      "position": { "x": 380, "y": 240 },
      "data": { "varName": "auto_mode", "varType": "boolean", "operation": "set_true" }
    },
    {
      "id": "evt_on",
      "type": "emit_event",
      "position": { "x": 650, "y": 240 },
      "data": { "eventName": "AUTO_START" }
    },
    {
      "id": "var_off",
      "type": "var_set",
      "position": { "x": 380, "y": 380 },
      "data": { "varName": "auto_mode", "varType": "boolean", "operation": "set_false" }
    },
    {
      "id": "evt_off",
      "type": "emit_event",
      "position": { "x": 650, "y": 380 },
      "data": { "eventName": "AUTO_STOP" }
    }
  ],
  "connections": [
    { "fromNodeId": "trig_btn", "fromPort": "exec_out", "toNodeId": "act_buff_key", "toPort": "exec_in" },
    { "fromNodeId": "trig_tgl", "fromPort": "onTrue", "toNodeId": "var_on", "toPort": "exec_in" },
    { "fromNodeId": "var_on", "fromPort": "exec_out", "toNodeId": "evt_on", "toPort": "exec_in" },
    { "fromNodeId": "trig_tgl", "fromPort": "onFalse", "toNodeId": "var_off", "toPort": "exec_in" },
    { "fromNodeId": "var_off", "fromPort": "exec_out", "toNodeId": "evt_off", "toPort": "exec_in" }
  ],
  "variables": []
}
```

### Example 6: `[APP]` Game (Roblox) + YOLO-Seg `aiDetect` + Native `drawBatch` + Custom HTML HUD
Shows the exact safe pattern for `[APP]` DirectInput games: check `isWindowFocused`, use `scanMode = "balanced"` on `aiDetect`, draw polygon masks via `drawBatch` (`[APP]` Win32 transparent overlay), push status rows to a `createOverlay` HTML panel, and send foreground-safe clicks/drags.
```lua
local CFG = { client = 1, model = "roblox_seg_v2" }
local isRunning = false

-- Create independent FiveM-style HUD panel once (zero DWM shadow)
nhk.createOverlay({
    id = "app_hud",
    width = 260,
    height = 110,
    x = 20,
    y = 140,
    transparent = true,
    clickThrough = true,
    focusable = false,
    html = "<div style='padding:10px;background:rgba(13,19,32,0.88);border:1px solid rgba(255,255,255,0.12);border-radius:8px;color:#f1f5f9;font-family:sans-serif;font-size:12px;'><div><b>Status:</b> <span id='st'>Idle</span></div><div id='info' style='margin-top:4px;color:#94a3b8;'>Waiting...</div></div>",
    js = "window.nhkOverlay && window.nhkOverlay.onMessage(function(m){ if(m.data){ document.getElementById('st').textContent = m.data.status || ''; document.getElementById('info').textContent = m.data.info || ''; } });"
})

local function tick()
    if not isRunning or not nhk.isWindowFocused(CFG.client) then
        nhk.sendOverlay("app_hud", "update", { status = "Paused", info = "Focus Roblox window to run" })
        return
    end

    -- 1. aiDetect returns a 1-indexed array directly (#hits, hits[1])
    local hits = nhk.aiDetect({
        model = CFG.model,
        client = CFG.client,
        scanMode = "balanced",
        confidence = 0.45,
        iou = 0.45
    })

    local drawItems = {}
    if #hits > 0 then
        local best = hits[1]
        if best.polygon and #best.polygon >= 3 then
            table.insert(drawItems, { kind = "polygon", id = "target_seg", points = best.polygon, color = "#34d399", fill = "rgba(52,211,153,0.22)", durationMs = 400 })
        else
            table.insert(drawItems, { kind = "rect", id = "target_box", x = best.x, y = best.y, w = best.width, h = best.height, color = "#34d399", label = best.label, durationMs = 400 })
        end
        nhk.drawBatch({ client = CFG.client, clear = true, items = drawItems })
        nhk.sendOverlay("app_hud", "update", { status = "Locked", info = string.format("%s (%.0f%%)", best.label, best.confidence * 100) })
    else
        nhk.clearDraw(CFG.client)
        nhk.sendOverlay("app_hud", "update", { status = "Scanning", info = "No target detected" })
    end
end

nhk.onHotkey("HOME", function()
    isRunning = not isRunning
    if isRunning then
        nhk.setTimer({ name = "roblox_seg_tick", interval = 250, immediate = true, callback = tick })
    else
        nhk.killTimer("roblox_seg_tick")
        nhk.clearDraw(CFG.client)
        nhk.sendOverlay("app_hud", "update", { status = "Stopped", info = "Press HOME to start" })
    end
end)

nhk.onHotkey("END", function()
    isRunning = false
    nhk.killTimer("roblox_seg_tick")
    nhk.clearDraw(CFG.client)
    nhk.emergencyStop("User pressed END")
end)
```

---

## 2. Copy-Paste Prompt Templates for External AIs

### Prompt 1: Ask an AI to Write a New NHK4 Luau Script
> You are an expert Luau developer for **NHK4 (NodeHotKeyV4)**.
> Read the attached NHK4 Wiki (`AI_CONTEXT_BUNDLE.md` or the SDK reference) carefully.
>
> **Strict Rules:**
> 1. Only use real functions from the `nhk.*` SDK documented in the Wiki (`AI_CONTEXT_BUNDLE.md` & `02-Luau-SDK-Reference.md`). Never invent APIs.
> 2. Write **event-driven** code using `nhk.onHotkey`, `nhk.onEvent`, `nhk.onWebhook`, `nhk.onOverlayInput`, and named `nhk.setTimer` callbacks instead of infinite `while true` polling loops (use `nhk.wait` if yielding inside a sequence).
> 3. **Respect `[WEB]` vs `[APP]` Input Rules:** `[WEB]` (CDP) supports silent background input. `[APP]` DirectInput/3D games (such as Roblox) **ignore background messages & `fakeFocus`** — MUST use `nhk.focusPressKey` / `nhk.focusClick` (`focusMoveClick`), OR `client = "global"` + `windowClient` + `onlyWhenFocused = true` + `relative = true`, and `duration >= 150` + `steps >= 12` for 3D `nhk.mouseDrag`.
> 4. **Choose the Right Overlay:** Use `nhk.drawBatch` (`rect`/`circle`/`line`/`text`/`polygon`) for click-through overlays over **both `[WEB]` & `[APP]`**; move dense multi-line text/tables into `nhk.createOverlay` (once) + `nhk.sendOverlay`; never call `createOverlay` inside a timer loop or spam `drawText`.
> 5. **Vision & Memory Safety:** Treat `nhk.aiDetect(...)` return value as a **1-indexed array directly** (`#hits`, `hits[1]`, never `hits.detections`); pass `releaseFrame(frame.id)` after `captureFrame`, and `stopStream(client)` when stopping.
> 6. Keep all `nhk.log` messages in **English Pure ASCII**, expose user thresholds via `nhk.registerOverlayInput` (avoid hardcoded magic numbers), and bind toggle hotkeys to `"home"`, `"insert"`, or `"delete"` (never override `F1`–`F12` in-game keys).
> 7. Consult `09-Best-Practices-Pitfalls-And-AI-Studio.md` (Pros/Cons/Cautions/Do-Nots) whenever handling `[APP]` windows, YOLO-Seg polygons, or AI Training.
>
> **My Task:**
> [Describe what you want the script to do here, e.g., Client 1 attacks, Client 2 heals when HP < 75% and buffs every 5 minutes.]

### Prompt 2: Ask an AI to Connect an External App (Python/Node.js/Stream Deck) to NHK4
> Using the attached NHK4 REST & Webhook Wiki (`03-REST-API-Webhooks-And-Events.md`), write:
> 1. An external [Python / Node.js] client connecting to `http://127.0.0.1:3088` (`/api/webhook/...`, `/api/trigger/...`, `/api/overlay/input`, or `/api/signals/stream`).
> 2. The matching NHK4 Luau script using `nhk.onWebhook` / `nhk.onEvent` to execute the in-game actions on the specified client slot.

### Prompt 3: Ask an AI to Teach or Build a Visual Node Mode Workflow (Interactive Tutor & JSON Builder)
> You are an expert **NHK4 (NodeHotKeyV4) Visual Node Mode** instructor and workflow architect.
> Read `AI_CONTEXT_BUNDLE.md`, `07-Visual-Node-Mode-And-Connections.md`, and `05-Overlay-Input-And-MultiClient.md` carefully before answering.
>
> **Strict Rules:**
> 1. Only use real Node `type` values, `data` fields, and port names (`exec_out`, `exec_in`, `onTrue`, `onFalse`, etc.) documented in the Wiki. Never invent node types or fields.
> 2. Whenever keyboard keys are limited, ergonomic buttons are helpful, or hotkeys risk colliding with in-game shortcuts, proactively recommend **`Trigger` with `triggerType: "overlay_input"`** (`"button"` for one-shot triggers via `exec_out`, `"toggle"` for stateful ON/OFF switches via `onTrue`/`onFalse`).
> 3. Never bind `F1`–`F12` as bot toggle hotkeys, and never guess/hardcode missing client slot numbers or labels — ask or state explicit placeholders clearly.
> 4. Always teach step-by-step:
>    - **(a) Trigger & Architecture Reasoning:** Explain why you chose each trigger method and node.
>    - **(b) Wire Flow Diagram:** Draw clear wiring text (`[Node A] --(port)--> [Node B]`).
>    - **(c) Import-Ready Profile JSON:** Provide valid `mode: "node"` JSON ready for NHK4.
>
> **My Goal:**
> [Describe what workflow you want to learn or build, e.g., An Overlay Toggle to start/stop Client 2 party healing, plus an Overlay Button to cast buffs.]

### Prompt 4: Ask an AI to Act as an NHK4 App Guide & User Support Assistant
> You are the official **NHK4 (NodeHotKeyV4)** User Support & Onboarding Guide.
> Read `AI_CONTEXT_BUNDLE.md` and `08-App-UI-Buttons-And-Settings.md` carefully before answering.
>
> **Strict Rules:**
> 1. Cite **only** real tabs, buttons, modals, shortcuts, and settings documented in the Wiki (e.g., `Dashboard -> Client N -> ⚙ -> Browser [WEB] -> Reset Position`). Never invent menu names or features.
> 2. Clearly distinguish between **`Browser [WEB]`** mode (Chrome/Edge/Firefox via CDP; UA/Proxy needs browser restart) and **`App Window [APP]`** mode (`Pick Window` crosshair + `Attach`/`Detach` without closing `.exe`).
> 3. Mention exact defaults accurately when asked (e.g., Global Emergency Pause Hotkey = `END`, Web Port = `3088`, Ghost Mouse Jitter = `8000`–`25000` ms / `±12` px, Target URL Filter = `universe.flyff.com/play`).
> 4. Answer step-by-step clearly in the user's language (Thai or English) with short, practical navigation paths.
>
> **User Question:**
> [Paste user's question here, e.g., "Where do I enable Status Overlay?", "How do I change the END emergency pause key?", "How do I attach a Windows .exe game window?"]

