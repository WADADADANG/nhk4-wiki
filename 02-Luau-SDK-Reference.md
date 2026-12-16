# 02. Luau SDK Reference (`nhk.*` / `bot.*`)

All functions below are registered on the read-only global table `nhk` (aliased as `bot`).
Most functions support **Table Syntax** (`nhk.fn({ key = val })` — recommended) and **Positional Syntax** (`nhk.fn(arg1, arg2)`).

> **Target Modes Quick Legend (READ FIRST):**
> - **`[WEB]` (Browser Slot `1, 2, ...`):** Runs over Chrome DevTools Protocol (CDP). Keyboard, mouse, DOM, network, and screenshots work **100% in background** even when covered.
> - **`[APP]` (Desktop / 3D Game HWND Slot `1, 2, ...`):** DirectInput / RawInput games (such as **Roblox, Unity, Unreal**) **ignore background Win32 messages**. Use `nhk.focusPressKey` / `nhk.focusClick` (auto-focus + hardware SendInput + restore) OR `client = "global"` + `onlyWhenFocused = true`.
> - **`"global"` / `"0"` / `"os"`:** Sends real OS hardware input via `rdev` / Win32 SendInput (affects the foreground window and physical cursor).
>
> See also **[09. Best Practices, Pitfalls & AI Studio](09-Best-Practices-Pitfalls-And-AI-Studio.md)** for full architecture guides.

---

## Module 1: Events & Triggers (`events.rs`)

### `nhk.onHotkey(opts | key, callback)`
Registers a callback triggered when a physical/DOM hotkey is pressed.
- **Params:** `key` (or `hotkey`, string e.g. `"F1"`, `"1"`, `"SPACE"`, `"CTRL+1"`), `callback` (or `fn`, function)
- **Pros:** Zero-CPU hardware listener; reacts in 0 ms.
- **Cons:** Global OS hotkeys intercept matching keystrokes across the system when active.
- **Cautions:** Prefer `home`, `insert`, `delete`, `end`, or mouse side buttons (`mouse4`/`mouse5`) instead of overriding in-game skill bars (`F1`–`F12`).
- **Do-Nots:** Do NOT register duplicate conflicting handlers for the same hotkey across multiple loops without clear state guards.
```lua
nhk.onHotkey({ key = "INSERT", callback = function()
    nhk.log("info", "INSERT pressed")
end })
```

### `nhk.onEvent(opts | eventName, callback)`
Listens for internal cross-profile events emitted by `nhk.emitEvent` or `/api/trigger/{event_name}`. Event names are normalized to uppercase.
- **Params:** `event` (or `name`, `eventName`, string), `callback` (or `fn`, `function(payload)`)
- **Pros:** Decouples multiple profiles (e.g., DPS profile alerts Healer profile cleanly).
- **Cons:** Requires matching event names across profiles (`"BOSS"` == `"boss"`).
- **Cautions:** Keep callback work fast or offload delays into `nhk.setTimer` so event dispatch remains responsive.
- **Do-Nots:** Do NOT write an infinite blocking `while true` loop inside an `onEvent` callback without `nhk.wait`.

### `nhk.emitEvent(opts | eventName, [payload], [silent])` *(Alias: `nhk.emit`)*
Broadcasts a custom event with an optional JSON-serializable payload to all active profiles (Luau & Visual Node).
- **Params:** `event` (or `name`, `eventName`), `payload` (any Lua value/table, optional), `silent` (bool, default `false`)
- **Pros:** Bridges Luau Code profiles and Visual Node profiles seamlessly.
- **Cons:** One-way fire-and-forget broadcast (does not return subscriber results).
- **Cautions:** Pass `silent = true` if emitting frequently so logs stay clean; `payload` must be JSON-serializable (no functions/userdata).
- **Do-Nots:** Do NOT emit events inside a recursive `onEvent` handler for the same event name (infinite event storm).

### `nhk.onWebhook(opts | route, callback)`
Registers an inbound HTTP webhook listener at `GET/POST http://127.0.0.1:3088/api/webhook/{route}`. Route slugs are lowercased.
- **Params:** `route` (or `slug`, `path`, `name`), `callback` (or `fn`, `function(payload)`)
- **Pros:** Enables Stream Deck, Python, Node.js, or external services to trigger Luau functions directly.
- **Cons:** Only active while the NHK4 server & profile are running.
- **Cautions:** Sanitize/validate fields inside `payload` before acting on them.
- **Do-Nots:** Do NOT expose port `3088` publicly on untrusted networks without firewall protection.

