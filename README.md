# ZBL▲CK 3D

**Make 3D models with your own hands.** — Apne haath se 3D model banao.

ZBLACK 3D is a fast, offline 3D modelling app for Windows. Pick shapes or ready items, shape them, give them real materials, render photos and videos, check them for 3D printing, and export to Blender, games, AR or a slicer.

## What's inside (v0.5.0)

**Modelling**
- 16 shapes: box, rounded/chamfered box, sphere, cylinder, cone, donut, capsule, plane, gem, revolved profile, 2D outline → 3D, pipe, text, knot, real screw thread, group
- **Boolean** union / subtract / intersect (editable — ungroup to change the inside parts), **hole parts** you can drop in and "apply"
- **Mesh edit**: select points, edges or flat faces; move with soft selection; extrude, inset, delete, merge, weld, flip / fix normals
- Mirror (X/Y/Z, in place or as a copy), repeat in a row or circle, group / ungroup, **components** (save your own reusable parts)
- **Multi-select** (Shift+click): move together, align, distribute, equal gaps, stack face-to-face
- **Parametric**: type `=w*2` in any size box and change `w` in Variables; type `25mm` or `3cm` anywhere
- **Measure** distance and angle with corner snapping; dimensions stay on the model

**Look & render**
- Material library (wood, steel, chrome, gold, plastic, rubber, fabric, concrete, brick, marble, glass, frosted glass, car paint, ceramic, neon, gem…), your own photo textures, roughness and normal maps, Box / Cylinder / Sphere / Planar UV
- Environments: studio, outdoor, indoor, white, night, sunset — with strength and rotation
- Lights you place (bulb, spot, sun) and saved cameras with presets (product, isometric, top, front, side)
- **Render ▶** photo-like PNG up to 4K: soft shadows, ambient occlusion, transparent background, crop region, all cameras at once, watermark / logo
- **Video 🎬** MP4 or GIF: turntable, model spin, fly-in, **camera path** through saved cameras; part animation (spin, bob, pulse) and **timeline keyframes**; Shorts / Reels 1080×1920

**3D printing**
- One-click check with a **0–100 printability score**: watertight, open / non-manifold edges, overhangs, thin walls, volume
- Auto repair (weld, fill holes, fix normals), auto orientation, place on bed, "Make Printable"
- Export **STL and 3MF in millimetres** (opens directly in Cura, PrusaSlicer, Bambu Studio), one STL per part

**Library — 1,412 ready items**: shapes, line art, letters, solids, knots, springs, pottery, chess, furniture, buildings, vehicles, nature, machine parts, sci-fi, household, **Geometry Class 6–12** (live volume / surface-area formulas), **simple machines**, **Indian monuments** (Taj Mahal, Qutub Minar, India Gate, Charminar, Gateway of India, Lotus Temple, Sanchi Stupa, Konark wheel, Ashoka Chakra, Hawa Mahal), **school projects**, **joints & connectors**, **threads M3–M20**. Search, favourites and recent items.

**Files**: import OBJ / STL / GLB / GLTF (auto-scale, centre, ground); export GLB, STL, 3MF, OBJ, USDZ (AR), scene.json, parts list (CSV) and step-by-step **assembly instructions**.

**Easy to learn**: first-launch tutorial, guided projects (pen stand, name plate), an in-app **Book in 8 languages** (English, हिन्दी, Hinglish, मराठी, বাংলা, தமிழ், తెలుగు, ગુજરાતી), Classroom mode, Teacher / Student mode.

**Comfort**: layers, isolate, ghost mode, exploded view, history list, custom keyboard shortcuts, performance mode, auto-save with recovery, update checker.

## Download

From the [Releases](../../releases) page:

- **`ZBLACK3D-Setup-v0.5.0.zip`** → run the setup: installs for your user (no admin), adds Start menu + Desktop shortcuts, uninstall from Settings → Apps.
- or **`ZBLACK3D-v0.5.0-windows.zip`** → portable, just run `ZBLACK3D.exe`.

Windows may show a SmartScreen warning because the app is not code-signed yet: **More info → Run anyway**.

Windows 10/11 64-bit, NVIDIA, AMD or Intel graphics. An Android version is planned.

## Controls

| Action | Keys |
|---|---|
| Select / add to selection | click / Shift+click |
| Move · Rotate · Scale | W · E · R |
| Copy · delete · focus | Ctrl+D · Delete · F |
| Undo · redo · save | Ctrl+Z · Ctrl+Y · Ctrl+S |
| Library · Line · Measure · Render · Group · Isolate · Timeline | L · N · M · P · G · I · T (changeable) |
| Edit mesh | Tab |
| Play animation | Space |

Saved work goes to `Documents\ZBLACK3D\`.

## Credits

Built on [three.js](https://threejs.org) (MIT). Video files are written with mp4-muxer / webm-muxer (MIT), GIFs with gifenc (MIT), zip with JSZip and fflate (MIT). Boolean operations follow the BSP method of csg.js by Evan Wallace (MIT). Text uses the Helvetiker font (© 2004 MAGENTA Ltd., free license included with the app).

## License

© 2026 Himanshu. All rights reserved. Source code will be published once a license is chosen.
