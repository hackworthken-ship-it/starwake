# Starwake — Quest 3 WebXR space-flight game

A gate-and-asteroid runner built with your Rocket and Transport Shuttle
models. Fly forward automatically; steer to bank through glowing rings for
score, dodge asteroids, and dock with the shuttle at the end of each wave
to warp to the next one. 6 waves, 3 lives, escalating speed.

Runs in any modern desktop browser, and in immersive VR on the **Meta Quest
3 Browser** via WebXR.

## Controls

- **Desktop:** Arrow keys or WASD to steer, Space (or click) to shoot / confirm menus.
- **Quest 3:** Click "ENTER VR", then steer with the **right thumbstick**,
  press the **trigger** to shoot asteroids / confirm menus.

## Sound

- A looping ambient soundtrack plays once you press Start.
- Steering has a directional blip (pitch = up/down, stereo pan = left/right)
  plus a continuous engine hum that rises with how hard you're maneuvering.
- Shooting, ring passes/misses, asteroid kills, level-ups, damage, and
  menu confirms all have their own sound effects — everything is generated
  procedurally in code except the soundtrack itself, so there's nothing
  extra to load.
- Click the **gear icon** (top right) for **Music** and **Sound Effects**
  volume faders. Levels are remembered between visits (via localStorage).
  In VR, the same panel stays visible and clickable through the controller
  pointer, on browsers that support WebXR's DOM Overlay feature (this
  includes the Quest Browser).

## Running it

This is a static site — three files matter: `index.html`, `js/main.js`,
and the `assets/` folder. It needs to be served over HTTP(S), not opened
as a `file://` URL (the browser will block loading the model/texture files).

### Quick local test (desktop browser only)

```bash
cd starwake
python3 -m http.server 8080
```

Then open `http://localhost:8080` in your desktop browser. This works for
the desktop/mouse-and-keyboard mode, but **WebXR requires a secure context**
(https, or exactly `localhost`), so a plain `http://<your-lan-ip>:8080` URL
will NOT expose the "Enter VR" button when opened on the headset.

### Testing on the actual Quest 3 headset

WebXR only activates on a secure origin, so pick one of these:

1. **Easiest — free static hosting.** Push the `starwake/` folder to
   [GitHub Pages](https://pages.github.com/), [Vercel](https://vercel.com/),
   [Netlify](https://www.netlify.com/), or similar. You'll get a free
   `https://…` URL — open it in the Quest Browser and tap **Enter VR**.

2. **Local tunnel.** Run the local server above, then expose it with a
   tool like `ngrok http 8080` or `cloudflared tunnel --url http://localhost:8080`.
   Open the resulting `https://` URL on the headset.

3. **Self-signed local HTTPS** (no internet round-trip, but the headset
   will show a "connection not private" warning you have to click through):
   ```bash
   npx http-server -S -C cert.pem -K key.pem -p 8443
   ```
   then browse to `https://<your-lan-ip>:8443` on the Quest.

## Adding your soundtrack

The looping soundtrack is already wired up at `assets/audio/soundtrack.mp3`
(converted from the WAV you provided). To swap it for something else, just
replace that file — see `assets/audio/README.txt`. Its volume is controlled
by the in-game Music fader (gear icon, top right), independent of the
Sound Effects fader that controls every other sound in the game.

## Notes on the source assets

- `assets/rocket/` — your `12217_rocket_v1_l1.obj` model, renamed for
  clean relative paths, used as the player's ship.
- `assets/shuttle/` — the "Transport Shuttle" OBJ + textures. The original
  `.mtl` had broken Windows-style backslash paths and a couple of typo'd
  PNG references pointing at files that didn't exist in the archive; I
  rewrote it (`shuttle.mtl`) with clean forward-slash paths to the actual
  JPGs included in `53-obj.rar`. It's used as the "dock here to advance"
  target at the end of each wave.
- The two `.blend` files from `41-blender.rar` aren't included — they're
  Blender project files, not something a browser can load directly, and
  the OBJ export already covers the shuttle's geometry and textures.
- The soundtrack (`assets/audio/soundtrack.mp3`) is converted from the WAV
  ambient track you provided ("zone2-council-ambience"), trimmed down to
  mp3 to keep the download size reasonable.
