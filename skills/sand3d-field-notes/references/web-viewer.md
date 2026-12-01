# A model in a browser: three.js on GitHub Pages, and how to test it

What `index.html` in `IAFahim/liminal-arena` does, with what it took to get right. three.js r187 from the npm package, Chromium 155, Firefox 158, a GeForce RTX 3060.

## Serving it

- GitHub Pages, from a branch's root, with one call: `gh api --method POST repos/<owner>/<repo>/pages -f 'source[branch]=main' -f 'source[path]=/'`. It answers with `html_url`. Then `gh api repos/<owner>/<repo>/pages/builds/latest` until `status` is `built`: 31 s for the first build. `gh repo view` has no Pages field; ask `pages` (a 404 means none).
- An empty `.nojekyll` in the root: no Jekyll pass, so `vendor/` is served as it lies. A `.glb` comes back as `model/gltf-binary` and a module as `application/javascript`, which is what `import` needs.
- Every address in the page is relative (`./vendor/...`, `models/...`): the site lives under `https://<owner>.github.io/<repo>/`, a sub-path.
- three.js is kept whole in `vendor/three/`: `LICENSE`, `build/three.core.js`, `build/three.module.js`, and the four addons under `examples/jsm/` that the page and GLTFLoader import. 2.3 MB raw, about 460 KB gzipped; the npm package ships no `.min.js`. `three.module.js` imports `./three.core.js` and the addons import `three` by name, so the page carries an import map. Check the tarball's sha512 against the registry's before vendoring.

## What a GLB needs in a viewer

- The design plates (`Markers`) are hidden at load; the file itself is not touched.
- The file's 24 point lamps are photometric (271.757, see `dressing-and-export.md`), hundreds of times too dim for a daylit scene. The viewer takes each one out and hangs a spot light in its place, as bright as the lit ceiling tile above it. The file stays as it is; a viewer that wants other lights makes them.
- A browser has no bounce light. A room lit only by its tiles would be black but for them. The viewer adds a glow under every ceiling, and each material finds the ceiling for itself (`onBeforeCompile`): where a face of the file that looks down passes over the fragment and is higher than it, a warm glow is added (below, *Asking the ceilings instead of a shadow map*). The lamp cone is found by casting 16 rays from each lamp to the nearest wall, so a light without shadows stays in its own room.

## Asking the ceilings instead of a shadow map

The page's first version hung a light straight overhead that shone nothing and read its 2048 shadow map a second time in every material: where the roof was in the way, a warm glow. Read softened, the glow ran past the edge of every roof, by a few pixels to many at a grazing angle: a line of light along the foot of every wall out of doors, white at dusk. Held back a cell, it left a strip of unlit floor along the same edges. No reading of a shadow map says where an edge lies. What replaced it, in `IAFahim/liminal-arena`'s `index.html`:

