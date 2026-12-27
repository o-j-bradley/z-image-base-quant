# Environment and model versions

Fill this in as you set each machine up, and commit changes. Every result in this repo should be traceable to a row here.

## Software

| | Laptop | Desktop |
|---|---|---|
| Date recorded | 27/12/2026 | |
| OS | Windows 11 Home | |
| GPU, VRAM | NVIDIA GeForce RTX 4060 Laptop, 8.0 GB| |
| NVIDIA driver / CUDA | 13.3 | |
| Python (venv) | 3.12.10 | |
| PyTorch | 2.14.1+cu130 | |
| ComfyUI commit | 0044fea85e9e7d1bfadddbcae4140d52c21fbdcc | |
| ComfyUI-GGUF commit | 6ea2651e7df66d7585f6ffee804b20e92fb38b8a | |

How to fill it in (PowerShell, venv active):

```powershell
python --version
python -c "import torch; print(torch.__version__)"
nvidia-smi
git rev-parse HEAD                                  # in the ComfyUI folder
git -C custom_nodes\ComfyUI-GGUF rev-parse HEAD
pip freeze > freeze-<machine>.txt                   # optional; commit it under environment/
```

Both machines should run the same ComfyUI and ComfyUI-GGUF commits. Use a separate fresh ComfyUI clone for the experiment, not a day-to-day install.

## Model files

Record the SHA-256 of every file used (`Get-FileHash -Algorithm SHA256 <file>`).

| Role | File | Source | SHA-256 | Notes |
|---|---|---|---|---|
| Diffusion, reference | `z_image_bf16.safetensors` | Comfy-Org/z_image | | desktop only |
| Diffusion, GGUF Q4_K_M | | jayn7/Z-Image-GGUF | | |
| Text encoder | `qwen_3_4b_fp8_mixed.safetensors` | Comfy-Org/z_image_turbo | | same for every run |
| VAE | `ae.safetensors` | Comfy-Org/z_image_turbo | | same for every run |

Add a row for each variant as it is used.
