Arabian Horse 3D Interactive Experience

An interactive browser-based 3D Arabian horse visualization combining WebGL graphics, Three.js, animation controls, camera systems, and an Arabic cinematic interface.

The project explores how a traditional Arabian visual theme can be presented through a modern interactive 3D web experience.

Overview

The experience places a 3D Arabian horse inside an interactive environment with configurable visual and camera settings.

It was created as an experiment in browser-based 3D graphics, interface design, animation, and AI-assisted development.

Features

- Interactive WebGL 3D scene
- Arabian horse visualization
- Multiple horse coat colors
- Interactive camera controls
- Camera presets
- Environment and lighting variations
- Sunset and night visual environments
- Horse movement and animation controls
- Adjustable movement speed
- Smooth cinematic camera moves and auto-orbit
- Animated shader sky: moving clouds, sunset rays by day; stars, crescent moon and the Milky Way by night
- Procedural desert dunes, rocks, dry grass, palms, a camp tent and flickering lanterns
- Rotating Arabic verses about the Arabian horse (100 texts, advancing every 10 seconds)
- Image-based environment reflections and per-lighting coat grading
- Responsive interface
- Arabic-focused visual design
- Loading screen and model fallback handling

Technologies

- HTML5
- CSS3
- JavaScript
- Three.js
- WebGL
- GLTF / GLB
- GLTFLoader
- OrbitControls
- Responsive Web Design

Development

This project was developed as an AI-assisted 3D web development experiment.

Muse 1.3 xhigh was used as part of the design and development process, particularly for exploring the interface and visual presentation.

The implementation combines AI-assisted design direction with JavaScript-based scene management, including:

- 3D scene initialization
- Camera controls
- Lighting
- Environment configuration
- Animation handling
- User interaction
- Responsive behavior

Learning Goals

The project explores:

- Browser-based 3D graphics
- WebGL development
- Three.js
- 3D camera systems
- Lighting and environment design
- Animation controls
- Interactive UI/UX
- Arabic visual interfaces
- AI-assisted frontend development

Technical Notes

The project uses a GLB/GLTF-based 3D workflow.

A fallback procedural model can be used when the external 3D asset cannot be loaded, allowing the experience to remain functional during development or when an asset is unavailable.

Running Locally

The project is a single self-contained `index.html` (Three.js r128 and the horse model are loaded from CDNs, so an internet connection is required). Serve it over HTTP — ES modules and GLTF loading are restricted under `file://` in some browsers:

```bash
python -m http.server 8000
# then open http://localhost:8000
```

Notes:

- If the external GLB model cannot be fetched within 15 seconds, a built-in procedural fallback horse is shown instead.
- Planned upgrade: migrate Three.js from the deprecated r128 global build to ES modules (r160+) with `importmap`, and bundle the GLB asset locally instead of hotlinking it.

Project Status

Experimental 3D web visualization and learning project.
