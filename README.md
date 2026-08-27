# Priority Scan — Edge Impulse YOLO on the web

A single-page site that runs your trained Edge Impulse object detection model
on a single image you paste, drop, or upload — no webcam involved. It shows
the **single highest-confidence detection** as the "priority target" in a
side panel, with every other detection listed below it.

## 1. Export your model from Edge Impulse

1. Open your project in Edge Impulse Studio → **Deployment**.
2. Choose **WebAssembly (browser, SIMD)** as the deployment target.
3. Pick a model optimization (Quantized int8 is smaller/faster; Unoptimized
   float32 is usually more accurate) → click **Build**.
4. Unzip the download. You'll get three files you need:
   - `edge-impulse-standalone.js` (the WebAssembly engine)
   - `edge-impulse-standalone.wasm` (your trained model)
   - `run-impulse.js` (defines the `EdgeImpulseClassifier` class the engine uses)
5. Copy all three files into this same folder, next to `index.html`. Keep the
   filenames exactly as they are — `index.html` loads them by name.

Your folder should look like:

```
your-repo/
├── index.html
├── README.md
├── edge-impulse-standalone.js
├── edge-impulse-standalone.wasm
└── run-impulse.js
```

## 2. Test it locally (optional)

If you have Python installed, you can preview it on your own machine:

```bash
python -m http.server 8080
```

Then open `http://localhost:8080`. If you don't have Python, skip this —
GitHub Pages (below) serves the files correctly on its own.

## 3. Publish it on GitHub Pages

1. Create a new GitHub repo and upload all 5 files above into it.
2. In the repo, go to **Settings → Pages**.
3. Under **Build and deployment**, set **Source** to `Deploy from a branch`,
   pick your branch (e.g. `main`) and folder `/ (root)`.
4. Save. GitHub will give you a URL like
   `https://<your-username>.github.io/<repo-name>/`.
5. Open that URL — no camera permission needed for this version.

## How to use the page

- **Paste** an image with `Ctrl+V` (`⌘+V` on Mac) anywhere on the page —
  works with a screenshot you just copied, or an image copied from another
  app or webpage.
- **Drag and drop** an image file onto the dashed box.
- **Click** the dashed box to browse and choose a file.

As soon as an image comes in, the model runs once and shows the result.
Click **"Paste / choose another image"** to clear it and scan a new one.

## How "priority" is decided

The model returns a list of detections (label, confidence, bounding box) for
the image. The page sorts them by confidence and treats the top one as the
**priority target** — shown large in the side panel with a bold amber box
drawn around it. The rest are listed underneath, ranked but not called out.

If you'd rather prioritize by a fixed rule instead of raw confidence (e.g.
"a certain class always outranks the others regardless of confidence"), that
logic lives in the `renderResults()` function in `index.html` — replace the
`sort` line with your own ranking rule.

## Troubleshooting

- **"Add your model files" screen won't go away** — the three model files
  aren't sitting next to `index.html`, or you opened the page via `file://`
  instead of a server (use GitHub Pages or a local server).
- **Pasting does nothing** — make sure you actually copied an *image*
  (screenshot or right-click → Copy image), not just a file path or text.
- **Boxes look mispositioned** — the image is cropped to fill the model's
  square input, matching what the model actually saw; a very wide or tall
  source image will have its edges cropped in this preview.