### `nhk.registerOverlayInput(opts)` *(Alias: `nhk.registerInput`)*
Registers a live UI control in the NHK4 Status Overlay and syncs its value to `engine.variables_map`.
- **Params:** `name` (or `ref`, `id`), `text` (or `label`, `title`), `type` (`"button"`/`"btn"`, `"number"`, `"boolean"`/`"bool"`, `"string"`/`"text"`), `default` (or `defaultValue`), `min`, `max`, `step`, `client` (or `slot`), `group` (collapsible cross-profile group name), `order` (integer sort priority), `onChange` (or `callback`, optional `function(newValue)`)
- **Returns:** `boolean` (`true`)
- **Pros:** Eliminates hardcoded delays/thresholds; persists existing user edits in `variables_map` across reloads.
- **Cons:** Requires `enableOverlay = true` for visible user interaction.
- **Cautions:** Use unique `name` keys across profiles unless you intentionally want two profiles to share one control.
- **Do-Nots:** Do NOT re-call `registerOverlayInput` inside a recurring timer — call once at script top-level.

### `nhk.onOverlayInput(opts | name, callback)` *(Alias: `nhk.onInput`)*
Subscribes to changes on a registered overlay input. Immediately invokes `callback(currentValue)` if a value already exists.
- **Params:** `name` (or `ref`, `id`), `callback` (or `fn`, `function(value)`) -> `boolean`
- **Pros:** Reactive updates with instant initial sync on startup.
- **Cons:** Fires immediately if `variables_map[name]` already exists (ensure state variables referenced inside `callback` are initialized first).
- **Cautions:** Define local state before subscribing to `onOverlayInput`.
- **Do-Nots:** Do NOT assume `val` type without converting (`tostring` / `tonumber`) if the input `type` changes.

---

## Module 2: Input, Mouse, Focus Input & Client Config (`input/`, `client/config.rs`)

### `nhk.pressKey(opts | client, key, [holdMs], [silent])`
Sends a key press + release via CDP (on `[WEB]`) or OS hardware `rdev` (on `"global"`).
- **Params:** `client` (or `target`, `targetClient`: `1`, `"1,2"`, `"all"`, `"global"`), `key` (string), `hold` (or `holdMs`, `delay`, default `50`), `silent` (bool, default `false`) -> `boolean`
- **Pros:** True background delivery on `[WEB]` slots even when windows are covered; zero-lag hardware delivery with `client = "global"`.
- **Cons:** `[APP]` games using DirectInput/RawInput (Roblox, Unity, Unreal) **ignore** background slot messages from `pressKey(1, ...)`.
- **Cautions:** For `[APP]` games that do not support background input, use `nhk.focusPressKey(...)` or pass `client = "global"` after verifying `nhk.isWindowFocused(slot)`.
- **Do-Nots:** Do NOT expect `nhk.pressKey(1, "E")` to work while Roblox is minimized or unfocused.

### `nhk.holdKey(opts | client, key, [mode], [silent])`
Holds, releases, or toggles a key on target client(s).
- **Params:** `client`, `key`, `mode` (or `action`: `"toggle"` default, `"hold"`/`"down"`/`"press"`/`"on"`/`"true"`, `"release"`/`"up"`/`"off"`/`"false"`), `silent` (bool) -> `boolean` (`true` if now held, `false` if released)
- **Pros:** Ideal for sustained movement (`"w"`), sprint (`"shift"`), or crouch holds.
- **Cons:** A held OS `"global"` key stays down until explicitly released or `emergencyStop()` runs; `[APP]` DirectInput requires foreground focus.
- **Cautions:** Always pair explicit `"down"` with `"up"` in cleanup/stop handlers (and bind `emergencyStop` as failsafe).
- **Do-Nots:** Do NOT hold movement keys (`"w"`) in `"global"` mode without releasing on stop or window unfocus.

### `nhk.forwardKey(opts | targets, key, [isDown], [trigger], [silent])`
Forwards a held physical key state (`isDown` press/release) to target clients in real time.
- **Params:** `targets` (or `target`, `client`, default `"all"`), `key` (string), `isDown` (bool, optional), `trigger` (string, optional), `silent` (bool) -> `boolean`
- **Pros:** Low-latency multi-client key mirroring (1 physical press -> N `[WEB]` windows).
- **Cons:** Only mirrors reliably in background to `[WEB]` (CDP) slots.
- **Cautions:** Avoid forwarding keys into `"global"` recursively or you may trigger a key-feedback loop.
- **Do-Nots:** Do NOT include `"global"` in `targets` when forwarding a key that triggers itself.

### `nhk.mouseClick(opts | client, [button], [action], [x], [y], [holdMs], [silent])` *(Alias: `nhk.mouseMoveClick`)*
Dispatches a mouse click to a `[WEB]` client via CDP or to host OS hardware (`"global"` / `"0"` / `"os"`).
- **Params:**
  - `client` (or `target`, `targetClient`, default `"global"`)
  - `button` (or `btn`: `"left"` default, `"right"`, `"middle"`)
  - `action` (or `clickType`, `mode`: `"single"` default, `"double"`, `"down"`, `"up"`)
  - `x`, `y` (pixel or percentage string like `"50%"`, optional; if omitted on `"global"`, clicks at current cursor)
  - `rx`, `ry` (normalized ratio `0.0..1.0`, optional)
  - `relative` (or `clientRelative`, bool; defaults `true` for client slots, `false` for `"global"`)
  - `windowClient` (or `windowSlot`, `slot`: reference window HWND for relative/rx/ry coords)
  - `onlyWhenFocused` (or `requireFocus`, bool, default `false`)
  - `hold` (or `holdMs`, default `25`), `overlay` (or `showOverlay`, bool), `silent` (bool)
