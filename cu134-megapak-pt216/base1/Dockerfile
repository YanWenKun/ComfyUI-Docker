################################################################################
# Dockerfile that builds 'yanwk/comfyui-boot:cu134-megapak-pt216-base1'
# Using:
# - glibc 2.39 (from Rocky Linux 10)
# - GCC 14 (from Rocky Linux 10)
# - CUDA Toolkit devel 13.4.3
#
# Ref: https://gitlab.com/nvidia/container-images/cuda/-/tree/master/dist/13.4.3
#
# Note:
# cuDNN, NCCL and NVSHMEM version depends on the PyTorch version
# (PyTorch is not using the exact version as in NVIDIA's images).
# They will installed in the next image (base2).
#
# PyTorch is not using the exact same versions of cuBLAS, cuSOLVER, (cuSPARSE)
# compared to the NVIDIA's image.
# But we are overriding them anyway.
################################################################################

# Registry mirror
ARG REGISTRY=docker.io
#ARG REGISTRY=m.daocloud.io/docker.io

FROM ${REGISTRY}/rockylinux/rockylinux:10

LABEL maintainer="code@yanwk.fun"

ARG USING_GITHUB_ACTIONS=false

################################################################################
# NVIDIA CUDA devel

# "base"
RUN --mount=type=cache,target=/var/cache/dnf \
    printf "\
[cuda-rhel10-x86_64]\n\
name=cuda-rhel10-x86_64\n\
baseurl=https://developer.download.nvidia.com/compute/cuda/repos/rhel10/x86_64\n\
enabled=1\n\
gpgcheck=1\n\
gpgkey=https://developer.download.nvidia.com/compute/cuda/repos/rhel10/x86_64/CDF6BA43.pub\n" \
    > /etc/yum.repos.d/cuda.repo \
    && dnf upgrade -y \
    && dnf install -y \
cuda-cudart-13-4 \
cuda-toolkit-13-4-config-common \
cuda-toolkit-13-config-common \
cuda-toolkit-config-common \
    && dnf install -y \
cuda-compat-13-4
# ^ The the CUDA Compatibility package should be already installed by the previous step.
# This step act as a fail-safe.

# "runtime"
# Exclude libnccl
RUN --mount=type=cache,target=/var/cache/dnf \
    dnf install -y \
libcublas-13-4

RUN --mount=type=cache,target=/var/cache/dnf \
    dnf install -y \
libcusolver-13-4 \
libcusparse-13-4 \
libnpp-13-4

RUN --mount=type=cache,target=/var/cache/dnf \
    dnf install -y \
cuda-nvtx-13-4 \
cuda-libraries-13-4

# "devel"
# Exclude libnccl-devel
RUN --mount=type=cache,target=/var/cache/dnf \
    dnf install -y \
cuda-command-line-tools-13-4 \
cuda-cudart-devel-13-4 \
cuda-nvml-devel-13-4 \
libcublas-devel-13-4

# This will install gcc-c++ & make as well
RUN --mount=type=cache,target=/var/cache/dnf \
    dnf install -y \
cuda-minimal-build-13-4 \
libnpp-devel-13-4

RUN --mount=type=cache,target=/var/cache/dnf \
    dnf install -y \
cuda-nsight-compute-13-4

RUN --mount=type=cache,target=/var/cache/dnf \
    dnf install -y \
libcusolver-devel-13-4 \
libcusparse-devel-13-4

RUN --mount=type=cache,target=/var/cache/dnf \
    dnf install -y \
cuda-libraries-devel-13-4

# Additional
RUN --mount=type=cache,target=/var/cache/dnf \
    dnf install -y \
cusparselt-cuda-13
# ^ Includes libcusparselt0-cuda-13 and libcusparselt0-devel-cuda-13

# Note: there are some compatibility fixes in NVIDIA's images
# https://gitlab.com/nvidia/container-images/cuda/-/work_items/47
# But we are building for new platforms so no need for the hassle.

ENV CUDA_VERSION="13.4.3" \
    PATH="/usr/local/cuda-13.4/bin:${PATH}" \
    LD_LIBRARY_PATH="/usr/local/cuda-13.4/lib64:/usr/lib64" \
    LIBRARY_PATH="/usr/local/cuda-13.4/lib64/stubs" \
    CUDA_HOME="/usr/local/cuda-13.4" \
    NVIDIA_VISIBLE_DEVICES="all" \
    NVIDIA_DRIVER_CAPABILITIES="compute,utility" \
    CUDACXX="/usr/local/cuda-13.4/bin/nvcc"
