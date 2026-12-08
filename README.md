# FORMA Studio — Interactive 3D Furniture Configurator

Human–Computer Interaction course project  
Abhay Panjeta and Jaswinder Singh Jattana · Acadia University

**[Try FORMA Studio in your browser](https://jaswinderjattana-gdev.github.io/FORMA-Studio/)**

![Chelsea Loveseat with different fabrics on the seat cushions and body](docs/MainFORMA.webp)

*Development preview from the [project paper](docs/FORMA_Studio_Paper.pdf).*

## Overview
FORMA Studio is a browser-based 3D furniture customizer designed around direct manipulation, immediate visual feedback and reversible exploration.

## Run the project
1. Open the project folder containing `index.html` in Visual Studio Code.
2. Install the Live Server extension if necessary.
3. Right-click `index.html` and select **Open with Live Server**.
4. Use a modern WebGL2-capable browser (Chrome, Edge or Firefox). An internet connection is required to load Three.js 0.180.0 from jsDelivr. Do not open the HTML via `file://` because the browser may block asset loading.

Alternative: run `python -m http.server 8000` from the project root and open `http://localhost:8000/`.

## Features and controls
- Choose the Miller Sectional or Chelsea Loveseat and select from nine fabric swatches.
- Click an upholstered area to edit it, or use **Whole sofa** to apply a fabric to all areas.
- Drag to orbit and scroll to zoom. Use camera presets and Reset view to inspect the model.
- Toggle Dimensions for approximate floor measurements; the full width, depth and height are listed in the viewer.
- Inspect fabric textures and switch between neutral, warm and cool studio lighting.
- Undo, redo or reset upholstery changes. Save Image exports a PNG of the current preview.
- Save up to 12 designs, restore or delete saved designs, and view/export a JSON design summary. Current upholstery and saved designs are stored locally in the browser, not on a server.

## Implementation
- `index.html`: application layout and Three.js import map.
- `style.css`: responsive interface and visual styles.
- `js/main.js`: rendering, model loading, material selection, interaction, history and local storage.
- `assets/FurnitureExport/`: GLB sofa models, material metadata, texture maps and thumbnails.

## Credits and dependencies
- Three.js (MIT): https://github.com/mrdoob/three.js (version 0.180.0, including OrbitControls, GLTFLoader and RoomEnvironment).
- Furniture assets and upholstery textures prepared/exported from Blender for the project; third-party sofa assets sourced from BlenderKit (Miller Sectional and Chelsea Loveseat, attributed to Ollie in project development notes). Original asset rights remain with their respective creators. Exact asset listing URL : https://www.blendkit.com/asset-gallery-detail/144b37dc-c184-4379-9b4b-4d8b893b882b/ | https://www.blendkit.com/asset-gallery-detail/6880f6ec-b2ba-4ed2-8ee7-00974318e2b8/


## Limitations
Furniture measurements are estimates (Miller 280 × 170 × 85 cm; Chelsea 190 × 90 × 80 cm), not verified product specifications. Fabric appearance depends on display and lighting. Rendering performance depends on device capabilities. Saved designs are specific to the browser and origin and may be lost if storage is cleared. Mobile and keyboard interaction could be expanded.


