# MEOW-engine

A 2D (and at some point, 3D) all-code game engine for browsers!

MEOW-engine lets you write games in **Lua 5.4** (compiled to C/WebAssembly via `wasmoon`) on top of a custom **raw WebGL** batch renderer—with **zero build steps**. Edit `main.lua`, refresh your browser, and see your changes immediately.

---

## Disclaimer

This engine was entirely vibecoded, though testing was not, I still believe I should say this as it feels wrong to try to pass the work of AI language models as my own.

---

## Features

- **Zero-Build Workflow:** No bundlers, compilers, or CLI tools required. Host the static files and hit `F5` to reload your Lua code and assets.
- **C-Compiled Lua 5.4 in WASM:** Runs real C Lua 5.4 inside WebAssembly, including multi-file `require()` support with automatic dependency fetching.
- **Single-Draw-Call WebGL Renderer:** Dynamically packs sprites and font glyphs into a hardware texture atlas with edge extrusion, streaming 48-byte indexed quads with dirty-range diff uploads (`bufferSubData`).
- **Retained Draw Batches:** Record static layers (such as tilemaps or UI panels) once and replay thousands of quads per frame with zero GPU upload overhead.
- **Hybrid Pixel & Vector Rendering:** Mix crisp nearest-neighbor pixel art (`"nearest"`) with smooth bilinear sprites and shader-evaluated anti-aliased circles, rings, and lines in the same frame.
- **Clean Lua Tracebacks:** Runtime errors surface exact `@file.lua:line` stack traces in the browser console and on-screen overlay without JavaScript/WASM wrapper noise.

---

## Project Structure

```text
MEOW-engine/
├── index.html   # Canvas host and error overlay
├── engine.js    # WebAssembly Lua 5.4 runtime, WebGL renderer, and Web Audio backend
├── main.lua     # Your game entry point (plus any required .lua modules)
└── README.md

```

---

## Quick Start

Because browsers restrict `fetch()` and WebAssembly loading over `file://`, serve the folder with any static HTTP server:

```bash
# Python 3
python3 -m http.server 8080

# Node.js
npx serve .

```

Then open `http://localhost:8080` in your browser.

### Minimal `main.lua` Example

```lua
local player_spr

function _init()
  set_resolution(640, 360)
  set_scale_mode("fit")
  set_canvas_filter("nearest")

  player_spr = load_spr("player", "./player.png", "nearest")
  x, y = 320, 180
end

function _update(dt)
  local speed = 3 * dt
  if btn("left") or btn("KeyA") then x = x - speed end
  if btn("right") or btn("KeyD") then x = x + speed end
  if btn("up") or btn("KeyW") then y = y - speed end
  if btn("down") or btn("KeyS") then y = y + speed end
end

function _draw()
  cls(0x1a1b26)
  spr(player_spr, x, y, 2, 2)
  scrprint("HELLO MEOW!", 16, 16, 16, 0xffffff)
end

```

---

## Lifecycle Functions

Define these global functions in `main.lua`:

| Callback | Description |
| --- | --- |
| `_init()` | Called once at startup before assets finish awaiting. Use this to configure the screen, load assets, and initialize game state. |
| `_update(dt)` | Called every frame. `dt` is normalized to 60 FPS (`dt == 1.0` at 60 FPS, `2.0` at 30 FPS). |
| `_draw()` | Called every frame right after `_update(dt)`. (You can also issue draw calls directly inside `_update` if preferred.) |

---

## API Reference

### Colors

All color parameters accept either hexadecimal integers (`0xff5555`, or `0x80ff5555` with alpha in the top byte) or hex strings (`"#ff5555"`, `"0xff5555"`).

### Screen & Display

| Function | Arguments | Description |
| --- | --- | --- |
| `set_resolution(w, h)` | `w`, `h` (`number` or `nil`) | Sets the virtual coordinate resolution. Pass `nil, nil` to match the browser window size. |
| `set_scale_mode(mode)` | `mode`: `"fit"`, `"fill"`, `"stretch"`, `"original"` | Controls how the virtual canvas scales inside the browser window (default `"fit"`). |
| `set_canvas_filter(filter)` | `filter`: `"bilinear"`, `"nearest"` | Sets CSS canvas upscaling (`"nearest"` enables crisp pixel art scaling). |
| `width()` | — | Returns the current virtual screen width in pixels. |
| `height()` | — | Returns the current virtual screen height in pixels. |
| `cls([color])` | `color` (default `0x1a1b26`) | Clears the screen with `color` and resets the frame's command buffer. |

### Sprites

`load_spr` returns an integer handle for fast `O(1)` lookup, while still allowing you to reference sprites by their string `id`.

| Function | Arguments | Description |
| --- | --- | --- |
| `load_spr(id, url, [filter])` | `id` (`string`), `url` (`string`), `filter` (`"bilinear"` | `"nearest"`) | Loads an image into the WebGL texture atlas and returns an integer handle. |
| `spr(id, x, y, [sx], [sy], [rot], [filter])` | `id` (`number` | `string`), `x`, `y`, scale `sx`, `sy` (default `1`), rotation `rot` in radians (default `0`), optional `filter` override | Draws a sprite centered at `(x, y)`. |

### Fonts & Text

