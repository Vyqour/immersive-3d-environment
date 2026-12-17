# Immersive 3D Environment

A reusable immersive web development starter built with React, Vite, Three.js and React Three Fiber.

It ships with a realtime 3D scene - a floating, orbitable object with bloom, vignette, contact shadows and a starfield - plus a minimal overlay UI, so you can swap in your own content and ship an immersive experience quickly.

## Requirements

- Node.js 20 or newer
- npm 10 or newer

## Setup instructions

Install dependencies:

```bash
npm install
```

Start the development server:

```bash
npm run dev
```

Open port 5173 in Codespaces. GitHub Codespaces forwards this port automatically; if it is not forwarded, open the forwarded address for port 5173 manually. The dev server is bound to 0.0.0.0:5173 with strictPort enabled, so it always uses that port.

Build for production:

```bash
npm run build
```

Preview the production build:

```bash
npm run preview
```

## Project structure

```text
|-- index.html          # HTML entry point, mounts #root and loads /src/main.jsx
|-- package.json        # Scripts and dependencies (React, Three.js, R3F, GSAP, Leva, Zustand)
|-- vite.config.js      # Vite config, dev server on 0.0.0.0:5173 with strictPort
|-- .gitignore          # Ignores node_modules, dist, env files, logs and editor settings
`-- src/
    |-- main.jsx        # React root, renders App into #root
    |-- App.jsx         # Canvas, scene contents, lights, postprocessing and overlay UI
    |-- index.css       # Global styles, font imports and base resets
    `-- scene.css       # Layout and styling for the overlay experience UI
```

## Available scripts

| Script | Description |
| --- | --- |
| `npm run dev` | Starts the Vite dev server on 0.0.0.0:5173 |
| `npm run build` | Builds the production bundle into dist/ |
| `npm run preview` | Serves the production build locally |
