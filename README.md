# PuzzleCam — Gesture Capture

A hand-gesture-controlled photo booth app that runs completely in the browser. No install, no backend, no build step required.

---

## **DESCRIPTION**

PuzzleCam captures a photo using your hands as a frame, turns it into a 3x3 puzzle with a black-and-white photo booth filter, and lets you solve it using pinch gestures. When completed, it is saved to a downloadable photo strip.

---

## **SYSTEM REQUIREMENTS**

- **Browser:** Chrome or Edge (recommended), Firefox
- **Hardware:** Webcam
- **Internet connection:** Required to load the MediaPipe model (~10MB, first time only)
- **Local server:** Required to run the app (cannot be opened directly as a file)

---

## **INSTALLATION AND SETUP**

### 1. Clone the repository

```bash
git clone https://github.com/mishu006/Puzzle.git
cd Puzzle
```

### 2. Start a local server

The app uses ES modules and webcam access, so it must be served over HTTP.

You can use Python:

```bash
python -m http.server 5500 --bind 127.0.0.1
```

Or install the [Live Server](https://marketplace.visualstudio.com/items?itemName=ritwickdey.LiveServer) extension in VS Code and click **Go Live**.

### 3. Open in your browser

```text
http://localhost:5500
```

Allow webcam access when your browser prompts you.

---

## **PROJECT STRUCTURE**

```text
Puzzle/
├── index.html        # App entry point
├── app.js            # Complete logic (tracking, puzzle, gallery)
├── css/
│   └── styles.css    # Styles and layout
└── .gitignore
```

---

## **GESTURE CONTROLS**

| Gesture | Action |
|---|---|
| Both hands pinching | Freeze the area and start the countdown |
| One hand pinching a piece | Drag a puzzle piece |
| Closed fist (hold) | Save completed puzzle / Reset board |

---

## **HOW IT WORKS**

1. Show both hands to the camera and pinch to define the capture frame
2. Hold the pinch until the countdown starts — the photo is taken automatically
3. The photo is split into a 3x3 puzzle with a black-and-white photo booth filter
4. Rearrange the pieces using pinch gestures
5. Once complete, close your fist to save it to the strip with a shatter animation
6. Download the full strip once you have up to 3 puzzles saved

---

## **TECH STACK**

- **[MediaPipe Tasks Vision](https://developers.google.com/mediapipe)** `v0.10.14` — hand landmark detection
- **Canvas 2D API** — rendering, puzzle pieces, photo booth effect
- **JavaScript (ES Modules)** — no frameworks
- **CSS Custom Properties** — theming and layout

All external dependencies are loaded via CDN. No additional installation is required.

---

## **TROUBLESHOOTING**

### **Camera won't turn on**

Make sure no other app (Teams, Zoom, Discord, etc.) is currently using the camera in the background.

### **Model fails to load**

Check your internet connection. The MediaPipe model (~10MB) is downloaded from `storage.googleapis.com` and the runtime from `cdn.jsdelivr.net`. If either domain is blocked on your network, the app won't be able to start.

### **Black screen**

Make sure you are opening the app via a local HTTP server, not directly as a file from File Explorer.

### **Pinch gesture isn't detected**

Ensure good lighting and that both hands are visible to the camera. Bring your index finger and thumb closer together.

---

## **BROWSER COMPATIBILITY**

| Browser | Support |
|---|---|
| Chrome / Edge | Recommended |
| Firefox | Supported |
| Safari | Limited (may require additional permissions) |
| Mobile | Limited (desktop recommended) |

---

## **LICENSE**

MIT — free to use, modify, and share.
