# Docker images for ComfyUI

English | 🀄 *link:README.zh.adoc[中文说明]*

This repo is for 
https://hub.docker.com/r/yanwk/comfyui-boot[Docker images] 
that runs 
https://github.com/Comfy-Org/ComfyUI[ComfyUI] - 
a modular AI engine for content creation.

## Quick Start - NVIDIA GPU

```sh
mkdir -p \
  storage-cache/dot-cache \
  storage-cache/dot-config \
  storage-nodes/dot-local \
  storage-nodes/custom_nodes \
  storage-models/models \
  storage-models/hf-hub \
  storage-models/torch-hub \
  storage-user/input \
  storage-user/output \
  storage-user/user-profile \
  storage-user/user-scripts

# Add sudo if needed
docker run -it --rm \
  --name comfyui-cu132 \
  --pull=always \
  --runtime=nvidia \
  --gpus all \
  -p 8188:8188 \
  -v "$(pwd)"/storage-cache/dot-cache:/root/.cache \
  -v "$(pwd)"/storage-cache/dot-config:/root/.config \
  -v "$(pwd)"/storage-nodes/dot-local:/root/.local \
  -v "$(pwd)"/storage-nodes/custom_nodes:/root/ComfyUI/custom_nodes \
  -v "$(pwd)"/storage-models/models:/root/ComfyUI/models \
  -v "$(pwd)"/storage-models/hf-hub:/root/.cache/huggingface/hub \
  -v "$(pwd)"/storage-models/torch-hub:/root/.cache/torch/hub \
  -v "$(pwd)"/storage-user/input:/root/ComfyUI/input \
  -v "$(pwd)"/storage-user/output:/root/ComfyUI/output \
  -v "$(pwd)"/storage-user/user-profile:/root/ComfyUI/user \
  -v "$(pwd)"/storage-user/user-scripts:/root/user-scripts \
  -e CLI_ARGS="" \
  yanwk/comfyui-boot:cu132-slim
```

## CUDA Compatibility

The supported CUDA versions for each GPU architecture are shown in the table below:

[cols="1,1,1,1,1,1,1,1,1", options="header"]
|===
| GPU Architecture
| Blackwell | Hopper | Ada Lovelace | Ampere | Turing | Volta | Pascal | Maxwell

| Example GPU
| RTX 5090 | H100 | RTX 4090 | RTX 3090 
| RTX 2080 +
GTX 1660 
| TITAN V | GTX 1080 | GTX 980

| cu134
| ✔️ | ✔️ | ✔️ | ✔️ | ✔️ | ❌ | ❌ | ❌

| cu132 ⭐
| ✔️ | ✔️ | ✔️ | ✔️ | ✔️ | ❌ | ❌ | ❌

| cu130
| ✔️ | ✔️ | ✔️ | ✔️ | ✔️ | ❌ | ❌ | ❌

| cu126
| ❌ | ❌ | ✔️ | ✔️ | ✔️ | ✔️ | ✔️ | ✔️

|===

* **CUDA 13.2 images are currently recommended**.

** Current
https://github.com/pytorch/pytorch/blob/main/RELEASE.md[PyTorch]
targets CUDA 13.2 as the stable version.

** ComfyUI's
https://github.com/Comfy-Org/comfy-kitchen[performance library]
is currently developed based on CUDA 13.x.

* If you are unsure about your NVIDIA GPU architecture, see
https://arnon.dk/matching-sm-architectures-arch-and-gencode-for-various-nvidia-cards/[this article].

NOTE: __These CUDA compatibility limitations are due to the
https://github.com/pytorch/pytorch/releases/tag/v2.8.0[PyTorch] toolchain,
not the NVIDIA CUDA Toolkit.
For more information, refer to the 
https://github.com/pytorch/pytorch/blob/v2.16.0/.ci/wheel/linux/build_env_setup.py[PyTorch build script].__


## CUDA Image Tags

### Slim

The `slim` images start with only ComfyUI and ComfyUI-Manager, yet include many dependencies to make future Custom Node installation easier. Recommended for beginners.

* link:cu134-slim/README.adoc[`cu134-slim`]
** CUDA 13.4, Python 3.13 (with GIL), No xFormers
** PyTorch 2.16.0 (or newer)

* link:cu132-slim/README.adoc[`cu132-slim`] ⭐
** CUDA 13.2, Python 3.13 (with GIL), No xFormers
** PyTorch 2.16.0 (or newer)

* link:cu130-slim-v2/README.adoc[`cu130-slim-v2`]
** CUDA 13.0, Python 3.13 (with GIL), No xFormers
** PyTorch 2.14.1

* link:cu126-slim/README.adoc[`cu126-slim`]
** CUDA 12.6, Python 3.12
** PyTorch 2.14.1

### MEGAPAK

The `megapak` images are all-in-one bundles, including development kits and dozens of Custom Nodes (plugins) for ComfyUI.

* link:cu134-megapak-pt216/README.adoc[`cu134-megapak-pt216`]
** CUDA 13.4, Python 3.13 (with GIL), GCC 14, PyTorch 2.16.0

* link:cu130-megapak-pt211/README.adoc[`cu130-megapak-pt211`]
** CUDA 13.0, Python 3.13 (with GIL), GCC 14, PyTorch 2.11.0

* link:cu126-megapak/README.adoc[`cu126-megapak`]
** CUDA 12.6, Python 3.12, GCC 13, PyTorch 2.9.1

### Testing

* link:nightly/README.adoc[`nightly`]
** Using development version of PyTorch. For testing latest features.


## ROCm Image Tags

* link:rocm/README.adoc[`rocm`]

** For AMD GPUs with ROCm 10.
** Based on PyTorch's builds (faster release).

* link:rocm10/README.adoc[`rocm10`]

** For AMD GPUs with ROCm 10.
** Based on AMD's builds (comprehensive functionality).

* link:rocm7/README.adoc[`rocm7`]

** For AMD GPUs with ROCm 7.
** Based on AMD's builds (comprehensive functionality).

* link:rocm6/README.adoc[`rocm6`]

** For AMD GPUs with ROCm 6 (stable version).


## XPU Image Tags

* link:xpu/[`xpu`]

** For Intel GPUs with XPU.


## More Image Tags

* link:cpu/[`cpu`]

** A smaller image for CPU only.

* link:archived/[archived]

** Archived Dockerfiles of retired image tags.


## License

link:LICENSE[Mulan Public License，Version 2]

This open source license is written and valid both in Chinese and English, how good is that!
