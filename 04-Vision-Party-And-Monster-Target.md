# 04. Vision, Party, Monster & Target APIs

All Vision APIs (except `startStream` / `stopStream`) require a **Pro license** and target a running **Client Slot** (`client = 1`, etc.).

---

## 1. Screencast RAM Stream (Ultra-Fast <10ms Vision)
Standard vision calls (`scanParty`, `scanMonsters`, `getTarget`) capture a fresh CDP screenshot per call (~30-60ms).
For high-frequency combat loops, start a background screencast stream into RAM (`pip_frame_cache`) and use the `*Stream` functions (<5-10ms latency):

```lua
nhk.startStream({ client = 1, quality = 65 })
-- Later when done:
nhk.stopStream({ client = 1 })
```
- **`nhk.startStream(opts | client, [quality])`:** `quality` clamped `20..100` (default `65`). Returns `boolean`.
- **`nhk.stopStream(opts | client)`:** Stops screencast and clears cached frame. Returns `boolean`.
- **Pros:** Sub-10ms RAM read latency for fast combat loops without triggering fresh CDP screenshots per check.
- **Cons:** Slight JPEG compression (`quality` default `65`) and background RAM usage while streaming; applies to `[WEB]` CDP sessions.
- **Cautions:** Always pair `startStream(client)` with `stopStream(client)` when stopping; use `fresh = true` + `maxFrameAgeMs` after clicking when you need guaranteed post-action frames.
- **Do-Nots:** Do NOT expect crisp pixel-exact red OCR on compressed streams alone — `scanMonstersStream` handles lossless aggro verification automatically.

---

## 2. Party List Vision & Support (`vision.rs`)

### `nhk.scanParty(opts | client, [region], [threshold], [overlay])`
Scans the Flyff Party HUD (default `region = "right"`).
- **Params:** `client`, `region` (or `mode`, default `"right"`), `threshold` (or `hpThreshold`, default `70.0`), `overlay` (or `showOverlay`, default `true`), `silent` (bool)
- **Returns Table:**
  - `count` (number): Total detected party members
  - `aliveCount` (number): Alive members
  - `totalSlots` (number)
  - `lowestHp` (number): Lowest HP % (`0..100`)
  - `hasLowHp` (boolean): `true` if any alive member has `hp <= threshold`
  - `lowestSlot` (number | nil): Slot `1..8` with lowest HP
  - `members` (table): Map `[slot] = hp_percent`
  - `details` (table): Map `[slot] = { slot, hp, isAlive, isLowHp, inRange, isLeader, isDead, isOffline, clickable, x, y, width, height }`

### `nhk.partyHeal(opts | client, [threshold], [healKey], [region], [clickTarget], [showOverlay], [delayAfterClick])`
Finds the lowest-HP alive/in-range party member below `threshold`, clicks them (if `clickTarget = true`), and presses `healKey`.
- **Defaults:** `threshold = 70.0`, `region = "right"`, `clickTarget = true`, `showOverlay = true`, `delayAfterClick = 80` ms.
- **Returns:** `boolean` (`true` if heal was triggered).

### `nhk.partyBuffNext(opts | client, [buffKey], [region])`
Rotates through alive, in-range, clickable party members one slot per call, clicks the member, and presses `buffKey`.
- **Returns:** `boolean` (`true` if a member was buffed, `false` when rotation completes a cycle or no active members).