- **Returns:** `boolean`
- **Pros:** Supports pixels, `"50%"` strings, `rx`/`ry` ratios, window-relative mapping, and `onlyWhenFocused` safety gate.
- **Cons:** Background slot clicks work on `[WEB]` (CDP); `[APP]` DirectInput games ignore non-focused slot clicks.
- **Cautions:** When targeting `[APP]` in `"global"` mode, ALWAYS set `windowClient = 1, onlyWhenFocused = true, relative = true` so clicking stops immediately if you alt-tab away.
- **Do-Nots:** Do NOT run `"global"` clicks on an interval timer without `onlyWhenFocused = true` (it will click your desktop or IDE when unfocused).

### `nhk.autoClick(opts | [button], [cps], [toggle])` *(in `input/autoclicker.rs`)*
Starts, stops, or toggles a native microsecond-precision hardware auto-clicker loop (`1..250` CPS).
- **Params:** `button` (or `btn`: `"left"` default, `"right"`, `"middle"`), `cps` (`1..250`, default `50`) OR `interval` / `intervalMs`, `hold` / `holdMs` (optional), `toggle` (bool, default `true`), `action` (or `mode`: `"toggle"` default, `"start"`/`"on"`, `"stop"`/`"off"`), `name` (timer key suffix, default `"AutoClicker"`), `silent` (bool) -> `boolean`
- **Returns:** `boolean` (`true` if active, `false` if stopped)
- **Pros:** Runs in native Tokio microseconds — razor-steady CPS with zero Luau VM overhead.
- **Cons:** Sends real OS hardware clicks at the current cursor position (affects whichever window is focused under the cursor).
- **Cautions:** Pair with `nhk.isWindowFocused(slot)` or keep the cursor over the game; stays active until toggled off or `emergencyStop()`.
- **Do-Nots:** Do NOT crank `cps` above what your game accepts (250 CPS can freeze older UI threads); usually `15..60` CPS is optimal.

### `nhk.mouseMove(opts | target, x, y)` *(in `input/mouse_move.rs`)*
Moves the mouse cursor to `(x, y)` (or `rx`/`ry` ratio), resolving `relative` coordinates against `windowClient` (or `client`) bounds when attached.
- **Params:** `client` / `target` (default `"global"`), `x`/`y` or `rx`/`ry`, `relative` (bool; default `true` for client slots, `false` for `"global"`), `windowClient` / `windowSlot` -> `boolean`
- **Pros:** Essential for hover-before-click mechanics (e.g., game tooltips, hover outlines before `isMonsterHovered`).
- **Cons:** Moves physical cursor in `"global"` / `[APP]` mode.
- **Cautions:** Add a brief `nhk.wait({ ms = 25 })` after `mouseMove` before sampling hover state (`isMonsterHovered`) or clicking so the game renders the hover frame.
- **Do-Nots:** Do NOT assume fixed screen pixels work across displays — use `windowClient = 1, relative = true` with `rx`/`ry`.

### `nhk.mouseDrag(opts | client, button, fromX, fromY, toX, toY, [duration], [steps])` *(in `input/mouse_move.rs`)*
Presses `button`, interpolates mouse movement smoothly across `steps` over `duration` ms, and releases.
- **Params:** `client` / `target` (default `"global"`), `button` / `btn` (`"left"` default, `"right"`, `"middle"`), `fromX`/`x1`/`startX`, `fromY`/`y1`/`startY`, `toX`/`x2`/`endX`, `toY`/`y2`/`endY` (or `fromRx`, `fromRy`, `toRx`, `toRy`), `relative` (bool), `onlyWhenFocused` / `requireFocus` (bool), `windowClient` / `slot`, `duration` / `durationMs` (default `200` ms), `steps` (default `15`) -> `boolean`
- **Pros:** Smooth enough for 3D camera rotation (Right-Drag), sliders, map panning, and inventory drag-and-drop.
- **Cons:** User cannot move the physical mouse cleanly while a `"global"` drag is in progress.
- **Cautions:** Set `onlyWhenFocused = true` and `windowClient = slot` for `[APP]` games; keep `duration >= 150` ms and `steps >= 12` for 3D camera rotation.
- **Do-Nots:** Do NOT set `steps = 1` on 3D camera drags (Roblox/3D engines ignore instantaneous teleports).

