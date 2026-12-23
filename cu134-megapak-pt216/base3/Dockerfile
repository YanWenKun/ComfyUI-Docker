################################################################################
# Dockerfile that builds 'yanwk/comfyui-boot:cu134-megapak-pt216-base3'
# Installs:
# - Dependencies for ComfyUI & Custom Nodes
################################################################################

ARG REGISTRY=docker.io

FROM ${REGISTRY}/yanwk/comfyui-boot:cu134-megapak-pt216-base2

LABEL maintainer="code@yanwk.fun"

ARG USING_GITHUB_ACTIONS=false

ARG PIP_ROOT_USER_ACTION='ignore'

################################################################################
# Maintainance

RUN --mount=type=cache,target=/var/cache/dnf \
    dnf upgrade -y

################################################################################
# Dependencies for ComfyUI & custom nodes

COPY builder-scripts/.  /builder-scripts/

# Generate a version constraints file to pin PyTorch (prevent later installs from changing its version)
RUN pip list --format=freeze \
        | awk -F== 'BEGIN{want["torch"]=1;want["torchvision"]=1;want["torchaudio"]=1} $1 in want{print $1 "==" $2}' \
        > /builder-scripts/constraints.txt \
    && echo "Pinned PyTorch version:" \
    && cat /builder-scripts/constraints.txt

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
        -c /builder-scripts/constraints.txt \
        -r /builder-scripts/pak6.txt

RUN --mount=type=cache,target=/root/.cache/pip \
    pip install \
        --no-build-isolation \
        -c /builder-scripts/constraints.txt \
        -r /builder-scripts/pak7.txt

RUN --mount=type=cache,target=/root/.cache/pip \
    pip install \
        flatbuffers numpy packaging protobuf sympy \
    && pip install onnxruntime onnxruntime-gpu

# Temp-fix: Prevent SAM-2 from re-installing CUDA packages
# SAM-2 is used by ComfyUI-Impact-Pack
RUN --mount=type=cache,target=/root/.cache/pip \
    cd /builder-scripts \
    && git clone https://github.com/facebookresearch/sam2.git \
    && cd sam2 \
    && SAM2_BUILD_CUDA=1 pip install \
        -e . --no-deps --no-build-isolation \
    && cd /

# Temp-fix: Prevent SAM-3 from installing NumPy1
RUN --mount=type=cache,target=/root/.cache/pip \
    cd /builder-scripts \
    && git clone https://github.com/facebookresearch/sam3.git \
    && cd sam3 \
    && pip install \
        -e . --no-deps --no-build-isolation \
    && cd /

RUN --mount=type=cache,target=/root/.cache/pip \
    df -h \
    # Update UV
    && pip install -U uv \
    # Nunchaku (binary pair with PyTorch)
    && pip install \
https://github.com/YanWenKun/ComfyUI-Containerfiles/releases/download/nunchaku-r1/nunchaku-1.3.0.dev20261223+cu13.4torch2.16-cp313-cp313-linux_x86_64.whl \
    # SageAttention 2
    && pip install \
https://github.com/YanWenKun/ComfyUI-Containerfiles/releases/download/sageattn-py313-cu134-pt216/sageattention-2.2.0-cp313-cp313-linux_x86_64.whl \
    # SageAttention 3
    && pip install \
https://github.com/YanWenKun/ComfyUI-Containerfiles/releases/download/sageattn-py313-cu134-pt216/sageattn3-1.0.0-cp313-cp313-linux_x86_64.whl \
    # SpargeAttention (Sparse-SageAttention)
    && pip install \
https://github.com/YanWenKun/ComfyUI-Containerfiles/releases/download/sageattn-py313-cu134-pt216/spas_sage_attn-0.1.0-cp313-cp313-linux_x86_64.whl

RUN --mount=type=cache,target=/root/.cache/pip \
    # FlashAttention 2
    pip install \
https://github.com/mjun0812/flash-attention-prebuild-wheels/releases/download/v1.8.0/flash_attn-2.8.3+cu134torch2.16-cp313-cp313-linux_x86_64.whl \
    # FlashAttention 3
    && pip install \
https://github.com/mjun0812/flash-attention-prebuild-wheels/releases/download/v1.8.0/flash_attn_3-3.0.0+cu132torch2.16gite2743ab-cp39-abi3-linux_x86_64.whl \
    # FlashAttention 4
    && pip install --pre "flash-attn-4[cu13]"

# llama-cpp-python
RUN --mount=type=cache,target=/root/.cache/pip \
    pip install \
https://github.com/JamePeng/llama-cpp-python/releases/download/v0.4.11-cu132-linux-20261219/llama_cpp_python-0.4.11+cu132-cp313-cp313-linux_x86_64.whl

# FastVideo
RUN --mount=type=cache,target=/root/.cache/pip \
    pip install \
setuptools-scm \
    && pip install --no-build-isolation \
flashinfer-python orjson python-multipart h5py wandb test-tube pytest flask flask_restful cloudpickle gpustat watch remote-pdb pyarrow \
    && pip install --no-build-isolation \
fastapi gradio moviepy ray torchdata uvicorn decord \
    && pip install --no-deps --no-build-isolation \
fastvideo \
https://github.com/YanWenKun/ComfyUI-Containerfiles/releases/download/fastvideo-kernel-py313-r3/fastvideo_kernel-0.3.5-cp313-cp313-linux_x86_64.whl

################################################################################
# Pre-download a ComfyUI bundle in the image (will update later)

WORKDIR /default-comfyui-bundle

RUN bash /builder-scripts/preload-cache.sh

RUN bash /builder-scripts/preload-nodes1.sh

RUN bash /builder-scripts/preload-nodes2.sh

RUN --mount=type=cache,target=/root/.cache/pip \
    df -h \
    && pip list \
    && pip --version
