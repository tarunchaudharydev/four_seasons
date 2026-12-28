# Four Seasons 🌸

An interactive 3D visualization of nature's seasonal cycle, built using **Three.js, WebGL, and custom GLSL shaders**.

Watch a procedurally generated tree transform through four seasons: Winter, Spring, Summer, and Autumn. Each transition brings changes to the tree, foliage, atmosphere, lighting, and surrounding environment.

## ✨ Features

- **Procedural 3D Tree:** A tree generated using recursive branching algorithms.
- **Four Seasonal Transitions:** Experience Winter, Spring, Summer, and Autumn through animated visual transitions.
- **Dynamic Foliage:** Cherry blossoms transform into green leaves, autumn foliage, and eventually fall away.
- **Custom GLSL Shaders:** GPU-based rendering effects for foliage, lighting, environmental effects, and seasonal transitions.
- **Particle Effects:** Animated snowfall, floating petals, fireflies, and falling autumn leaves.
- **Atmospheric Lighting:** Dynamic ambient lighting, moonlight, glowing lanterns, and environmental fog.
- **Post-processing:** Bloom, vignette, and subtle film grain for a cinematic appearance.
- **Interactive Camera:** Rotate and explore the 3D environment using mouse or touch controls.
- **Regrow Animation:** Restart the tree's growth cycle whenever you want.

## 🛠️ Technologies Used

| Technology | Purpose |
|---|---|
| HTML5 | Application structure |
| CSS3 | Interface styling |
| JavaScript (ES Modules) | Application logic |
| Three.js | 3D rendering |
| WebGL | GPU-accelerated graphics |
| GLSL | Custom vertex and fragment shaders |
| OrbitControls | Interactive camera movement |

Three.js version: `0.170.0`

## 🚀 Getting Started

### Prerequisites

- A modern browser with WebGL support.
- An active internet connection to load Three.js from jsDelivr.
- A local development server.

### Installation

**1. Clone the repository**

```bash
git clone https://github.com/tarunchaudharydev/four_seasons.git
```

**2. Navigate to the project directory**

```bash
cd four_seasons
```

**3. Start a local development server**

Using Python:

```bash
python -m http.server 8000
```

Alternatively, open the project using the Live Server extension in VS Code.

**4. Open the application**

Visit:

```text
http://localhost:3000
```

The application should now be running in your browser.

## 🎮 Controls

| Control | Action |
|---|---|
| Next season | Move to the next seasonal transition |
| Grow again | Restart the tree growth animation |
| Spacebar | Trigger the next season |
| Mouse drag / Touch drag | Rotate the camera |
| Scroll / Pinch | Zoom in and out |

## 🌱 How It Works

The application creates a procedural tree using recursive branching.

Each branch is represented by geometric segments. Smaller branches are generated recursively to form the tree structure.

The foliage is rendered using instanced geometry, allowing thousands of blossoms and leaves to be displayed efficiently.

Custom GLSL shaders control the appearance and transformation of the foliage. Seasonal changes are driven by animated shader uniforms and timed transitions.

The four seasons have distinct visual characteristics:

- **Winter:** A cold atmosphere with snow-covered branches and falling snow.
- **Spring:** Pink cherry blossoms emerge, creating a blooming environment.
- **Summer:** Green foliage fills the tree, accompanied by fireflies.
- **Autumn:** Leaves turn warm shades of red, orange, and yellow before falling.

Each seasonal transition travels across the tree as a wave of light, creating the effect of nature changing from its roots to its branches.

## 📁 Project Structure

```text
four_seasons/
│
├── index.html       # Main HTML document
├── index.css        # Application styling
├── index.js         # Three.js scene and animation logic
└── README.md        # Project documentation
```

## ⚡ Performance

The project uses GPU-accelerated rendering and instanced geometry to manage large numbers of visual elements.

Some of the generated elements include:

- Approximately 26,000 foliage instances.
- Approximately 22,000 glowing particle points.
- Approximately 4,000 environmental particles.

Performance may vary depending on the browser, graphics hardware, and device capabilities.

---

*Four seasons. One tree. An endless cycle of change.*