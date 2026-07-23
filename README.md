# Al Janoub Stadium — 3D Interactive Digital Twin Dashboard

An interactive 3D stadium visualisation dashboard with live sensor simulation, layer controls, and zone-based occupancy monitoring. Created using NebulaCloud Studio.

## Overview

This application provides an interactive, browser-based 3D exploration experience of a football stadium modelled on Al Janoub Stadium (Al Wakrah, Qatar). The procedurally generated 3D model includes detailed architectural features such as a three-tier elliptical seating bowl, a sweeping tensile roof canopy, floodlight towers, entry gates and a full football pitch with field markings.

A dashboard overlay provides operational context: live-updating environmental sensor values, per-zone occupancy metrics, camera preset navigation and layer visibility toggles. The application was built entirely using NebulaCloud Studio as a single self-contained HTML document with no build step, no server-side component and no framework installation required.

[![Al Janoub Stadium Digital Twin](assets/social-preview.png)](https://studio-public-demos.github.io/stadium-digital-twin/)

**[▶ Open Live Demo](https://studio-public-demos.github.io/stadium-digital-twin/)**

## What It Does

| Capability | Description |
|---|---|
| 3D stadium exploration | Freely orbit, pan and zoom around a detailed procedurally generated stadium model with shadows and atmospheric effects |
| Layer visibility toggles | Independently show or hide structure, seating tiers, roof canopy, pitch and an occupancy heatmap layer |
| Zone-based occupancy | Eight stadium zones with colour-coded 3D markers, hover tooltips and click-to-select showing capacity and occupancy |
| Live sensor dashboard | Six environmental sensors (temperature, humidity, wind, noise, CO₂, light) update every three seconds with simulated streaming data |
| Camera preset navigation | Five one-click views (overview, pitch level, concourse, roof structure, top-down) with smooth animated transitions |
| Keyboard shortcuts | Press 1–5 for camera presets, R to toggle auto-rotate, Escape to deselect |
| Responsive layout | Panels adapt to desktop, tablet and mobile viewports; touch-compatible orbit controls |

## Why It Matters

Stadium operators, event planners and facility managers often rely on static 2D plans or vendor-specific BIM viewers that require installed software and technical training. A browser-based interactive 3D dashboard makes stadium spatial data immediately accessible to any stakeholder with a web connection.

This application demonstrates how procedural 3D generation combined with live data simulation can create a lightweight, shareable alternative to heavy BIM viewers. The zone-based occupancy view helps operations teams understand crowd distribution at a glance. Layer toggles let different disciplines — structural engineers, seating planners, roof maintenance — see only what they need. The result is faster communication, easier stakeholder review and a clearer shared understanding of the facility.

## Intended Users

| Audience | Relevant Application |
|---|---|
| Stadium operations managers | Monitoring zone occupancy and gate status during events |
| Facility maintenance teams | Inspecting structural layers and roof canopy independently |
| Event planners and safety officers | Visualising crowd distribution across stands and corners |
| Architects and engineers | Presenting stadium concepts to non-technical stakeholders |
| Smart-city and IoT integrators | Demonstrating how sensor data can overlay a 3D facility model |

## Technical Highlights

| Capability | Technology or Method |
|---|---|
| 3D rendering | Three.js via ES module import maps with WebGL |
| Procedural geometry | Custom BufferGeometry for elliptical seating bowl, tensile roof canopy and pitch markings |
| Camera controls | OrbitControls with damping, polar angle clamping and animated transitions |
| Interaction | Three.js Raycaster for zone marker hover and click detection |
| Live data simulation | JavaScript setInterval with randomised sensor value fluctuation |
| Layer management | Separate Three.js Group objects toggled via visibility property |
| UI framework | Vanilla HTML, CSS and JavaScript — zero build step, zero dependencies beyond the Three.js CDN |
| Deployment | GitHub Pages from a single self-contained index.html |

## Technical Scope and Limitations

- The 3D stadium model is procedurally generated from architectural parameters and is an **illustrative visualisation**, not an imported BIM or CAD file. It was modelled after the publicly documented layout of Al Janoub Stadium but does not represent as-built geometry.
- Environmental sensor values are **randomised simulations** updated every three seconds. They are not connected to real IoT hardware, building management systems or telemetry streams. This dashboard demonstrates the concept of a live digital twin interface, not a production-connected digital twin.
- Zone occupancy percentages are **static example data** representing plausible match-day conditions. No real crowd data or ticketing system integration is present.
- Structural elements (roof, columns, bowl) use simplified geometric representations. No structural analysis, load calculation or engineering validation has been performed.
- This application should not be used for safety-critical capacity management, structural assessment or any operational decision-making without connecting real data sources.

## Project Structure

```text
stadium-digital-twin/
├── index.html              # Main application (self-contained)
├── README.md               # Project documentation
├── LICENSE                 # MIT License
├── ATTRIBUTIONS.md         # Third-party attribution
├── .gitignore
└── assets/
    ├── screenshot.png      # Application screenshot
    └── social-preview.png  # Repository social preview image
```

## Quick Start

```bash
git clone https://github.com/studio-public-demos/stadium-digital-twin.git
cd stadium-digital-twin
python -m http.server 8080
```

Then open `http://localhost:8080` in a modern browser (Chrome, Edge or Firefox).

No installation, build step or package manager is required. The application loads Three.js from unpkg CDN.

## Deployment

This project is deployed using GitHub Pages from the default branch root.

Live demo: **[https://studio-public-demos.github.io/stadium-digital-twin/](https://studio-public-demos.github.io/stadium-digital-twin/)**

## Attribution

- **Three.js** (MIT License) — 3D rendering library loaded via unpkg CDN. Copyright © 2010-2024 Three.js authors.
- **OrbitControls** (MIT License) — Camera control addon from the Three.js examples directory.

No external 3D models, textures or datasets were used. All geometry is procedurally generated within the application.

See [ATTRIBUTIONS.md](ATTRIBUTIONS.md) for full licence details.

## Built with NebulaCloud Studio

This project was created using [NebulaCloud Studio](https://nebulacloud.studio), an agentic application-building platform for engineering, scientific, geospatial and interactive digital workflows.

NebulaCloud Studio helps domain professionals turn ideas, models, datasets and algorithms into usable, deployable applications.

## Build Your Own Interactive Application

Working with facility models, sensor data or 3D spatial information?

Explore the live demo and see how your technical workflow could be transformed into an interactive application.

**[Explore NebulaCloud Studio](https://nebulacloud.studio)**

## Related Demos

- [GeoVision Pro — 3D Geospatial Showcase](https://github.com/studio-public-demos/geovision-pro-showcase)
