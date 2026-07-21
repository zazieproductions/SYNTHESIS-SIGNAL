# SYNTHESIS // Audiovisual Environment

A browser-based audiovisual instrument that transforms uploaded audio into a reactive 3D composition, live spectral analysis, and oscilloscope visualization.

SYNTHESIS combines the Web Audio API with Three.js to create a creative-technology interface inspired by modular synthesis, node-based media systems, digital signal processing, and professional audiovisual software.

## Core systems

- **Audio-file input** for MP3 and WAV sources
- **Web Audio analysis** with a 2048-point FFT
- **Reactive Three.js scene** built around procedural torus-knot geometry
- **Particle-field visualization** with audio-responsive movement
- **Frequency spectrum analyzer**
- **Time-domain oscilloscope**
- **Transport controls** for playback, pause, stop, and reset
- **Visual parameter controls** for geometric complexity and displacement
- **Node-editor-inspired interface** with project hierarchy and modulation routing
- **Performance readouts** for frame rate and simulated CPU load

## Technology

- HTML5
- CSS
- JavaScript
- Web Audio API
- Canvas 2D
- Three.js
- Tailwind CSS CDN

## Run locally

No package manager or build process is required.

1. Clone or download the repository.
2. Open `index.html` in a modern desktop browser.
3. Load an MP3 or WAV file using the **Source Input** panel.
4. Press **Play** to activate the audio-reactive environment.

For the most reliable browser behavior, serve the folder locally:

```bash
python3 -m http.server 8000
```

Then open `http://localhost:8000`.

## Repository structure

```text
.
├── index.html
├── README.md
├── CONTRIBUTING.md
├── .gitignore
├── docs/
│   ├── ARCHITECTURE.md
│   └── FEATURE-MAP.md
└── .github/
    └── ISSUE_TEMPLATE/
        ├── bug_report.md
        └── feature_request.md
```

The application intentionally remains in one deployable HTML file. This makes it easy to archive, remix, exhibit, host through GitHub Pages, or use as a prototype before separating the visual, audio, and interface systems into modules.

## Repository readiness

This upload package has been checked and corrected for:

- embedded JavaScript syntax
- missing or duplicate HTML element IDs
- repeated Web Audio output connections
- safe pause and stop behavior
- direct GitHub Pages compatibility
- accidental dependency and build-folder inclusion

## GitHub Pages

This project can be published directly through GitHub Pages:

1. Open the repository's **Settings**.
2. Select **Pages**.
3. Choose **Deploy from a branch**.
4. Select the `main` branch and `/ (root)`.
5. Save.

## Design direction

SYNTHESIS treats audio analysis as an expressive visual material rather than a background effect. Its interface borrows from DAWs, modular patching environments, VJ software, and realtime graphics workstations to frame the browser as a playable audiovisual laboratory.

## Current scope

This is an experimental front-end prototype. Audio processing and visualization happen locally in the browser. Uploaded files are not transmitted to a server.

## Roadmap

- Microphone and live-input support
- Exportable stills and video capture
- MIDI mapping
- Additional geometry modes
- Configurable FFT resolution
- Modular visual-routing presets
- WebGL post-processing
- Mobile and reduced-motion layouts
- Preset save/load support

## Documentation

- [Architecture](docs/ARCHITECTURE.md)
- [Feature map](docs/FEATURE-MAP.md)
- [Contributing](CONTRIBUTING.md)