### `nhk.focusClick(opts | client, [button], [x], [y])` *(Alias: `nhk.focusMoveClick`)*
Temporarily focuses an `[APP]` OS window, sends an OS hardware mouse click at target coords, and optionally restores previous focus & cursor position (falls back to CDP on `[WEB]`).
- **Params:** `client` / `target` / `targetClient`, `button` (default `"left"`), `action` (`"single"`, `"double"`, `"down"`, `"up"`), `x`/`y` or `rx`/`ry`, `relative` (default `true`), `hold` (default `25`), `restoreFocus` / `restore` (default `true`), `silent` (bool) -> `boolean`
- **Pros:** Reliable background-safe workaround for `[APP]` games like Roblox while you browse or work in another window.
- **Cons:** Briefly switches foreground focus and cursor for ~40–70 ms per call.
- **Cautions:** Avoid calling at >10 Hz while multitasking; check `getWindowInfo(client)` to confirm the app is not minimized.
- **Do-Nots:** Do NOT call `focusClick` on an unattached slot (`client = 0` returns `false`).

### `nhk.focusPressKey(opts | client, key, [holdMs], [restoreFocus], [silent])`
Temporarily focuses an `[APP]` OS window, sends a Hardware ScanCode key press + release, and restores previous focus (falls back to CDP on `[WEB]`).
- **Params:** `client` / `target` / `targetClient`, `key` (string, supports combos like `"CTRL+1"`), `hold` / `holdMs` / `delay` (default `60` ms), `restoreFocus` / `restore` (default `true`), `silent` (bool, default `false`) -> `boolean`
- **Pros:** Makes skills, interact keys (`"E"`), and hotbar presses work reliably on DirectInput / Roblox windows.
- **Cons:** Briefly activates the target window when `restoreFocus = true`.
- **Cautions:** For combos like 3 rapid keys in one focus switch, prefer `saveFocus()` -> `focusWindow()` -> inputs -> `restoreFocus()` instead of 3 separate `focusPressKey` calls.
- **Do-Nots:** Do NOT call on minimized `[APP]` windows.

### Client & Global Config Inspection (`client/config.rs`)
- **`nhk.getClientInfo(client)`** -> `{ slot, alias, online, paused, mode, browser, url, proxy, userAgent, appTarget?, bounds? } | nil`
- **`nhk.getClients()`** -> `table[]` *(Array of `getClientInfo` tables for all configured `clientSlots`)*
- **`nhk.getGlobalConfig()`** -> `{ activeProfile, activeProfiles, clientSlots, disabledClients, suspendHotkey, targetUrlKeyword, enableOverlay, enablePipOverlay, gpuAcceleration, webPort }`
- **Pros:** Lets scripts adapt dynamically to Dynamic Client Slots (`mode == "web"` vs `"app"`, `online`, `bounds`) without hardcoding slot counts.
- **Cons:** Config snapshots reflect saved state; for live HWND pixel size use `nhk.getWindowInfo(client)`.
- **Cautions:** Because slots never auto-reindex, a slot index may have gaps (`1, 3`); always iterate `nhk.getClients()` or check `info.online`.
- **Do-Nots:** Do NOT assume `slot == 1` is always `[WEB]` — inspect `info.mode` if supporting both `[WEB]` and `[APP]`.

---

## Module 3: Timing & Timers (`flow/`)

### `nhk.wait(opts | ms)` *(Alias: `nhk.sleep`)*
Async non-blocking sleep. Resets the VM instruction counter and aborts immediately with `ERR_ENGINE_STOPPED` when the engine stops or suspends.
- **Params:** `ms` (or `duration`, `delay`), `jitter` (optional random +/- ms)
- **Pros:** Non-blocking coroutine yield; resets the 200,000-instruction watchdog safely; respects Emergency Stop instantaneously.
- **Cons:** Delays the current callback sequentially (multiple `wait` calls in one callback pause that coroutine).
- **Cautions:** Use `jitter` (e.g. `25..60` ms) to avoid robotic fixed timing patterns.
- **Do-Nots:** Do NOT use `while true do end` without calling `nhk.wait(...)`.

### `nhk.setTimer(opts | callback, interval, [times], [name], [jitter], [immediate], [toggle])`
Creates a named MTA:SA-style non-blocking recurring or one-shot timer.
- **Params:** `callback` / `fn`, `interval` (ms), `times` / `repeat` / `repeatCount` / `count` (`0` = infinite, `1` = one-shot, `N` = N times), `name` (optional string ID), `jitter` (optional ms), `immediate` (bool), `toggle` (bool) -> `timerId` (`string` or `false` if toggled OFF)
- **Pros:** Replaces polling `while true` loops cleanly; `toggle = true` makes hotkey start/stop trivial; auto-cleaned on profile stop.
- **Cons:** Concurrent timer callbacks share the profile VM state (`variables` must be reasoned about cleanly).
- **Cautions:** Always provide a descriptive `name` (e.g. `"farm_loop"`) so re-triggering replaces or toggles cleanly instead of spawning duplicate ghost timers!
- **Do-Nots:** Do NOT spawn anonymous `setTimer` inside another `setTimer` tick without `name` or `times = 1` (exponential timer leak).