- **The tables.** At load `ceilings()` walks every mesh of the model and keeps each triangle whose signed area seen from above says it looks down: 510 faces for the packed arena, 2,683 for the dressed one. They go into three float `DataTexture`s (`FloatType`, `RGBAFormat`, nearest filters), read with `texelFetch`: the corners, a row of four texels to a face (the fourth its margin); for each square metre of the plan, where its list starts and how long it is (`roofFound`); and the lists, two texels to a face (which face, and the square of floor it lies over), so that a fragment outside the square is done with it in two reads. About 0.75 MB and 1.5 MB. The tables are made afresh for each file the page loads and disposed with it.
- **The question.** In the fragment shader a point is roofed when such a face contains its (x, z) and its plane there is above the point. The point is `worldPosition + shadowWorldNormal * 0.1` (`OFF`), with `y` no lower than 0.3 (`KNEE`).
- **Three traps**, each a line of its own in the picture:
  1. Interpolate the point `centroid varying vec3 vRoofAt`, in both stages. From the pixel's centre, a fragment on the seam between a wall and its ceiling asks from past the edge, where nothing is above it: every such seam is a dark hairline (486 differing pixels in one view of the Store, gone with the one word).
  2. A face takes a point up to a millimetre past each of its edges (`SEAM`, stored as a share of the face's height over that edge): a point worked out on the seam itself carries float error. Without it the outline of a window went dark.
  3. No point lower than 0.3 m: a point under the floor stands under every slab. And no dead band at a wall's top: 2 cm there left the top of every wall unlit, a dotted dark line along every ceiling-wall join.
- **What it costs.** A varying vector and two texture units more (the overhead light gave its shadow map back: 8 to 10 of 16), and two fragment uniform vectors fewer (198 to 196). A frame: 1.77 to 2.39 ms against 1.82 to 2.43 in the eight views, the same draws.
- **How it was proven**, with nothing of the page's own arithmetic. Sixteen pictures of the page's cameras, the old page against the new, every changed pixel classified by a ray from above through it: darker in the open, the band going (25,729); brighter under a roof, the glow made whole (19,745); darker under a roof (1,071) and brighter in the open (1,606), every one on the edge of the lit area, 1 to 3 of its 4 samples under a ceiling or touching a pixel of the other kind. Then the glow switched off (`roomLight` set to black): every pixel it changes in three views, 153,098, has a roofed sample.
- **A mask is drawn raw, not thresholded from a shaded picture.** The first mask was the page's shading under the roof test, thresholded at half grey: the dark pixels under a roof fell under the threshold and read as "in the open", 27 of them, and a long while went on them. Draw the test itself (`gl_FragColor = vec4(underRoof(vRoofAt) ? 1.0 : 0.0)` after `#include <dithering_fragment>`, everything but the model hidden): a pixel then reads 0, 64, 128, 191 or 255 by its samples.
- **A ray through a pixel goes through its centre**, `(x + 0.5) / width * 2 - 1`, not `x / width * 2 - 1`. On a floor seen at a grazing angle half a pixel was 7 cm of floor in one view, with the edge of a ceiling between the two points, and the probe said "roofed" of a pixel the shader had found open.

## WebGL 2's limits, and how to count against them

- WebGL 2 promises every machine 15 varying vectors, 16 texture units, and 224 and 256 uniform vectors in the fragment and the vertex stage.
- Each shadow-casting light takes one texture unit and one varying. 24 shadow-casting spot lights and 4 directional ones did not link: `THREE.WebGLProgram: Shader Error ... Could not pack varying vMapUv`, then `useProgram: program not valid` on every draw, and a black slab where the arena was.
- Four shadow maps (a sun and three sky lights) leave the arena's fullest program at 10 of 15 varyings (an array counts each element: `vDirectionalShadowCoord[4]` is four), 10 of 16 samplers, 196 of 224 fragment vectors and 31 of 256 vertex vectors. Three of the samplers are the ceiling tables (above).
- **The software renderer in headless Chromium is not the minimum.** It reports 31 varyings, 32 texture units and 4096 uniform vectors.
- Count what a program uses after it is compiled, per stage, because the limit is per stage: link its vertex shader with its fragment shader and count the active uniforms (each scalar or vector one, a matrix 2 to 4), then link the vertex shader alone with `#version 300 es` + `void main(){}` and count again: the difference is the fragment stage's. `getProgramParameter(program, gl.ACTIVE_VARYINGS)` is no use for varyings: it counts only those in a transform-feedback list, and reads 0.
- 323 draw calls on the aerial, 1.5 ms a frame at 1600 × 857 on the RTX 3060.

## three.js r187: what is not where it was

- `PCFSoftShadowMap` is removed: it warns and falls back to `PCFShadowMap`. Name `PCFShadowMap` yourself.
- `Object3D` has no `setVisible()`: set `.visible`.
- `LightShadow.intensity` exists, and `getShadow()` in the shader takes a shadow intensity.
- A spot light's `distance` is not a hard cutoff: it has a window, `pow2(saturate(1 - pow4(d / cutoff)))`, which left the floor right under a lamp at 11%. Pass `distance = 0` and shape the cone by geometry.
- `LinearToneMapping` is exposure times the colour, then clipped, the same as Blender's `Standard` view with its exposure in stops. So the numbers of a Cycles picture carry over: a directional light's intensity is irradiance flat-on (the sun's is its strength on level ground over the sun's height), and `Color.setRGB` takes linear values where a hex string is sRGB.
- A sky dome must be `toneMapped: false`, or the dusk exposure (8 here) turns it white.
- Fog is mixed in after tone mapping, in display colours: its colour is a colour as seen, not a light. Its start was moved with the camera (`max(base, distance from the arena - its radius)`), or the aerial, 180 m back, washed out.

## OrbitControls

- A fixed `maxPolarAngle = PI / 2 - 0.01` keeps a camera out of the floor, and quietly lifted three of eight preset cameras, those whose eye is below what they look at, by up to 0.8 m. Take the limit from a floor height, the target's height and the current distance instead: `acos((floor - target.y) / distance)`.
- `start` fires on a pointer down and on a wheel turn: cancel a camera glide there.
- After a drag the damping keeps dispatching `change` for two or three seconds while each frame still moves the camera by more than a millimetre. A page that draws only on `change` settles by itself.

## Framing

- A view that must hold the whole model is fitted to the window it is opened in, and the first shape is not always the last: headless Chromium opened at 1600 × 913 and resized to 1600 × 1000 moments later. Fit again on `resize` while the camera has not been moved by hand.
- Fit by halving the distance until every corner of the model's box clears the writing on the page, the bars measured with `getBoundingClientRect()`. One multiplication by the overshoot leaves the model half the size it could be, because the near corners grow faster than the far ones shrink.

## The writing on the page

- White text needs a dark backing over a sunlit floor: the title and the hint sit on the same 80% black glass as the buttons. Text shadows alone were unreadable over pale ground.

## Testing a viewer

- **Headless Chromium, software WebGL, with the console**: `chromium --headless=new --no-first-run --user-data-dir=<dir> --window-size=W,H --hide-scrollbars --virtual-time-budget=8000 --screenshot=out.png --enable-logging=stderr --v=0 <url>`. It prints the page's console as `INFO:CONSOLE` lines; count `useProgram: program not valid` for programs that failed. Two to five seconds a picture, any window shape.
- **The real card, and which of its paths**: `--ignore-gpu-blocklist --enable-gpu --use-angle=gl` is ANGLE over OpenGL, `--use-angle=vulkan` is ANGLE over Vulkan, and without such a flag it is SwiftShader, software. `WEBGL_debug_renderer_info` says which one the page got: `ANGLE (NVIDIA Corporation, NVIDIA GeForce RTX 3060 ...)` and `ANGLE (NVIDIA, Vulkan 1.4.351 (NVIDIA NVIDIA GeForce RTX 3060 (0x00002504)), NVIDIA)`. They are three rasterisers, and what one draws another may not (the first frame, below).
- **Real input**: `chromedriver --port=<p>`, then the WebDriver protocol over HTTP from Python's `urllib`: `POST /session` with `goog:chromeOptions.args`; `POST /session/:id/actions` with a pointer (`pointerMove`, `pointerDown`, `pause`, `pointerUp`) or a wheel (`scroll`); `POST /session/:id/window/rect` to resize the window; `GET /session/:id/screenshot`; `POST /session/:id/execute/sync` to read the page. `execute/sync` gives back only what the script `return`s (a script without one gives `null`); `execute/async` hands the script a callback as its last argument and waits for it. The window is not the page: here chromedriver's window stood 143 px taller than the page in it, so read `innerWidth` and `innerHeight` and set the window from the difference. A frame's cost: 30 draws, then one `readPixels` that waits for the card.
- The in-app browser of the agent harness (ZCode) never fired `requestAnimationFrame` in this environment: screenshots and evaluates that wait for a frame hang until timeout, while a plain `execute` works. Test in headless Chromium or through chromedriver.
- **Firefox**: `firefox --headless --no-remote --profile <dir> --window-size=W,H --screenshot out.png <url>` takes the picture the moment the page has loaded, before a model arrives, and does not capture a WebGL canvas at all (the page's background shows where it should be, while a `readPixels` from the same context reads the scene). Hold the load event open with a `<script defer src="/hold.js">` that the server answers late, and have the page post `canvas.toDataURL()` in the same task as its last draw.
- **An address that differs only in its hash reloads nothing**, in Chromium and in Firefox: the page that stands hears `hashchange` and no file is fetched. Go by `about:blank` between two loads of one page. In a page, `history.replaceState(null, "", "#store")` keeps the query that stands, because a bare hash is resolved against the whole address.
- **The first frame.** A page that draws only when something changes comes to rest, and must rest on the frame it would draw again. One did not. In a headless Chromium 155 on a GeForce RTX 3060, put on ANGLE's OpenGL path (`--use-angle=gl`), with a canvas that smoothed itself (`antialias: true`), 16 of 42 loads rested on another picture (17 of 42 for the page as first published): in a few a bridge and the kiosk under it were missing, or a shopfront, or the whole arena. One more frame made it right, and it stayed right. The scene was the same in both states (the camera, the meshes in view, the textures, the programs): the fault is in that graphics path, not in the page. The card's Vulkan path and a software rasteriser never did it (6 loads, 14 redraws each), nor did a canvas without smoothing on the OpenGL path.
- **The test** is one loop: load; wait until the page says it is ready and its veil is gone; take a picture (A); make it draw one more frame; wait; take another (B); once more (C). Count the pixels of A and B that differ by more than 32 of 255: a load where they differ stood on a frame of its own. B against C says whether it stays right. Run it on every path you can name and on dozens of loads: the fault came in two loads of five, and never in a run of six.
- **The cure that kept the pictures to the pixel**: the canvas is plain (`antialias: false`) and the page smooths in a buffer of its own. A `WebGLRenderTarget` with `samples: Math.min(4, renderer.capabilities.maxSamples)`, `texture.colorSpace = SRGBColorSpace` (eight bits, as a canvas holds: `texture.internalFormat = 'RGBA8'`, nearest filters), and `isXRRenderTarget = true`, which is how three.js marks a buffer that gets the canvas's tone mapping and colour space, material by material, with a `toneMapped: false` sky left out as before. Every frame is drawn into it and copied to the canvas by a raw pass: a `ShaderMaterial` with `toneMapped: false, depthTest: false, depthWrite: false` that maps the buffer's texture onto a plane of two units, with `frustumCulled = false`. A copy pass that tone-mapped the whole picture on its own undid the sky's `toneMapped: false`. `renderer.render` is wrapped, so a test that calls it with the scene still gets a whole frame into the canvas (`renderer.info` is counted over both passes). After the change: on that OpenGL path 28 of 28 loads rested on the picture they draw again (14 with each file), on Vulkan 14 of 14, and the sixteen views are the same to the pixel as before the change, on both paths. The copy costs about 0.2 ms a frame here. Not looked at: a Chromium with a window.
- **Wait for the page's own writing.** The page's loading veil fades over 0.4 s once the model is in. A screenshot taken before it is gone shows it over the arena. Wait until the veil's `opacity` reads 0 and its transition is over, and a dozen frames (`requestAnimationFrame`) after any change, before a picture.
- **A probe that throws is the page's error too.** A script sent through `execute/sync` in the form that ends with a callback threw in the page. The page's `window.onerror` showed its own toast, "The arena could not be drawn: Script error.", and 10,648 pixels differed from the picture it was held against. The page was right and the probe was wrong. Look at a picture, its writing included, before trusting a count made of it.
- **Firefox over Marionette**, for questions put to the page itself: `firefox --headless --marionette --profile <dir> --no-remote --new-instance about:blank`, with `user_pref("marionette.port", <p>)` in the profile's `user.js`. The protocol is TCP: every message is `<the length of its JSON>:<the JSON>`, a command `[0, <id>, "<name>", {parameters}]` and its answer `[1, <id>, <error>, <result>]`. `WebDriver:NewSession`, `WebDriver:SetTimeouts`, `WebDriver:Navigate` (it returns before the page has drawn: ask the page until it says it is ready), `WebDriver:ExecuteScript` (what the script `return`s comes back as `value`), `WebDriver:ExecuteAsyncScript` (the callback is the last argument), `WebDriver:SetWindowRect`, `WebDriver:DeleteSession`. Go to `about:blank` before every URL. For the canvas: in one script call the renderer's `render`, then `readPixels` of one pixel (the card finishes), then `canvas.toDataURL()`. For the console there is no `WebDriver:GetLogs`: set `user_pref("devtools.console.stdout.content", true)` and read the lines with `JavaScript` in Firefox's own output.
- **A live page, with nothing added to it.** Fetch what it serves (`index.html`, the models, the atlas) and compare sha256 with the repository's files; read the Pages build (`gh api repos/<owner>/<repo>/pages/builds/latest`: `status` and the commit). Then, in the real address, `performance.getEntriesByType('resource')` gives every file the page fetched with `transferSize` and `decodedBodySize`: it says which model a visitor's page opened. GitHub Pages sends the scripts and the GLB compressed: `three.module.js` 658,900 → 132,708 bytes, `three.core.js` 1,474,799 → 298,396, an 857,568-byte GLB → 625,176; 1,105,289 bytes on the wire for the first load.

## The light table, for a viewer that matches the pictures

| | day | dusk |
|---|---|---|
| sun on level ground | 3.2 | 0 |
| what the sky gives a level white surface | 0.42 | 0.027 |
| what the ground throws back at a wall | 0.4 | 0.035 |
| a room's glow | 0.4 | 0.25 |
| exposure | 0.87 | 8 |
| sky colour of the light | (0.45, 0.62, 1) | (0.5, 0.55, 1) |
| zenith, horizon | #6480a9, #8fb0d4 | #797d9a, #9698b4 |
| haze, from and to, metres | 40, 700 | 300, 2600 |

The sky is three directional lights 40 degrees up, a third of a turn apart, each casting shadows so a roof still keeps the sky out of a room. With these, the viewer's Mid, West lane, Store and Lookout line up with the README's pictures to the pixel.
