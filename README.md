# J.A.R.V.I.S. // Holographic Particle Core

An interactive, real-time 3D holographic particle core rendered on HTML5 Canvas and controlled via webcam hand gestures using **MediaPipe Tasks Vision**.

## ✨ Features

* **1,000-Particle Fibonacci Sphere:** Depth-sorted 3D particles with additive holographic glow and perspective scaling.

* **GPU-Accelerated Hand Tracking:** Runs smoothly at 60 FPS using MediaPipe's WebGL delegate.

* **Intuitive Hand Gestures:**

  * **✊ Closed Fist (1 Hand):** Pause auto-rotation and manually spin the sphere in 3D space.

  * **🖐️ Open Hand (1 Hand):** Resume smooth automatic rotation.

  * **🙌 Two Hands:** Spread or bring your hands together to smoothly zoom in and out (`0.45x` – `4.00x`).

* **Live Telemetry HUD & PIP:** Displays real-time tracking status, zoom level, and a mirrored picture-in-picture hand skeleton preview.

## 🎮 Controls

| Input | Action | 
| ----- | ----- | 
| **1 Fist + Move** | Manual 3D rotation | 
| **1 Open Hand** | Resume auto-rotation | 
| **2 Hands (Spread/Pinch)** | Zoom in / out | 
| `Space` | Toggle pause / resume | 
| `F11` | Toggle fullscreen | 

## 🚀 Getting Started

Because modern browsers block webcam access (`getUserMedia`) and ES module imports when opening HTML files directly (`file://`), you need to serve the project over a local web server:

1. **Clone the repository:**

   ```bash
   git clone https://github.com/your-username/jarvis-particle-core.git
   cd jarvis-particle-core
   ```

2. **Start a local server:**

   * **Using Python:**

     ```bash
     python -m http.server 8000
     ```

   * **Using VS Code:** Right-click `index.html` and select **Open with Live Server**.

3. **Open in your browser:**
   Navigate to `http://localhost:8000` and allow webcam permissions when prompted.

## 🛠️ Built With

* **HTML5 Canvas 2D** — Custom 3D projection, depth sorting, and additive (`lighter`) glow rendering.

* **MediaPipe Tasks Vision (`@mediapipe/tasks-vision`)** — Real-time 21-point hand landmark detection.

* **Vanilla JavaScript (ES Modules)** — Zero build tools or external frameworks required.