### `nhk.killTimer(timerId | opts)` / `nhk.isTimer(timerId | opts)` / `nhk.resetTimer(timerId | opts)`
- **`nhk.killTimer(id)`**: Cancels an active timer immediately by ID/name.
- **`nhk.isTimer(id)`** -> `boolean`: Checks if a timer is currently running.
- **`nhk.resetTimer(id)`** -> `boolean`: Signals an active timer via its event-driven watch channel to restart its countdown immediately without destroying it.
- **Pros:** Zero-polling instant timer control; `resetTimer` prevents redundant skill casts right after manual casts.
- **Cons:** Only sees timers registered inside the current profile namespace (timers are profile-scoped).
- **Cautions:** Always verify exact timer `name` matches between `setTimer`, `isTimer`, `resetTimer`, and `killTimer`.
- **Do-Nots:** Do NOT destroy & recreate timers every tick when `resetTimer(name)` suffices.

---

## Module 4: Shared Variables (`state_vars.rs`)

Variables are shared across all active Luau & Visual Node profiles via `engine.variables_map`.
- **`nhk.getVar(opts | name, [default])`** -> Value (`number`, `boolean`, `string`, `table`, or `nil`)
- **`nhk.setVar(opts | name, value, [silent])`** -> Coerced value
- **`nhk.toggleVar(opts | name, [silent])`** -> New `boolean`
- **`nhk.addVar(opts | name, [delta], [silent])`** -> New `number` (`delta` default `1`)
- **Pros:** Instant in-memory state sharing between independent Luau scripts and Visual Node graphs; zero disk overhead.
- **Cons:** Cleared on full app restart (ephemeral in-memory store).
- **Cautions:** Namespace/prefix shared keys (e.g., `"rm_buffing"` instead of `"flag"`) to prevent collisions across active profiles; pass `default` on `getVar`.
- **Do-Nots:** Do NOT rely on `setVar` for permanent save files — use `nhk.writeJson` / `nhk.readJson` for persistence.

---

## Module 5: Client & Window Management (`client/`)

| Function | Aliases | Params | Returns |
| :--- | :--- | :--- | :--- |
| `nhk.launchClient` | `launch` | `client` / `slot` (number) | `boolean` |
| `nhk.closeClient` | `close`, `stop` | `client` / `slot` (number, `"1,2"`, or `"all"`) | `boolean` |
| `nhk.closeAllClients` | - | *(none)* | `boolean` |
| `nhk.isClientOnline` | - | `client` / `slot` (or `"global"`) | `boolean` |
| `nhk.saveFocus` | - | *(none)* | `hwnd` (`u64`) |
| `nhk.restoreFocus` | - | `hwnd` (`u64`) | `boolean` |
| `nhk.focusWindow` | - | `client` / `slot` / `hwnd` | `boolean` |
| `nhk.fakeFocus` | - | `client` / `slot` | `boolean` |
| `nhk.isWindowFocused` | - | `client` / `slot` | `boolean` |
| `nhk.getWindowInfo` | `getWindowState` | `client` / `slot` | `{ online, hwnd, isFocused, isMinimized, x, y, width, height, clientX, clientY, clientWidth, clientHeight }` |
| `nhk.setStatusOverlay` | `setStatus` | `{ client, name, status, detail, type, icon }` | `boolean` |
| `nhk.clearStatusOverlay` | `clearStatus` | `[{ client, names }]` (no args = clear all) | `boolean` |

- **Pros:** Full programmatic lifecycle, focus guard (`isWindowFocused`), window geometry (`clientX`, `clientY`, `clientWidth`, `clientHeight`), and Status Overlay badges.
- **Cons:** `fakeFocus` (`WM_SETFOCUS`) only tricks basic Win32 apps — DirectInput games (Roblox) ignore fake focus; `focusWindow` forces OS foreground switch.
- **Cautions:**
  - Always check `info.online and not info.isMinimized` before computing coordinates or clicking `[APP]` windows.
  - Pair `local prev = nhk.saveFocus(); nhk.focusWindow(1); ...; nhk.restoreFocus(prev)` for multi-step `[APP]` interactions.
  - Wait ~20–40 ms after `focusWindow` before sending `"global"` inputs so Windows completes activation.
- **Do-Nots:**
  - Do NOT pass `0` to `restoreFocus(0)` expecting something — check `prev ~= 0`.
  - Do NOT rely on `fakeFocus` for Roblox or Unreal/Unity games; use `focusClick` / `focusPressKey` instead.

---

## Module 6: Utilities, Storage, Clipboard, Audio, Webhooks & Custom Overlays (`utils/`)

### `nhk.log(...)`
Writes a message to the NHK4 log stream.
- **Table / Positional:** `nhk.log({ message = "...", level = "info", silent = false })` | `nhk.log("info", "Hello")` | `nhk.log("Hello")`
- **Levels:** `"action"`, `"info"`, `"system"`, `"warn"`, `"error"`, `"log"`, `"success"`
- **Pros:** Appears live in Launcher Logs & SSE streams.
- **Cons:** High-frequency `nhk.log` inside fast loops spams UI logs and disk files.
- **Cautions:** **Always write `nhk.log` messages in Pure English ASCII** (never Thai or OS emojis) for clean terminal compatibility.
- **Do-Nots:** Do NOT spam `nhk.log` every 20 ms tick without gating changes or `silent = true`.