### `nhk.selectPartySlot(opts | client, slot, [region])`
Fresh-captures the party list, clicks the exact crimson bar center of party `slot` (`1..8`), moves cursor slightly away to avoid tooltip occlusion, and updates `name_out`, `slot_out`, `hp_out` in `variables_map`.
- **Params:** `client`, `slot` (or `targetSlot`: `1..8`), `region` (default `"right"`), `overlay` (default `true`), `delay` (or `delayAfterClick`, default `80`)
- **Returns:** `number` (selected slot, or `0` on failure).
- **Pros:** Handles dynamic party vertical gaps (`30px / 44px / 72px` buff rows) and skips out-of-range (`clickable = false`) members cleanly.
- **Cons:** Designed specifically for the Flyff Universe right-side Party HUD (`region = "right"`).
- **Cautions:** Let `scanParty` detect all members and check `inRange` / `clickable` before healing/buffing; avoid clicking out-of-range gray names.
- **Do-Nots:** Do NOT switch `region` away from `"right"` for Flyff Universe party HUDs (the left side is only the player's own status window).

---

## 3. Monster Scanner, Body Finder & Hover Verification (`vision/monster.rs`, `monster_body.rs`, `hover.rs`)

### `nhk.scanMonsters(opts | client, [name], [priority], [overlay])`
### `nhk.scanMonstersStream(opts | client, [name], [priority], [overlay])` *(RAM Stream <10ms)*
Scans visible monster nameplates on screen. When `name` is provided (non-empty and not `"*"`), each candidate nameplate is **verified using real Windows OCR** (cached 15s per `trackId`, never guessed from nameplate width). Uncached **Red (Aggro)** nameplates automatically trigger one event-driven full-viewport **lossless PNG capture cropped in Rust RAM** (no CDP `clip` for zero WebGL flicker, once per `trackId`) so JPEG 4:2:0 chroma subsampling never blurs red text before OCR.
- **Params:**
  - `client` (number)
  - `name` (or `monster`, string comma-separated filter e.g. `"SmallSamoset"` or `"SmallSamoset,Aibatt"`, default `""` = all)
  - `priority` (or `mode`, default `"aggro_first"`)
  - `offsetY` (number, default `35` px below nameplate for click point)
  - `maxDistance` (or `maxDist`, number, default `0` = unlimited)
  - `minScore` (number, default `0.52`, clamped `0.50..0.95` for OCR similarity)
  - `skipCenter` (or `excludeCenter`, `ignoreCenter`, bool, default `true` — set `false` when melee mobs overlap center)
  - `skipPlayers` (or `excludePlayers`, `ignorePlayers`, bool, default `true` — filters player/guild nameplates)
  - `overlay` (or `showOverlay`, default `true`)
  - `quality` (number `20..100`, default `65`)
  - `fresh` (bool, default `false`, `scanMonstersStream` only — bypass RAM cache for a live post-action frame)
  - `maxFrameAgeMs` (or `maxAgeMs`, number, `scanMonstersStream` only — rejects stale RAM frames older than threshold)
  - `storeFrame` (bool, default `false`, `scanMonstersStream` only — stores the scanned frame in RAM `FramePool` and returns `frameId` for before/after hover diff)
  - `silent` (bool)
- **Returns Table:**
  - `count`, `aggroCount`, `passiveCount`
  - `hasTarget` (boolean), `targetHp` (number), `isMonsterTarget` (boolean)
  - `frameWidth`, `frameHeight`, `centerX`, `centerY` (numbers, viewport/frame dimensions)
  - `frameId` (string | nil, on `scanMonstersStream` when `storeFrame = true`)
  - `latencyMs` (number, on `scanMonstersStream`)
  - `best` (table | nil): Best matching monster `{ index, name, x, y, width, height, clickX, clickY, isAggro, distance, dist, score, pixelCount, trackId, id }`
  - `monsters` (array of monster tables)

### `nhk.targetMonster(opts | client, [name], [attackKey], [priority], [offsetY], [overlay])`
Scans and clicks the best monster (if `click = true`, default `true`) and optionally presses `attackKey`.
- **Extra Params:** `attackKey` (or `key`), `skipCenter`, `skipPlayers`, `click` (or `clickTarget`, default `true`), `delayAfterClick` (default `70` ms)
- **Returns Table:** `{ found, success, count, aggroCount, passiveCount, hasTarget, targetHp, name, x, y, clickX, clickY, isAggro, distance, dist, score, trackId, id }`

### `nhk.findMonsterBody(opts)` & `nhk.findMonsterBodies(client, mobsList, [opts])` *(Feature: `monster_scanner`)*
Finds the actual clickable 3D monster body beneath a detected nameplate (using perspective ROI + foreground segmentation + optional 2-frame motion boost) so clicks hit the monster's torso instead of empty ground.
- **Params (`findMonsterBody`):**
  - `client` (number), plus `mob` (monster table from `scanMonsters`) OR raw `x, y, width (w), height (h)`
  - `padX`, `offsetY`, `scanHeight` (or `bodyHeight`), `motionWeight` (default `1.2`), `useMotion` (bool, default `true`)
  - `maskPlayer` (or `skipCenter`, `excludeCenter`, bool, default `true` — set `false` if other players are hidden so melee center mobs are never masked)
  - `maxCandidates` (`1..6`, default `3`), `overlay` (or `showOverlay`, bool, default `false`), `overlayDurationMs` (default `2500`), `quality` (default `85`), `silent` (bool)
- **Returns (`findMonsterBody`):** `{ found, clickX, clickY, areaPixels, coreDepth, confidence, latencyMs, bodyBox = { x, y, width, height }, roiBox = { x, y, width, height }, candidates = [{ x, y, coreDepth }, ...] }`
- **`findMonsterBodies(client, mobsList, opts?)`:** Processes an entire array of monsters from **one single frame capture** and returns an array of body result tables.

### `nhk.isMonsterHovered(opts)` *(Feature: `hover_scan`)*
Detects the hover selection outline around a monster after `nhk.mouseMove(...)` before committing to a left click. Supports both single-frame outline detection and **Before/After Frame Diff** (`baselineFrameId`) for reliable detection on any mob/terrain background.
- **Params:**
  - `client` (number), plus `mob` (monster table) OR `x, y, width, height`
  - `padX` (default `25`), `offsetY` (default `6`), `scanHeight` (or `bodyHeight`, default `110`), `minPixels` (default `25`)
  - `baselineFrameId` (or `beforeFrameId`, string, optional — compares the current frame against a pre-`mouseMove` frame such as `scan.frameId` in Rust RAM)
  - `fresh` (bool, default `false` — set `true` to bypass RAM stream and force a fresh post-move capture)
  - `maxFrameAgeMs` (`10..500`, default `60` — rejects stale pre-`mouseMove` stream frames)
  - `quality` (default `85`), `silent` (bool)
- **Returns:** `{ hovered, outlinePixels, diffMode, latencyMs, box = { x, y, width, height } }`
- **Pros:** Real OCR verification + 3D body estimation + hover outline diff (`baselineFrameId`) drastically cut misclicks on ground/players.
- **Cons:** First-time OCR on an uncached red nameplate triggers a brief lossless viewport check.
- **Cautions:** Keep `skipCenter = false` / `maskPlayer = false` if melee monsters stack directly on top of your character; wait ~20–30 ms after `mouseMove` before checking `isMonsterHovered({ fresh = true })`.
- **Do-Nots:** Do NOT invent heuristic nameplate width filters in Luau instead of using `name` + `minScore` OCR verification.

---

## 4. Target Status Bar, Character Status UI & Minimap Navigation (`target.rs`, `char_status.rs`, `minimap.rs`)

### `nhk.getTarget(opts | client)`
### `nhk.getTargetStream(opts | client)` *(RAM Stream <5ms)*
Reads the top target status bar HUD.
- **Params:** `client`, `log` (bool, default `false`), `overlay` (or `showOverlay`, default `false`), `quality` (default `60`, `getTarget` only)
- **Returns Table:**
  - `hasTarget` (boolean)
  - `className` (string, or `"none"`)
  - `hp` (number `0..100`)
  - `isDead` (boolean)
  - `isMonster` (boolean)
  - `hasNumbers` (boolean)
  - `hasMpBar` (boolean)
  - `circleType` (string)
  - `scale` (number)
  - `hasGoldX` (boolean)
  - `x`, `y`, `width` (numbers)
  - `latencyMs` (number)

### `nhk.scanCharStatus(opts | client, [position | opts])`
### `nhk.scanCharStatusStream(opts | client, [position | opts])` *(RAM Stream)*
Scans the player's own **Character Status Window** (supports arbitrary UI scales `0.35x..2.5x` and all 3 bar-number display modes).
- **Params:**
  - `client` (number)
  - `position` (or `zone`, `anchor`, e.g. `"top_left"`, `"auto"`)
  - `scale` (or `uiScale`, optional fixed scale), `minScale`, `maxScale`, `region` (`{ x, y, width|w, height|h }`, optional custom ROI)
  - `ocr` (or `readText`: `"auto"` default, `true`/`"always"`, `false`/`"never"` — `"auto"` caches name/level/title and re-runs OCR automatically on window move or level-up)
  - `ocrLang` (or `lang`, default `"en-US"`), `autoHideNumbers` (or `hideNumbers`, bool, default `true`), `useStream` (bool)
  - `overlay` (bool, default `false`), `guide` (or `showGuide`, bool, default `true` — shows placement box when HUD is not found), `overlayDurationMs` (default `2500`), `quality` (default `85`), `silent` (bool)
- **Returns Table:**
  - `found`, `zone`, `scale`, `confidence`, `hp`, `mp`, `fp`, `exp` (`0..100`)
  - `name?`, `level?`, `titleText?`, `expExact?`, `expText?`
  - `hasBarNumbers`, `barTextPixels`, `toggledNumberClicks`, `latencyMs`
  - `box`, `titleBox`, `guideRect`, `searchRect`, `portrait = { x, y, width, height, centerX, centerY, hasPortrait }`
  - `bars = { hp, mp, fp, exp }` (each `{ percent, x, y, width, height, centerX, centerY, filledWidth, hasText, textPixels }`)

### Minimap Anchor & Drift Navigation (`minimap.rs`)
Tracks player drift from a farming spot anchor and locates dense orange monster clusters on the top-right circular minimap.
- **`nhk.setMapAnchor({ client, name?, region?, overlay?, overlayDurationMs?, quality?, silent? })`** (or `nhk.setMapAnchor(client, opts?)`): Captures the current minimap terrain as the reference anchor.
- **`nhk.getMapDrift({ client, name?, region?, maxShift?, overlay?, overlayDurationMs?, quality?, silent? })`** (or `nhk.getMapDrift(client, opts?)`):
  - **Returns:** `{ ok, dx, dy, distance, returnAngle, confidence, monsterCount, monsterDots, cx, cy, radius, outerRadius, latencyMs, headingDeg?, turnDelta?, nearestMonsterAngle?, densestMonsterAngle?, error? }`
- **`nhk.clearMapAnchor(client, [name])`:** Clears stored anchor(s) and removes the minimap overlay. Returns removed count.
- **Pros:** `<5ms` target bar tracking, adaptive UI-scale char status, and drift-return vectors without GPS memory hacks.
- **Cons:** Target/Char/Minimap scanners rely on Flyff HUD shapes & minimap colors.
- **Cautions:** Capture `setMapAnchor` while standing at your clean farm spot center before roaming; call `clearMapAnchor` when changing zones/spots.
- **Do-Nots:** Do NOT compare `getMapDrift` after switching maps or opening fullscreen windows over the top-right minimap.

---

## 5. Screenshots & In-RAM Debug Snapshot Buffer (`screenshot.rs`, `ram_buffer.rs`)

### `nhk.takeScreenshot(opts | client, [prefix], [region])`
Captures a client CDP screenshot and saves it under `./screenshots/{subfolder}/`.
- **Params:** `client`, `prefix` (or `filename`, `name`, default `"snap"`), `region` (`"full"` default, or `{ x, y, width, height }`), `subfolder` (or `folder`, default `"client_<id>"`), `silent` (bool)
- **Returns:** `filepath` (string) or `nil`

### `nhk.takeDesktopScreenshot(opts | monitor, [subfolder], [prefix], [region])`
Captures an OS monitor screenshot and saves its path to `last_screenshot` variable.
- **Params:** `monitor` (default `1`), `subfolder` (default `"desktop"`), `prefix` (default `"snap"`), `region` (default `"full"`), `silent` (bool)
- **Returns:** `filepath` (string) or `nil`

### In-RAM Ring Buffer Snapshots (`ram_buffer.rs`) *(Feature: `screenshot`)*
Zero-lag, zero-disk-I/O event-driven screenshot recording into RAM during combat/debugging, flushed to disk only on demand.
- **`nhk.snapToRam({ client, bucket?, prefix?, region?, maxFrames?, maxMb?, useStream?, maxStreamAgeMs?, fallbackCapture?, quality?, silent?, log? })`** *(or positional `client, bucket?, prefix?`)*
  - Copies compressed JPEG directly from the screencast RAM cache (`<1ms`) or falls back to CDP capture. Default `silent = true`.
  - **Returns:** `{ ok, bucket, seq, count, bytes, totalBytes, totalMb, dropped, source, latencyUs }`
- **`nhk.saveRamSnaps({ bucket?, subfolder?, prefix?, clearAfter?, async?, wait?, silent? })`** *(or positional `bucket?, subfolder?`)*
  - Flushes buffered RAM frames to `./screenshots/{subfolder}/`. Defaults `clearAfter = true`, `async = true` (set `wait = true` for synchronous stats).
  - **Returns:** `{ ok, bucket, queued, saved, failed, totalBytes, totalMb, dir, files, elapsedMs, background }`
- **`nhk.getRamSnaps({ bucket? })`** *(or `bucket?`)* -> `{ bucket, count, totalBytes, totalMb, seq, buckets = [{ bucket, count, totalBytes, totalMb }, ...] }`
- **`nhk.clearRamSnaps({ bucket?, silent? })`** *(or `bucket?`)* -> clears RAM frames for a bucket (or all buckets).
- **Pros:** `<1ms` RAM burst recording with zero frame drops or disk lag during fast combat debugging.
- **Cons:** Consumes memory up to `maxFrames` / `maxMb` while held in RAM.
- **Cautions:** Set explicit `maxFrames` / `maxMb` bounds and flush with `saveRamSnaps` or clear with `clearRamSnaps` when done.
- **Do-Nots:** Do NOT call blocking disk `takeScreenshot` in a 30ms loop when `snapToRam` can record in `<1ms` cleanly.

---

## 6. Primitive Vision, Template Matching & Native OCR (`vision/frame.rs`, `pixel.rs`, `template.rs`, `ocr.rs`)

Use these **atomic primitives** to build custom scanners for **any game, UI, or web canvas** without relying on Flyff-specific HUD assumptions.

> **Critical Performance & Coordinate Rule for External AIs:**
> 1. **Capture once, scan many times:** Call `nhk.captureFrame(...)` once, pass `frameId = frame.id` to `getPixel` / `findColor` / `countColor` / `findRowBar` / `findImage` / `ocrRegion` (`< 1 ms` per scan in Rust), and always call `nhk.releaseFrame(frame.id)` when done.
> 2. **Relative coordinates on cropped frames:** If `captureFrame` was called with `region = { x = 100, y = 200, w = 220, h = 40 }`, the stored frame is `220x40` starting at `(0, 0)`. Subsequent scans on `frame.id` must use `region = { x = 0, y = 0, w = 220, h = 40 }` (not `(100, 200)`).

### RAM Frame Pool (`frame.rs`) *(Feature: `vision_primitives`)*
- **`nhk.captureFrame({ client?, monitor?, hwnd?, region? })` -> `{ id, width, height } | nil`**
  Captures a browser client (CDP full viewport cropped in Rust for zero WebGL flicker), Windows `hwnd`, or desktop `monitor` into the in-RAM `FramePool` (60s TTL, max 64 frames, zero disk I/O).
- **`nhk.releaseFrame(frameId)` -> `boolean`**
  Immediately frees a cached frame from RAM. Returns `true` if removed, `false` if already expired/missing.
- **`nhk.saveFrame({ frameId, path, region? })` -> `{ ok, path, width, height } | nil`**
  Saves a cached frame (or cropped `region`) to disk as `.png`. Supports full paths and `%USERNAME%` / `~` expansion (use `/` in Luau strings).

### Pixel & Region Primitives (`pixel.rs`) *(Feature: `vision_primitives`)*
- **`nhk.getPixel({ frameId? | client? | monitor? | hwnd?, x, y })` -> `{ r, g, b, a, hex } | nil`**
  Reads a single pixel's RGBA values and uppercase `#RRGGBB` hex string. Avoid calling in tight Luau loops; use `findColor` / `countColor` / `findRowBar` instead.
- **`nhk.findColor({ frameId? | client?, color, tolerance?, region?, step?, maxResults? })` -> `{ found, count, x?, y?, matches }`**
  Finds pixels matching `color` (`"#RRGGBB"` or `{ r, g, b }`) within per-channel `tolerance` (`0..255`, default `0`). `step` skips pixels for speed; `maxResults` defaults to `32` (max `500`). Returns first match in `x, y` and all matches in `matches` (`[{ x, y }, ...]`).
- **`nhk.countColor({ frameId? | client?, color, tolerance?, region?, step? })` -> `{ count, total, ratio, percent, minX?, minY?, maxX?, maxY? }`**
  Counts matching pixels in `region`, returning fill `percent` (`0..100`) and bounding box (`minX..maxY`). Useful for detecting buff icons, cooldown overlays, or status indicators.
- **`nhk.findRowBar({ frameId? | client?, region, color, tolerance? })` -> `{ percent, fillWidth, totalWidth, x, y }`**
  Finds the horizontal row inside `region` with the longest run of pixels matching `color` (`tolerance` default `15`) and computes fill percentage (`0..100`). Ideal for custom HP/MP/EXP/Cast bars.
- **`nhk.compareRegion({ frameId1, frameId2, region?, threshold?, step? })` -> `{ changed, diffCount, total, diffRatio, percent }`**
  Compares two cached frames pixel-by-pixel (`threshold` default `15`) to detect screen freezes, popups, damage flashes, or animations.
- **`nhk.scanColorGrid({ frameId? | client? | monitor? | hwnd?, region?, cols?, rows?, step?, defaultClass?, targetClass?, clusterRadius?, minDist?, ringRadius?, origin?, excludeRects?, excludeClass?, blockClasses?, rules: [...] })` -> `table | nil`**
  Divides a frame/region into a `cols × rows` color-classification grid in Rust (`rules`: `{ name|class, hMin..hMax, sMin..sMax, vMin..vMax, rMin..rMax, gMin..gMax, bMin..bMax, color?, tolerance?, minRatio? }`) with path-blocking & clustering analysis.
  - **Returns:** `{ width, height, cols, rows, elapsedMs, counts, best, cells: [{ col, row, x, y, w, h, width, height, cx, cy, class, px, sampled, ratio, dist, clusterCount, pathBlocked, score }], ring: [{ key, dx, dy, x, y, class, ratio }] } | nil`.

### Primitive Vision Advisory
- **Pros:** All primitives (`findColor`, `countColor`, `findRowBar`, `scanColorGrid`, `findImage`, `ocrRegion`) execute in native Rust (`<1–5 ms`) on a single `captureFrame`.
- **Cons:** Pixel/color rules break if HUD themes change dramatically unless using `tolerance` or `mode = "zncc"` for templates.
- **Cautions:** ALWAYS call `nhk.releaseFrame(frame.id)` after inspecting a captured frame (64-frame cap / 60s TTL); remember cropped `captureFrame(..., region)` shifts subsequent scans to `(0, 0)` relative coords; for `[APP]` background capture use `captureMode = "printwindow"`.
- **Do-Nots:** Do NOT call `getPixel` 500 times inside a Luau `for` loop — use `findColor`, `countColor`, or `scanColorGrid` in a single Rust pass! Do NOT forget `releaseFrame(frame.id)` on early returns.

### Template Matching (`template.rs`, `zncc_matcher.rs`) *(Feature: `vision_primitives`)*
- **`nhk.findImage({ frameId? | client? | monitor? | hwnd?, image, threshold?, region?, step?, mode?, refWidth?, captureMode? })` -> `{ found, x, y, confidence, width, height } | nil`**
  Searches for a `.png`/`.jpg` template image using raw-slice RGB SAD or Coarse-to-Fine Integral ZNCC matching. Supports transparent PNG masks (`alpha >= 128` in `fast`/`exact`), `threshold` (`0.0..1.0`, default `0.88`), and `image` sources:
  - **Local path:** Full or relative file path (supports `%ENV_VAR%` / `~`). Automatically cached in RAM (keyed by resolved path + file modified timestamp) after first read so 1-second scan loops incur zero disk decode overhead.
  - **HTTP/HTTPS URL (`http://` / `https://`):** Automatically background-preloaded when the `.luau` profile loads, deduplicated in-flight, and cached in both RAM (`0ms` reuse) and disk (`%LOCALAPPDATA%\NHK4\cache\templates\`).
  - **Base64 Data URI (`data:image/...;base64,...`):** Lossless embedded image decoded once and cached in RAM.
  - `mode = "fast"` *(default)*: 16-point fast-reject pre-check + coarse stride + local 1px refinement around the best match.
  - `mode = "exact"`: Exhaustive scan at the exact `step` without pre-check skipping (best for tiny icons).
  - `mode = "zncc"`: **Coarse-to-Fine + Integral Image ZNCC** (4× box-averaged coarse pass with O(1) variance pruning + local full-res ZNCC refinement). Brightness/contrast invariant and very fast on 2K/4K screens when paired with `refWidth` (e.g. `refWidth = 1024`, `0` = native).
  - `captureMode`: `"printwindow"` *(default, background capture for `[APP]`)* | `"auto"` *(uses fast `BitBlt` when `[APP]` window is foreground, falls back to `PrintWindow`)* | `"bitblt"` *(fastest foreground capture)*.

### Windows Native OCR (`ocr.rs`) *(Feature: `ocr_pixel`)*
- **`nhk.ocrRegion({ frameId? | client? | monitor? | hwnd?, region?, lang? })` -> `{ text, lines } | nil`**
  Recognizes text inside a frame or region using the built-in Windows 10/11 `OcrEngine` (no external Tesseract DLLs or cloud APIs). `lang` is an optional BCP-47 tag (e.g. `"en-US"`, `"th"`). Returns full `text` and `lines` (`[{ text, words = [{ text, x, y, w, h }] }]`).

```lua
-- Example: Read custom HP bar + numbers with 1 capture
local f = nhk.captureFrame({ client = 1, region = { x = 40, y = 40, w = 220, h = 50 } })
if f then
    local bar = nhk.findRowBar({ frameId = f.id, region = { x = 0, y = 0, w = 220, h = 20 }, color = "#DC2626", tolerance = 25 })
    local ocr = nhk.ocrRegion({ frameId = f.id, region = { x = 0, y = 20, w = 220, h = 30 }, lang = "en-US" })
    nhk.log(string.format("HP=%.1f%% Text=%s", bar.percent, ocr and ocr.text or ""))
    nhk.releaseFrame(f.id)
end
```

---

## 7. AI Vision & Object Detection (`vision/ai_manager.rs`, `ai_inference.rs`, `api/vision/ai.rs`) *(Feature: `vision_primitives`)*

Runs custom-trained **YOLOv8 / YOLO11 / YOLO26 / YOLOv5 `.onnx`** models (including **Detect (Box)** and **Segment (YOLO-Seg Mask/Polygon)** tasks from Roboflow, Ultralytics, or NHK4 AI Studio Training) directly inside NHK4 using **ONNX Runtime DirectML (GPU)** with automatic **CPU fallback**. Runtime binaries and `.onnx` models are stored on demand under `%LOCALAPPDATA%\NHK4\ai\` via the Launcher **`AI Studio`** tab.

- **`nhk.aiStatus()` -> `table`**
  Returns `{ runtimeInstalled, runtimeVersion, activeProvider, tier, recommendedProvider, ramTotalMb, cpuCores, modelsCount, loadedModels, gpus }`.
- **`nhk.aiListModels()` -> `table[]`**
  Lists imported `.onnx` files with `{ name, filename, sizeMb, loaded, provider?, inputWidth?, inputHeight?, classes }`.
- **`nhk.aiLoadModel({ model, provider? })` (or `nhk.aiLoadModel("name")`) -> `{ ok, name, provider, inputWidth, inputHeight, classes, error? }`**
  Preloads an ONNX model into the session pool (tries `DirectML` GPU first unless `provider = "CPU"` is specified).
- **`nhk.aiUnloadModel({ model })` (or `nhk.aiUnloadModel("name")`) -> `boolean`**
  Unloads a model session from RAM/VRAM.
- **`nhk.aiDetect({ model, client?, frameId?, monitor?, hwnd?, region?, confidence?, iou?, classes?, maxDetections?, captureMode?, resizeMode?, scanMode?, tileOverlap? })` -> `table[]`**
  Captures via fast zero-swap native BGRA path (or reuses `frameId`), runs single-pass or SAHI tiled ONNX YOLO / YOLO-Seg inference + NMS, and returns a **1-indexed array table directly** sorted by confidence:
  `[{ label, classId, confidence, x, y, width, height, cx, cy, area?, polygon?: [{ x, y }, ...] }]`
  - `scanMode` (alias `mode`):
    - `"fast"` *(default — 1 full-frame pass, lowest latency 5–25 ms, best for UI buttons & medium/large targets)*
    - `"balanced"` *(2x2 SAHI tiles + full pass, good accuracy/speed balance for smaller game props)*
    - `"accurate"` *(3x3 SAHI tiles + full pass, high small-object recall)*
    - `"ultra"` *(4x4 SAHI tiles + full pass, maximum small/distant recall, slowest)*
  - `tileOverlap` (`0.05..0.45`, default `0.2`): Fractional tile overlap in SAHI modes (`balanced`/`accurate`/`ultra`).
  - `captureMode` (`[APP]` windows): `"auto"` *(default — `BitBlt` when foreground, `PrintWindow` when background)* | `"bitblt"` *(fastest foreground)* | `"printwindow"` *(background capture)*.
  - `resizeMode`: `"bilinear"` *(default — fast single-pass BGRA->NCHW)* | `"fast"` *(nearest single-pass, lowest CPU overhead)* | `"accurate"` *(Triangle filter)*.
  *(When `region` is supplied, returned coordinates `x, y, cx, cy, polygon` are shifted back into full capture space so `nhk.mouseClick` / `nhk.drawPolygon` match the exact spot.)*
- **`nhk.aiCaptureSample({ dataset, client?, frameId?, monitor?, hwnd?, region?, prefix? })` -> `{ ok, dataset, filename, width, height, error? }`**
  Captures a frame (or cropped `region`) directly into `%LOCALAPPDATA%\NHK4\ai\datasets\<dataset>\images\` for labeling and training in **AI Studio**.

### AI Vision Advisory
- **Pros:** Recognizes complex 3D game objects, rotated props, and UI icons where simple color matching fails; YOLO-Seg `.onnx` outputs both bounding boxes and exact contour `polygon` vertices (`det.polygon`) for `nhk.drawPolygon`.
- **Cons:** Larger `scanMode` grids (`accurate` 3x3, `ultra` 4x4) execute multiple inference passes per frame; DirectML first load takes ~0.5–1.5 s warmup.
- **Cautions:**
  - Call `nhk.aiLoadModel(name)` once at startup so the first combat tick doesn't stall on ONNX initialization.
  - Note `nhk.aiDetect(...)` returns the **array directly** (`local hits = nhk.aiDetect(...); if #hits > 0 then local best = hits[1] ...`), NOT `{ count = ..., detections = ... }`.
  - Pair `region` crop with `scanMode = "fast"` if scanning a sub-area at high FPS instead of `"ultra"` across the whole 1080p/4K screen.
- **Do-Nots:**
  - **DO NOT** spam `scanMode = "ultra"` in a 30–50 ms timer loop (causes frame backlog/lag — use `"fast"` or space out `"accurate"`/`"ultra"` checks).
  - **DO NOT** pass an unverified file extension expecting `.pt` weights to load directly — models must be exported to `.onnx` first.
  - **DO NOT** access `hits.detections` (does not exist — iterate `hits` directly with `ipairs(hits)` or `hits[1]`).

```lua
-- YOLO / YOLO-Seg AI Detect + Native Vector Draw Example ([WEB] or [APP])
local hits = nhk.aiDetect({
    model = "boost_yolo_seg",
    client = 1,
    classes = { "plot_sell_sand", "2x" },
    confidence = 0.45,
    iou = 0.45,
    scanMode = "balanced",
    captureMode = "auto"
})
if #hits > 0 then
    local best = hits[1]
    nhk.log("info", string.format("AI hit: %s (%.0f%%) at %d,%d", best.label, best.confidence * 100, best.cx, best.cy))
    if best.polygon and #best.polygon >= 3 then
        nhk.drawPolygon({ client = 1, id = "ai_mask", points = best.polygon, color = "#34d399", durationMs = 500 })
    end
end
```