| Function | Arguments | Description |
| --- | --- | --- |
| `load_font(id, url, [aa])` | `id` (`string`), `url` (`string`), `aa` (`boolean`, default `true`) | Loads a custom `.ttf`/`.otf`/`.woff2` font and returns an integer handle. |
| `scrprint(text, x, y, [size], [color], [font], [aa])` | `text`, `x`, `y`, `size` (default `16`), `color` (default `0xffffff`), `font` (`number` | `string`), `aa` (`boolean`) | Renders text using cached GPU atlas glyphs. Supports `\n` line breaks. |

### Shapes

| Function | Arguments | Description |
| --- | --- | --- |
| `rect(x, y, w, h, [color], [aa], [lw])` | Top-left `x, y`, size `w, h`, `color`, `aa` (default `true`), line width `lw` (default `1`) | Draws a rectangle outline. |
| `rectfill(x, y, w, h, [color], [aa])` | Top-left `x, y`, size `w, h`, `color`, `aa` (default `true`) | Draws a filled rectangle. |
| `circ(x, y, r, [color], [aa], [lw])` | Center `x, y`, radius `r`, `color`, `aa` (default `true`), line width `lw` (default `1`) | Draws a circle outline (`aa = false` renders pixel-crisp rings). |
| `circfill(x, y, r, [color], [aa])` | Center `x, y`, radius `r`, `color`, `aa` (default `true`) | Draws a filled circle (`aa = false` renders pixel-crisp circles). |
| `line(x1, y1, x2, y2, [color], [aa], [lw])` | Endpoints `x1, y1, x2, y2`, `color`, `aa` (default `true`), line width `lw` (default `1`) | Draws a line segment (`aa = false` uses integer Bresenham rasterization). |

### Retained Draw Batches

Use retained batches to record static geometry (like tilemaps or backgrounds) once and replay it every frame without re-running Lua loops or re-uploading vertices to the GPU.

| Function | Arguments | Description |
| --- | --- | --- |
| `new_batch([handle])` | Optional existing `handle` to overwrite | Starts recording all subsequent draw calls into a retained batch and returns its integer handle. |
| `end_batch()` | — | Stops recording to the active batch and returns to normal immediate drawing. |
| `draw_batch(handle)` | `handle` (`number`) | Appends all quads stored in `handle` into the current frame. |
| `free_batch(handle)` | `handle` (`number`) | Releases the batch's memory. |

### Audio

| Function | Arguments | Description |
| --- | --- | --- |
| `load_snd(id, url)` | `id` (`string`), `url` (`string`) | Fetches and decodes an audio file (`.wav`, `.mp3`, `.ogg`) via Web Audio and returns an integer handle. |
| `snd(id, [vol], [pan])` | `id` (`number` | `string`), `vol` (`>= 0`, default `1.0`), `pan` (`-1.0` to `1.0`, default `0.0`) | Plays a sound effect with optional volume and stereo panning. |

### Input

| Function | Arguments | Description |
| --- | --- | --- |
| `btn(key)` | `key` (`string`) | Returns `true` while held. Accepts `KeyboardEvent.code` (`"KeyW"`, `"ArrowLeft"`, `"Space"`), lowercase keys (`"w"`, `"a"`), shorthand aliases (`"left"`, `"right"`, `"up"`, `"down"`, `"space"`, `"enter"`, `"esc"`, `"shift"`, `"ctrl"`, `"z"`, `"x"`, `"c"`), and mouse buttons (`"lmb"` / `"mouse1"`, `"rmb"` / `"mouse2"`, `"mmb"` / `"mouse3"`). |
| `mouse_x()` | — | Returns the mouse X coordinate mapped to virtual screen space. |
| `mouse_y()` | — | Returns the mouse Y coordinate mapped to virtual screen space. |

### Modules & Telemetry

| Function | Description |
| --- | --- |
| `require(modname)` | Loads `./modname.lua` (dots convert to `/` subdirectories). Modules are automatically discovered and mounted into the WASM filesystem at startup. |
| `gpu_stats()` | Returns four numbers: `draw_calls, total_bytes, uploaded_bytes, quad_count` for the previous frame. |

---

## Performance Tips

1. **Store Integer Handles:** Save the return value of `load_spr`, `load_font`, and `load_snd` in local variables (`local hero = load_spr(...)`) rather than passing string names inside tight loops.
2. **Batch Static Tilemaps:** Wrap static level geometry in `new_batch()` / `end_batch()` and draw it with `draw_batch(map_batch)`. When static geometry stays unchanged, MEOW-engine uploads `0 bytes` for those quads on subsequent frames.
3. **Use Local Variables in Lua:** Declare helper functions and frequently accessed math functions (`local sin, cos, floor = math.sin, math.cos, math.floor`) as locals inside hot loops.

---

## Roadmap

* [x] C-compiled Lua 5.4 WebAssembly runtime (`wasmoon`)
* [x] Single-draw-call WebGL sprite, text, and vector batch renderer
* [x] Retained draw batches & dirty-buffer GPU diff uploads
* [ ] Software / WebGL 3D projection & mesh rendering pipeline
* [ ] Full compilation tools for desktop PCs.
* [ ] MEOW editor, a GUI based tool for making and testing MEOW engine games, similar to pico-8.
