################################################################################
# Dockerfile that builds 'yanwk/comfyui-boot:rocm10'
# A runtime environment for https://github.com/Comfy-Org/ComfyUI
# With ROCm 10 for AMD GPU.
#
# Using default components from Ubuntu 26.04:
# * Python 3.14
# * GCC 15
# * glibc 2.43
#
# Using 'root' user inside the container.
################################################################################

FROM rocm/pytorch:rocm10.2.0_ubuntu26.04_py3.14_pytorch_release_2.15.0

LABEL maintainer="code@yanwk.fun"

ARG DEBIAN_FRONTEND=noninteractive

################################################################################
# Install Tools

RUN --mount=type=cache,target=/var/cache/apt \
    apt-get update \
    && apt-get upgrade -y \
    && apt-get install -y --no-install-recommends \
git \
cmake \
ffmpeg \
ninja-build \
aria2 \
curl \
fish \
fd-find \
less \
vim \
fonts-noto-cjk \
fonts-noto-color-emoji \
    && rm -vrf /var/lib/apt/lists/*

################################################################################
# Python Packages

RUN --mount=type=cache,target=/root/.cache/pip \
    pip list \
    && pip install \
        wheel setuptools

# Additional packages for ROCm
# Need to pair with base image's version.
# Ref: https://rocm.docs.amd.com/projects/ai-ecosystem/en/latest/frameworks/pytorch/install.html
# Ref: https://rocm.docs.amd.com/projects/ai-ecosystem/en/latest/inference/onnxruntime.html

# RUN --mount=type=cache,target=/root/.cache/pip \
#     pip install \
#         --extra-index-url https://stable.repo.amd.com/rocm/onnxruntime/whl-next/ \
# "onnxruntime-ep-migraphx==1.0.0+rocm10.2.0"

# The /builder-scripts is also used as a compile-install workspace for some Python packages
COPY builder-scripts/.  /builder-scripts/

# Generate a version constraints file to pin PyTorch (prevent later installs from changing its version)
RUN pip list --format=freeze \
        | awk -F== 'BEGIN{want["torch"]=1;want["torchvision"]=1;want["torchaudio"]=1} $1 in want{print $1 "==" $2}' \
        > /builder-scripts/constraints.txt \
    && echo "Pinned PyTorch version:" \
    && cat /builder-scripts/constraints.txt

# Deps for ComfyUI & custom nodes
RUN --mount=type=cache,target=/root/.cache/pip \
    pip install \
        -c /builder-scripts/constraints.txt \
        -r /builder-scripts/pak2.txt

RUN --mount=type=cache,target=/root/.cache/pip \
    pip install \
        -c /builder-scripts/constraints.txt \
        -r /builder-scripts/pak3.txt

RUN --mount=type=cache,target=/root/.cache/pip \
    pip install \
        -c /builder-scripts/constraints.txt \
        -r /builder-scripts/pak5.txt

RUN --mount=type=cache,target=/root/.cache/pip \
    pip install \
        --no-build-isolation \
        -c /builder-scripts/constraints.txt \
        -r /builder-scripts/pak7.txt

# Prevent SAM-2 from installing CUDA packages
# SAM-2 is used by ComfyUI-Impact-Pack
RUN --mount=type=cache,target=/root/.cache/pip \
    cd /builder-scripts \
    && git clone https://github.com/facebookresearch/sam2.git \
    && cd sam2 \
    && pip install hydra-core \
    && SAM2_BUILD_CUDA=0 pip install \
        -e . --no-deps --no-build-isolation \
    && cd /

################################################################################
# Bundle ComfyUI in the image

WORKDIR /default-comfyui-bundle

RUN bash /builder-scripts/preload-cache.sh

# Install deps (comfyui-frontend-package, etc) pair to the preloaded ComfyUI version
RUN --mount=type=cache,target=/root/.cache/pip \
    pip install \
        -c /builder-scripts/constraints.txt \
        -r '/default-comfyui-bundle/ComfyUI/requirements.txt' \
        -r '/default-comfyui-bundle/ComfyUI/custom_nodes/ComfyUI-Manager/requirements.txt' \
    && pip list

################################################################################
# Finishing

RUN df -h \
    && du -ah /root \
    && find /root -mindepth 1 -maxdepth 1 -exec rm -rfv {} +

COPY runner-scripts/.  /runner-scripts/

# Note: ROCm images already have 'video' and 'render' group
#RUN groupadd --system video

USER root
VOLUME /root
WORKDIR /root
EXPOSE 8188
ENV CLI_ARGS=""
CMD ["bash","/runner-scripts/entrypoint.sh"]