### `nhk.playSound(opts | sound, [volume])` & `nhk.speakTts(opts | text, [voice])` *(TTS: Pro)*
- `playSound`: Plays local audio from `public/sounds/` (`sound`/`file`/`name`, `volume` `0..100` or `0.0..1.0`).
- `speakTts`: Async Edge Neural TTS (`text`/`msg`, `voice` default `"th-TH-PremwadeeNeural"`, `silent`).
- **Pros:** Instant audio alerts (`rodio` native playback, zero PowerShell popups).
- **Cons:** `speakTts` requires Pro license + internet access to Microsoft Edge TTS; `playSound` needs the file present in `public/sounds/`.
- **Cautions:** Throttle alerts (cooldown 3–10 s) so multiple triggers don't overlap audio tracks.
- **Do-Nots:** Do NOT call `speakTts` inside tight loops.

### `nhk.sendWebhook(opts | url, [message], [image])` & `nhk.httpRequest(opts | url, [method], [body])`
- `sendWebhook`: Async HTTP POST (JSON, plain text, or multipart image upload via `image` / `imagePath` / `file`).
- `httpRequest` *(Feature: `http_client`)*: Full HTTP (`GET`, `POST`, `PUT`, `DELETE`, `PATCH`), `headers`, `body` (table auto-JSON), `timeoutMs` (default `10000`) -> `{ status, ok, body, json?, error? }`.
- **Pros:** Clean Discord notifications with screenshots + REST integration without `os.execute("curl")`.
- **Cons:** Network requests wait on remote server latency (up to `timeoutMs`).
- **Cautions:** Always check `res and res.ok` on `httpRequest`; run slow HTTP calls outside time-critical vision loops.
- **Do-Nots:** Do NOT hardcode sensitive webhook URLs or API tokens when sharing scripts; never call synchronous `httpRequest` every 50 ms frame.

### `nhk.getClipboard()` / `nhk.setClipboard(opts | text)` & File Storage (`storage.rs`)
- Clipboard: `nhk.getClipboard() -> string` | `nhk.setClipboard({ text }) -> boolean` (UTF-8 text).
- Files: `nhk.writeFile({ path, content, append? })`, `nhk.readFile({ path }) -> string | nil`, `nhk.writeJson({ path, data, pretty? })`, `nhk.readJson({ path }) -> any | nil`.
- **Pros:** Sanctioned replacement for sandbox-blocked `io.*`; automatically creates missing parent folders; supports `%USERNAME%` and `~`.
- **Cons:** Disk I/O takes milliseconds and overwrites files unless `append = true`.
- **Cautions:** Keep in-memory cache and save `writeJson` only when state changes (not every tick).
- **Do-Nots:** Do NOT attempt `io.open` or `os.execute` (blocked by Luau sandbox).

### `nhk.emergencyStop([opts | reason])`
Immediately halts the engine (or scoped client/profile/node) and releases held keys.
- **Params:** `reason` / `message`, `scope` (`"all"` default), `client`, `node_id` / `nodeId`, `profile` / `profile_name`
- **Pros:** Instant kill-switch safety across timers, hotkeys, auto-clicker, and overlays.
- **Cons:** Stops all active loops in the target scope immediately.
- **Cautions:** Every profile should bind a dedicated hotkey (e.g., `F12`) to `emergencyStop`.
- **Do-Nots:** Do NOT forget to specify `reason` in Pure ASCII English for clear audit logs.

### Custom HTML/CSS/JS Overlays (`custom_overlay.rs`)
Independent floating transparent desktop HUD windows (FiveM NUI style) with 2-way Luau <-> HTML/JS messaging.
- **`nhk.createOverlay(id, htmlOrOpts)`** / **`nhk.createOverlay({ id, html, css?, js?, title?, width?, height?, x?, y?, transparent?, alwaysOnTop?, clickThrough?, focusable?, physical?, shadow?, reload? })`** -> `boolean`
  - `shadow` (default `false`): Borderless transparent overlay with zero grey DWM shadow.
  - `clickThrough` (`ignoreCursorEvents`, default `false`): Mouse clicks pass straight through to the game window.
  - `focusable` (default `true`): Set `false` for `WS_EX_NOACTIVATE` non-stealing HUDs.
  - `physical` (default `false`): Set `true` to match physical screen pixels from `getWindowInfo`.
  - `reload` (optional bool): Skips page reload when only bounds change.
