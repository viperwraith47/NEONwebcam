# ✋ NeonWebcam — draw on a canvas with your hands

<p align="center">
  <img src="favicon.svg" width="96" height="96" alt="NeonWebcam icon">
</p>

NeonWebcam turns your webcam into a touchless drawing canvas. Raise a finger, drag your hand through the air, and a neon stroke follows your fingertip — no stylus, no tablet, nothing to install. Three gestures map to three tools, and everything runs in the browser, on your machine.

---

## ✨ Features

- **✋ One-finger draw** — hold your index finger out and move it like a pen.
- **🖐️ Pan the canvas** — two fingers slide the whole drawing around, like dragging paper across a desk.
- **🤏 Pinch erase** — touch thumb and index together to sweep an eraser over any part of the canvas.
- **🎨 Custom brushes** — pick from eight neon colors and adjust brush size live.
- **↩️ Full canvas kit** — undo the last stroke, clear the canvas, or download your work as a PNG.
- **📺 Live HUD** — a real-time badge shows exactly which tool is active.
- **🔒 On-device privacy** — hand tracking runs locally in your browser; your camera feed never leaves your machine.

---

## 🛠️ How It Works

A webcam frames is fed through a hand-tracking model; each frame's landmarks are classified into a gesture, which drives a canvas command.

```
Webcam frame → MediaPipe Hands → hand landmarks → gesture classifier → canvas action
        (CDN)                        (in-browser)   (draw / pan / erase)
```

### Under the hood

- **MediaPipe Hands** (loaded from the jsDelivr CDN) detects 21 hand landmarks per frame.
- A small gesture rule detects which fingers are extended to pick the active tool — index out draws, index + middle moves, thumb + index pinch erases.
- **Canvas 2D API** renders the drawing layer and the live camera preview.
- The landing page (`index.html`) and the app (`app.html`) are plain HTML/CSS/JS with no build step.

---

## 🚀 Run It Yourself

The project is a static website — no build or install required.

**Run locally:**

```bash
# from the project root
python3 -m http.server 8000
```

Then open `http://localhost:8000` (the landing page) and press **Start drawing** to open the app at `app.html`. A local server is recommended — the landing page uses ES modules, which browsers block over `file://`. Grant camera access when prompted, and once hand tracking loads you're ready to draw.

**Deploy to GitHub Pages:**

1. Push this repository to GitHub.
2. In **Settings → Pages**, deploy from the `main` branch, root directory.
3. Your site is live at `https://<user>.github.io/<repo>/`.

---

## 🔐 Privacy & Licensing

- **Privacy** — The camera feed is processed entirely in your browser. The only external requests are the MediaPipe libraries loaded from the jsDelivr CDN; your video and drawings are never uploaded. Saved drawings are downloaded locally as PNG files.
- **License** — Released under the [MIT License](LICENSE). Free to use, modify, and adapt.

---

## 🤝 Credits

- **MediaPipe Hands & Camera Utils** — hand tracking and camera plumbing ([Google MediaPipe](https://mediapipe.dev)).
- Fonts: Schibsted Grotesk and JetBrains Mono via Google Fonts.
