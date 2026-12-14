# 3D Asset Viewer

A browser-based viewer for presenting 3D assets. Nothing to install: open the page, drop a model, present it.

**Open it:** https://bensounddesigner.github.io/visionneuse3D/

## What it does

- Opens GLB, GLTF, FBX, OBJ (+ MTL), DAE, 3DS, 3MF, STL, PLY, USDZ and WRL, with their textures (drop the whole folder).
- HDRI lighting (5 built in, or drop your own `.hdr` / `.exr`), exposure, tone mapping, background, ground shadow.
- Display modes: shaded, clay, wireframe, normals, UV checker, and quad topology views.
- Materials: apply your own PBR textures. Names such as BaseColor, Normal, Roughness or ORM are recognised; packed maps (ORM, ARM, MRAO, Unity mask map) are checked channel by channel. Normal maps are read bit-exact (16-bit PNG included) with MikkTSpace tangents.
- Presentation mode, editable title, turntable.
- Exports: supersampled PNG screenshots and 360° turntable videos in MP4 (up to 4K, 60 fps), with "Save as" in Chrome and Edge.

Files stay on your computer: models and textures are opened by the browser and never uploaded.

Best in Chrome or Edge (frame-by-frame MP4 export and "Save as"). Firefox and Safari work too, with real-time video recording instead.

## Host it yourself

Upload the content of this repository (or of `3d-asset-viewer.zip`) to any web host and open `index.html` through the site address. It must be served over http(s): opening `index.html` from the disk does not work, because browsers block JavaScript modules loaded from files.

Everything is local, no external service is used.

## Credits

- [three.js](https://threejs.org) r170, MIT licence (`lib/three/LICENSE`)
- [mp4-muxer](https://github.com/Vanilagy/mp4-muxer) 5.2.2, MIT licence (`lib/mp4-muxer/LICENSE`)
- HDRIs from [Poly Haven](https://polyhaven.com), CC0
