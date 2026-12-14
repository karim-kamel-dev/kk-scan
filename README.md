# kk-scan — scene capture

A page that captures a scene with a phone camera and depth, then shows the result as a mesh you
can look at and export. Two static HTML files, no build step, no server.

Live: https://karim-kamel-dev.github.io/kk-scan/

<img width="390" height="844" alt="kk-scan capture screen on a phone" src="https://github.com/user-attachments/assets/ccbfbb44-c8f0-45a4-8993-8d15a5dd994d">

**Status: experimental prototype, incomplete.** It was an early attempt at capturing a room
without a scanner, written before the room work moved into
[kube](https://github.com/karim-kamel-dev/kube). Treat it as a test page, not a product.

## What it can do

- Capture a scene from the phone camera, using depth where the browser exposes it (WebXR depth).
- Show live quality feedback while you move: coverage, sharpness and saturation, with distance and
  a hint when the reading is good.
- Options to reduce glare and to smooth depth noise before building the mesh.
- `viewer.html` opens the captured result and exports it as GLB, OBJ, PLY or STL.

## What it cannot do

- No real metric accuracy claim: the geometry is built from a phone depth signal and is an
  estimate, not a measurement.
- Depth needs a browser and device that expose WebXR depth sensing. Without it the capture is
  much worse or does not work at all.
- No editing, no cleanup tools, no merging of several captures.
- The interface is Arabic only.
- No tests.

## How to run

- Phone: open the live link above and allow the camera.
- Locally: serve the folder (`python3 -m http.server`) and open http://localhost:8000/index.html .
  Opening the files directly with `file://` will not work, because the camera needs a secure
  origin.

## Licence

MIT, see [LICENSE](LICENSE).