- **`nhk.sendOverlay(id, event, data?)`** -> `boolean`: Sends `{ id, event, data }` to JS (`window.nhkOverlay.onMessage(fn)` or `nhk-message` listener).
- **`nhk.onOverlayMessage(id, callback)`** -> `boolean`: Receives `{ id, event, data }` from JS `window.nhkOverlay.send(event, data)`.
- **`nhk.closeOverlay(id)`** -> `boolean`: Closes the custom overlay window.
- **Pros:** Best place for rich telemetry tables, multi-line reports, and interactive HTML panels without covering game objects.
- **Cons:** `focusable = true` steals focus when clicked; each overlay runs a WebView window.
- **Cautions:** Create once at script startup (auto-closes on script stop); built-in close button (`X`) already exists on non-click-through overlays.
- **Do-Nots:** Do NOT call `createOverlay` repeatedly in a timer loop — call `sendOverlay` to push data updates.

---

## Modules 7, 8, 9: Vision, Party, Monster, Target, Primitives & AI Vision (`vision/`)

Full parameter schemas, return tables, and **Pros / Cons / Cautions / Do-Nots** for all Vision APIs are documented in **[04. Vision, Party & Monster Target](04-Vision-Party-And-Monster-Target.md)**. Quick index of all 42 registered Vision APIs:
- **Screen Capture & RAM Stream (`screenshot.rs`, `frame.rs`, `ram_buffer.rs`):** `nhk.startStream`, `nhk.stopStream`, `nhk.takeScreenshot`, `nhk.takeDesktopScreenshot`, `nhk.captureFrame`, `nhk.releaseFrame`, `nhk.snapToRam`, `nhk.getRamSnaps`, `nhk.saveRamSnaps`, `nhk.clearRamSnaps`
- **Pixel, Color Grid, Template & OCR (`pixel.rs`, `color_grid.rs`, `template.rs`, `ocr.rs`):** `nhk.getPixel`, `nhk.findColor`, `nhk.countColor`, `nhk.findRowBar`, `nhk.compareRegion`, `nhk.scanColorGrid`, `nhk.findImage`, `nhk.saveFrame`, `nhk.ocrRegion`
- **Game HUD, Party, Monster & Minimap (`party.rs`, `monster.rs`, `monster_body.rs`, `hover.rs`, `target.rs`, `char_status.rs`, `minimap.rs`):** `nhk.scanParty`, `nhk.partyHeal`, `nhk.partyBuffNext`, `nhk.selectPartySlot`, `nhk.scanMonsters`, `nhk.scanMonstersStream`, `nhk.targetMonster`, `nhk.findMonsterBody`, `nhk.findMonsterBodies`, `nhk.isMonsterHovered`, `nhk.getTarget`, `nhk.getTargetStream`, `nhk.scanCharStatus`, `nhk.scanCharStatusStream`, `nhk.setMapAnchor`, `nhk.getMapDrift`, `nhk.clearMapAnchor`
- **AI ONNX Vision & Dataset Capture (`ai.rs`):** `nhk.aiStatus`, `nhk.aiListModels`, `nhk.aiLoadModel`, `nhk.aiUnloadModel`, `nhk.aiDetect`, `nhk.aiCaptureSample`

---

## Module 10: Web DOM, Native Vector Draw, Network & WASM (`web/`) *(Feature: `web_dom`)*

> **When to use Web DOM vs Vision vs Vector Draw:**
> - `webEval`, `webQuery`, `webWaitFor`, `webClick`, `webType` operate ONLY on **HTML DOM elements** inside `[WEB]` tabs (not inside `<canvas>`/`WebGL` or `[APP]` games).
> - `drawRect`, `drawCircle`, `drawLine`, `drawText`, `drawPolygon`, `drawBatch`, `setDrawVisible`, `clearDraw` work on **BOTH `[WEB]` (CDP `<canvas>`) and `[APP]` (Native Win32 Click-Through Overlay with zero DWM shadow)**!

### Web DOM Extraction & Control (`web/dom.rs`)
- **`nhk.webEval({ client, js })`** -> `any`: Runs JS inside tab via CDP `Runtime.evaluate` (awaits Promises) and converts JSON to Luau values.
- **`nhk.webQuery({ client, selector, attr?, all? })`** -> `string | string[] | nil`: Reads `innerText` (or attribute like `"value"`, `"href"`, `"src"`, `"innerHTML"`).
- **`nhk.webWaitFor({ client, selector, timeoutMs? })`** -> `boolean`: Event-driven `MutationObserver` wait (default `5000` ms).
- **`nhk.webClick({ client, selector })`** -> `boolean`: Scrolls element into view, focuses, and invokes `.click()`.
- **`nhk.webType({ client, selector, text, clear? })`** -> `boolean`: Sets input/textarea value via native setters + fires `input`/`change` events (React/Vue safe).
- **`nhk.webInfo({ client })`** -> `{ url, title } | nil`
- **`nhk.webNavigate({ client, url })`** -> `boolean`: Navigates `[WEB]` tab to `http://` or `https://`.
- **Pros:** Instant, zero-vision reliability on HTML menus, React/Vue dashboards, and tables without moving your mouse.
- **Cons:** Blind inside `<canvas>`/WebGL games and invalid on `[APP]` desktop windows.
- **Cautions:** Prefer `nhk.webWaitFor` before `webClick` / `webType` after navigation or modal opens.
- **Do-Nots:** Do NOT use `webClick` expecting it to click inside Flyff WebGL canvas or Roblox `[APP]`; keep `webEval` return values JSON-serializable (no DOM node refs).

