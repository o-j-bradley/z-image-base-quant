# zimage-quant

Quantisation experiments on [Z-Image](https://huggingface.co/Tongyi-MAI/Z-Image) (base, the non-distilled model): how much image quality does each format give up, and what actually fits and runs well on an 8GB GPU?

**Status:** setting up. There are no results yet.

## The question

Z-Image base is a 6.15B-parameter diffusion transformer, about 12.3 GB (11.4 GiB) in bf16. That is too big for an 8GB card without offloading. Community quantisations already exist (GGUF, FP8, INT8), so this repo does two things they don't:

1. **Measures** the quality loss across formats on a fixed set of prompts and seeds, against the bf16 reference, instead of judging by eye.
2. **Records the method** end to end (versions, settings, scripts), so every number can be reproduced.

If time allows, it also tries quantisations of its own, such as mixed precision that keeps the most sensitive layers at higher precision.

## Hardware

| Machine | GPU | Used for |
|---|---|---|
| Desktop | RTX 3060, 12GB | Making quantised files; generating the bf16 reference and all comparison images (one machine, so results are comparable) |
| Laptop | RTX 4060, 8GB | Checking each format fits in 8GB; peak VRAM and speed |

## What is compared

Planned, not yet run:

| Variant | Source |
|---|---|
| bf16 reference | official weights |
| GGUF Q8_0, Q6_K, Q5_K_M, Q4_K_M | community releases, then my own |
| FP8 (cast at load, and scaled files) | ComfyUI `weight_dtype`, community files |
| INT8 ConvRot | Comfy-Org release |
| Mixed precision | my own |

The text encoder and VAE are the same in every run, so only the diffusion model changes.

## Metrics (planned)

- LPIPS against the bf16 image with the same seed (fidelity)
- CLIP score (prompt adherence)
- Peak VRAM and seconds per step on the 8GB laptop
- Side-by-side grids for a human look

See [docs/method.md](docs/method.md) for the procedure and known limitations.

## Layout

```
configs/       quantisation recipes (one file per variant)
docs/          method and notes
environment/   exact software and model versions used
notebooks/     analysis
prompts/       fixed prompts, negative prompt and seeds
results/       metrics and small sample images
scripts/       quantise, generate, evaluate
workflows/     exported ComfyUI workflows
```

Model weights and full-size images are not stored here (see `.gitignore`).

## Reproducing

1. Install ComfyUI and ComfyUI-GGUF at the commits listed in [environment/versions.md](environment/versions.md).
2. Download the model files listed there and check their SHA-256 hashes.
3. Follow [docs/method.md](docs/method.md).

## Credits and licences

- Z-Image by Tongyi-MAI (Apache-2.0).
- [ComfyUI](https://github.com/Comfy-Org/ComfyUI) and [ComfyUI-GGUF](https://github.com/city96/ComfyUI-GGUF) (not redistributed here).
- Community quantisations are credited by repository in `environment/versions.md`.

Code and documents in this repository are under the MIT licence (see `LICENSE`).
