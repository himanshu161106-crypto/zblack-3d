# ZBL▲CK 3D

**Describe it. Get a 3D model.** — Bolo kya banana hai, model ban jayega.

ZBLACK 3D turns a plain-language description (Hindi, Hinglish or English) into a detailed 3D model you can rotate, refine by talking to it, and export for Blender, games, animation or 3D printing.

- **Works offline** — the brain runs on your own laptop through [Ollama](https://ollama.com). No internet, no account.
- **Runs on any Windows laptop** — NVIDIA GPU, AMD/Intel built-in graphics, or CPU only. GPU makes it faster; CPU still works.
- **Talk to edit** — "pair thode lambe karo", "add 6 bolts on the lid" — the model updates, with undo.
- **Reference photo** — attach a picture (with a vision model) to match its shape and colours.
- **Export** — `.glb` (Blender / game engines / animation), `.stl` (3D printing), `.obj`, and `scene.json` to reopen later.
- **Optional Claude API** — paste your own Anthropic API key for the highest-detail results.

## Download

Get **`ZBLACK3D-v0.1.0-windows.zip`** from the [Releases](../../releases) page, extract it, and run `ZBLACK3D.exe`. One file, nothing to install.

## Quick start

1. Install **Ollama** from <https://ollama.com/download> (one time).
2. Double-click **ZBLACK3D.exe** — it opens in your browser.
3. Open **Settings → Download** to fetch the offline brain (default `qwen2.5-coder:7b`, about 4.7 GB, one time).
4. Type what you want, press **Naya banao**. Then keep refining with **Isme badlo**.
5. **Laptop me save** stores `.glb`, `.stl`, `.obj`, `scene.json` and a preview image in `Documents\ZBLACK3D\`.

Windows may show a SmartScreen warning because the app is new and unsigned: click **More info → Run anyway**.

## System requirements

| | Minimum | Better |
|---|---|---|
| OS | Windows 10/11 64-bit | |
| RAM | 8 GB | 16 GB+ |
| GPU | not required | NVIDIA with 6 GB+ VRAM |

On CPU a model can take 1–5 minutes; with a GPU it is usually under a minute.

## How it works

The AI writes a structured description of the object — parts like boxes, cylinders, revolved profiles, extruded outlines, curved tubes and repeated patterns, each with size, position and material. ZBLACK 3D builds that into a real 3D mesh. This makes it strong at objects, machines, props, buildings and gadgets with exact proportions.

## Roadmap

- Neural mesh mode (TRELLIS / Hunyuan3D / TripoSR) for organic shapes — faces, cloth, creatures — on NVIDIA GPUs
- Textures and materials library
- Scene mode: several objects, camera and lights, for animation shots
- Rule-based offline templates that need no AI at all

## License

© 2026 Himanshu. All rights reserved. Source code will be published once a license is chosen.
