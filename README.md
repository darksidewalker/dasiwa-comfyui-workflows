# DaSiWa ComfyUI Workflows

ComfyUI workflow collection for various video and image generation pipelines.

## Workflow Categories

| Folder | Description | Status |
|--------|-------------|--------|
| C-AiO | WAN 2.2 All-in-One | ✅ Active |
| C-CA | Combine and Audio | ❌ Deprecated |
| C-EX | Experimental | ❌ Deprecated |
| C-FLF2V | Frame-to-Video | ❌ Deprecated |
| C-I2V | Image-to-Video | ❌ Deprecated |
| C-LTX2 | Lightricks LTX 2 (2.3 and 2.5 compatible) | ✅ Active |
| C-MMH3 | MiniMax H3 | ✅ Active |
| C-S2V | Scene-to-Video | ❌ Deprecated |
| C-SVI | WAN 2.2 with SVI 2.0 | ✅ Active |
| C-TI2I | Text/Image-to-Image | ✅ Active |
| C-WLTX | Wan + LTX Hybrid | ❌ Deprecated |

## LTX 2 (`C-LTX2/`)

One folder for all LTX 2 workflows: the old LTX 2 (1.0) file, the LTX 2.3 history and the current LTX 2.3/2.5-compatible OmniForge. Latest: `DaSiWa LTX OmniForge C-LTX2-53.json`.

- **LTX 2.3 and LTX 2.5 in one workflow.** For 2.5 swap the text encoder (Gemma 4, single file with the projection baked in) and the video VAE; the audio VAE is shared. Same frame grid, canvas and audio layout. Dev: 15 steps / CFG 3.0-3.5, distilled: 8 steps / CFG 1.
- **Speed · Fast** switch: Comfy Kitchen INT8 attention and Spark 20% sparse attention (measured: 135 s to 110 s at 241 frames, 1280x704). Off keeps PyTorch attention.
- Older `C-LTX23-*` files were renamed to `C-LTX2-*` (numbers unchanged, history preserved via `git mv`).

## Notes

Workflows are saved snapshots for reference. Node versions and model paths may need adjustment depending on your setup.

## License

GPL v3 — see LICENSE.