### Native Vector Draw Overlay (`web/draw.rs`) — `[WEB]` & `[APP]`
Click-through vector overlay (`durationMs` defaults to `1500` ms; pass `0` for persistent by `id`):
- **`nhk.drawRect({ client, x, y, w|width, h|height, color?, thickness?, fill?, label?, dashed?, durationMs?, id? })`** -> `boolean`
- **`nhk.drawCircle({ client, x, y, r|radius, color?, thickness?, fill?, label?, dashed?, durationMs?, id? })`** -> `boolean`
- **`nhk.drawLine({ client, x1, y1, x2, y2, color?, thickness?, dashed?, durationMs?, id? })`** -> `boolean`
- **`nhk.drawText({ client, x, y, text, color?, size?, bg?, durationMs?, id? })`** -> `boolean`
- **`nhk.drawPolygon({ client, points, color?, fill?, thickness?, dashed?, label?, durationMs?, id? })`** -> `boolean` *(Draws closed polygon from >= 3 points `{ { x, y }, ... }` — works directly with YOLO-Seg `det.polygon`)*
- **`nhk.drawBatch({ client, clear?, visible?, items: [{ kind, ... }] })`** -> `number` *(Draws multiple `"rect"` / `"circle"` / `"line"` / `"text"` / `"polygon"` shapes in one call)*
- **`nhk.setDrawVisible(client, visible)`** / **`nhk.setDrawVisible({ client, visible })`** -> `boolean`
- **`nhk.clearDraw(client, id?)`** / **`nhk.clearDraw({ client, id? })`** -> `boolean`
- **Pros:** True click-through transparent vector rendering across both `[WEB]` and `[APP]`; ideal for live AI detection boxes & YOLO-Seg masks.
- **Cons:** Calling individual `drawRect` / `drawPolygon` 20+ times per frame causes flicker and IPC overhead.
- **Cautions:** Always group frame shapes into one `nhk.drawBatch({ client = 1, clear = true, items = ... })` call; check `points` has `>= 3` vertices for `drawPolygon`.
- **Do-Nots:** Do NOT render long multi-line telemetry dashboards with `drawText` on the game screen — move dense text to `nhk.createOverlay`. Do NOT forget `nhk.clearDraw(client)` on stop.

### Opt-In CDP WebSocket / Network Capture (`web/network.rs`) & WASM Inspector (`web/wasm.rs`)
- Network: `nhk.netStart({ client })`, `nhk.netPoll({ client, limit? })`, `nhk.netStop({ client })`.
- WASM: `nhk.wasmEnable({ client, reload? })`, `nhk.wasmDisable({ client })`, `nhk.wasmInfo({ client })`, `nhk.wasmScan({ client, value?, type?, compare?, tolerance?, index?, offsets?, maxResults? })`, `nhk.wasmRead({ client, offset, type?, length?, index? })`.
- **Pros:** Zero startup overhead when unused (pure opt-in); exposes internal WebGL game values & WS events without OCR.
- **Cons:** Applies strictly to `[WEB]` Chromium tabs; `wasmEnable` requires `reload = true` if WebAssembly module already initialized before arming.
- **Cautions:** Drain `netPoll` periodically so the 512-event ring buffer never overflows; always clean up with `netStop` / `wasmDisable` when finished.
- **Do-Nots:** Do NOT expect `netStart` or `wasmScan` to inspect `[APP]` native `.exe` desktop processes.

---

## Module 11: Windows Desktop App UI Automation (`app/`) *(Feature: `app_uia`)*

Allows scripts to inspect and automate **standard Win32 / WPF / UWP Windows desktop applications** (Calculator, Notepad, game launchers, forms) via Windows `IUIAutomation`.
- **`nhk.appListWindows({ filter? })`** -> `table[]` (`{ hwnd, pid, title, processName, className, rect = { x, y, w, h } }`)
- **`nhk.appReadText({ hwnd?, title?, process?, controlType?, name?, maxDepth?, maxResults? })`** -> `table[] | nil` (`{ name, value, controlType, automationId, rect }`)
- **`nhk.appClickControl({ hwnd?, title?, process?, name?, automationId?, controlType?, maxDepth? })`** -> `boolean` (invokes `InvokePattern`, falling back to clicking center rect)
- **Pros:** Reads exact labels/values and clicks standard UI buttons reliably in background without OCR or cursor hijacking.
- **Cons:** Cannot inspect custom-drawn GPU canvases inside DirectX / OpenGL / Vulkan / Roblox 3D games.
- **Cautions:** Keep `maxDepth` (default `6`) bounded on massive Electron/office UI trees to avoid slow UIA walks.
- **Do-Nots:** Do NOT use `appReadText` / `appClickControl` expecting to read HP bars or click 3D objects inside Roblox — use `nhk.aiDetect`, `nhk.findColor`, or `nhk.focusClick` instead.
