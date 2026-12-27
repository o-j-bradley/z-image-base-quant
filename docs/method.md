# Method

This document describes how the experiment is run. It is a draft: values marked *draft* are fixed after the first runs on the bf16 reference, and the final values are recorded here before any comparison is made.

## Controls

- **One variable:** only the diffusion model changes between variants. Text encoder, VAE, prompts, seeds, resolution, steps, CFG, sampler and scheduler are identical.
- **One machine for quality:** the bf16 reference and every quantised variant are generated on the same machine (the desktop), because the same seed can give slightly different images on different GPUs.
- **Laptop for fit and speed:** the 8GB laptop is used to check that each variant loads and runs, and to record peak VRAM and speed. Record power mode and whether it was plugged in.
- **Fixed inputs:** prompts, the negative prompt and seeds come from [`prompts/prompts.json`](../prompts/prompts.json). Do not edit that file after results exist; add a new version instead.

## Generation settings (draft)

| Setting | Value |
|---|---|
| Resolution | 1024 × 1024 |
| Steps | 28 |
| CFG | about 4 (*draft*) |
| Sampler | `res_multistep` |
| Scheduler and shift | to be decided on the reference |
| Batch size | 1 |

## Variants

| Variant | How it is made | Status |
|---|---|---|
| bf16 reference | official file | planned |
| GGUF Q8_0, Q6_K, Q5_K_M, Q4_K_M | community files first, then my own with ComfyUI-GGUF tools | planned |
| FP8 | ComfyUI `weight_dtype` cast; community scaled files | planned |
| INT8 ConvRot | Comfy-Org file | planned |
| Mixed precision | own script | planned |

For each variant, record the exact file and hash in [`environment/versions.md`](../environment/versions.md), and for my own quantisations add a recipe under `configs/` (bits, group size, which layers stay at higher precision, tool and version).

## Procedure

1. Pin and record the software versions on each machine.
2. On the desktop, generate the bf16 reference images for every prompt and seed.
3. Generate the same images for each variant.
4. Compute the metrics for each variant against its reference.
5. On the laptop, run each variant once per prompt and record peak VRAM and seconds per step.
6. Write up results with the grids, and say what was and was not measured.

## Metrics

- **LPIPS** between each variant image and the bf16 image with the same prompt and seed. It measures how far the image moved, which is not the same as how much worse it is.
- **CLIP score** between image and prompt, as a rough check on prompt adherence.
- **Peak VRAM** and **seconds per step** on the laptop.
- **Side-by-side grids** for a human check.

## Known limitations

- A quantised model can change composition while staying just as good, which LPIPS counts as a large difference. Read it alongside CLIP score and the grids.
- 12 prompts × 2 seeds is a small sample. Treat differences between neighbouring formats as indicative.
- Speed on the laptop depends on thermals and power settings.
- Only one text encoder is tested; its own quantisation is held constant.
