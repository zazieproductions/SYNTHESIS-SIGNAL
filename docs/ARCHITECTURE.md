# Architecture

## Overview

SYNTHESIS is implemented as a static, client-side audiovisual application. The current prototype keeps markup, styling, audio logic, and rendering logic in `index.html` so the work can be deployed without a compilation step.

## Signal flow

```text
Uploaded audio file
        │
        ▼
HTMLAudioElement
        │
        ▼
Web Audio API AudioContext
        │
        ├──► AnalyserNode ──► frequency-domain data
        │                         ├──► spectrum canvas
        │                         └──► Three.js visual modulation
        │
        └──► time-domain data
                                  └──► oscilloscope canvas
```

## Rendering systems

### Three.js stage

The central viewport renders a procedural 3D scene. Audio-analysis values are translated into motion and deformation parameters that influence the visual composition.

### Spectrum analyzer

A Canvas 2D surface represents frequency-domain amplitude data derived from the analyser node.

### Oscilloscope

A second Canvas 2D surface draws time-domain waveform data, providing a direct view of signal shape.

### Interface layer

The interface is structured as a workstation:

- source and transport controls on the left
- central realtime render stage
- visual parameters on the right
- audio-analysis workspace along the bottom

## External dependencies

The prototype loads the following resources from CDNs:

- Tailwind CSS
- Three.js r128
- Google Fonts

Because these resources are remote, the full visual experience requires an internet connection unless the dependencies are vendored locally.

## Future modular layout

A production refactor could use:

```text
src/
├── audio/
│   ├── AudioEngine.js
│   └── Analyzer.js
├── graphics/
│   ├── Scene.js
│   ├── GeometrySystem.js
│   └── ParticleSystem.js
├── ui/
│   ├── Transport.js
│   └── Parameters.js
└── main.js
```

The current single-file version is retained because it is immediately portable and easy to exhibit.
