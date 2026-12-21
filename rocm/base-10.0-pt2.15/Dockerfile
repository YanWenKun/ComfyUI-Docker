################################################################################
# Dockerfile that builds 'yanwk/comfyui-boot:rocm-base-10.0-pt2.15'
# Using:
# - Python 3.14 (with GIL)
# - PyTorch 2.15 + ROCm 10.0
################################################################################

ARG REGISTRY=docker.io

FROM ${REGISTRY}/opensuse/tumbleweed:latest

LABEL maintainer="code@yanwk.fun"

ARG USING_GITHUB_ACTIONS=false

################################################################################
# System Packages

# Note: CMake may use different version of Python. Using 'update-alternatives' to ensure default version.
RUN --mount=type=cache,target=/var/cache/zypp \
    zypper addrepo --check --refresh --priority 90 \
        'https://ftp.gwdg.de/pub/linux/misc/packman/suse/openSUSE_Tumbleweed/Essentials/' packman-essentials \
    && zypper addrepo --check --refresh --priority 80 \
        'https://download.opensuse.org/repositories/science:/GPU:/ROCm/openSUSE_Tumbleweed/science:GPU:ROCm.repo' \
    && zypper --gpg-auto-import-keys \
        install --no-confirm --auto-agree-with-licenses \
python314-devel \
python314-pip \
python314-wheel \
python314-setuptools \
python314-Cython \
python314-py-build-cmake \
python314-aiohttp \
python314-dbm \
python314-ffmpeg-python \
python314-GitPython \
python314-httpx \
python314-joblib \
python314-lark \
python314-matplotlib \
python314-mpmath \
## Numba has dependency conflicts
# python314-numba-devel \
# python314-numpy \ 
# python314-onnx \
python314-opencv \
python314-pandas \
python314-qrcode \
python314-rich \
python314-scikit-build \
python314-scikit-build-core-wheels \
python314-scikit-image \
python314-scikit-learn \
python314-scipy \
python314-svglib \
python314-tqdm \
    && rm -vf /usr/lib64/python3.14/EXTERNALLY-MANAGED \
    && update-alternatives --install /usr/bin/python3 python3 /usr/bin/python3.14 100

# Note: 'libatomic' and 'libquadmath' required by ROCm 10.
# https://rocm.docs.amd.com/en/latest/install/rocm.html
# Note: 'half' for ONNX Runtime on ROCm.
RUN --mount=type=cache,target=/var/cache/zypp \
    zypper --gpg-auto-import-keys \
        install --no-confirm --auto-agree-with-licenses \
Mesa-libGL1 \
Mesa-libEGL-devel \
ghc-half \
libgthread-2_0-0 \
make \
ninja \
shadow \
git \
aria2 \
fd \
vim \
which \
opencv \
opencv-devel \
ffmpeg-8 \
x264 \
x265 \
google-noto-sans-fonts \
google-noto-sans-cjk-fonts \
google-noto-coloremoji-fonts

RUN --mount=type=cache,target=/var/cache/zypp \
    zypper --non-interactive \
        install --force-resolution \
fish

################################################################################
# GCC 15 (Skipped. Using Default GCC 16)
# Keep in mind that (GCC >= 13) does not implicitly include <cstdint>. Some repos will need fix before compiling.

# RUN --mount=type=cache,target=/var/cache/zypp \
#     zypper --gpg-auto-import-keys \
#         install --no-confirm --auto-agree-with-licenses \
# gcc15 \
# gcc15-c++ \
# cpp15 \
#     && update-alternatives --install /usr/bin/c++ c++ /usr/bin/g++-15 90 \
#     && update-alternatives --install /usr/bin/cc  cc  /usr/bin/gcc-15 90 \
#     && update-alternatives --install /usr/bin/cpp cpp /usr/bin/cpp-15 90 \
#     && update-alternatives --install /usr/bin/g++ g++ /usr/bin/g++-15 90 \
#     && update-alternatives --install /usr/bin/gcc gcc /usr/bin/gcc-15 90 \
#     && update-alternatives --install /usr/bin/gcc-ar gcc-ar /usr/bin/gcc-ar-15 90 \
#     && update-alternatives --install /usr/bin/gcc-nm gcc-nm /usr/bin/gcc-nm-15 90 \
#     && update-alternatives --install /usr/bin/gcc-ranlib gcc-ranlib /usr/bin/gcc-ranlib-15 90 \
#     && update-alternatives --install /usr/bin/gcov gcov /usr/bin/gcov-15 90 \
#     && update-alternatives --install /usr/bin/gcov-dump gcov-dump /usr/bin/gcov-dump-15 90 \
#     && update-alternatives --install /usr/bin/gcov-tool gcov-tool /usr/bin/gcov-tool-15 90 

################################################################################
# PyTorch
# Note: the patch version digit is neglected.

RUN --mount=type=cache,target=/root/.cache/pip \
    pip list \
    && pip install \
        --upgrade pip wheel setuptools packaging \
    && pip install \
        --dry-run torch==2.15 torchvision torchaudio \
        --index-url https://download.pytorch.org/whl/rocm10.0

# To reduce image size & single layer size, we:
# 1. Install PyTorch and all its dependencies.
# 2. Uninstall PyTorch only,
# 3. Install PyTorch again in another layer.

RUN --mount=type=cache,target=/root/.cache/pip \
    pip install \
        torch==2.15 torchvision torchaudio \
        --index-url https://download.pytorch.org/whl/rocm10.0 \
    && pip uninstall --yes torch

RUN --mount=type=cache,target=/root/.cache/pip \
    pip install \
        torch==2.15 torchvision torchaudio \
        --index-url https://download.pytorch.org/whl/rocm10.0 \
    && pip list

ENV LD_LIBRARY_PATH="/usr/local/lib64/python3.14/site-packages/torch/lib\
:/usr/local/lib/python3.14/site-packages/_rocm_sdk_core/lib/\
:/usr/local/lib/python3.14/site-packages/_rocm_sdk_core/lib/rocm_sysdeps/lib/\
:/usr/local/lib/python3.14/site-packages/_rocm_sdk_libraries/lib/\
${LD_LIBRARY_PATH:+:${LD_LIBRARY_PATH}}"
