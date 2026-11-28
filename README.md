# TRAJEKT — prototype 001

An experimental low-poly futuristic hover racer with a real-time generative electronic soundtrack. Drive to change the arrangement: speed increases rhythmic density, steering opens the filter, boost adds higher pulses and each sector transposes the composition.

## Play

Open the published GitHub Pages URL (or run a local HTTP server such as `python3 -m http.server 8000`). Click **INITIALISE RUN** to start the audio engine.

- **W / Up** — accelerate
- **S / Down** — brake
- **A / D** or **Left / Right** — steer
- **Space** — boost
- **R** — reset run
- **M** — mute
- Touch controls appear on touch devices.

## Technical notes

Pure static files. Three.js is loaded from an ES-module CDN (`esm.sh`) and the soundtrack is synthesised with Web Audio, with no audio assets. Requires a modern browser and an internet connection for the Three.js import. Audio requires clicking Start due to browser autoplay restrictions.

**This is a desktop/mobile browser prototype, not yet a WebXR VR build.** Quest browser VR support, cockpit comfort mode, opponent AI, collision handling and improved track physics are next steps. The track currently has an off-road speed penalty instead of rigid wall collision.

## Publishing on GitHub Pages

Go to **Settings → Pages → Build and deployment → Deploy from a branch**; select **main** and **/(root)**. Expected URL when enabled: `https://mattmadethis.github.io/Trajekt/`.

## Prototype structure

- `index.html` — game shell/HUD
- `style.css` — interface and touch controls
- `main.js` — Three.js scene, circuit, craft, steering and chase camera
- `audio.js` — generative step sequencer and synthesis
