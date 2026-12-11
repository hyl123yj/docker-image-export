FROM ubuntu:24.04

ARG DEBIAN_FRONTEND=noninteractive
ENV LANG=C.UTF-8 HOME=/root
# The platform must assign the GPU and honor these driver capabilities.
# No NVIDIA kernel driver is installed in this application container.
ENV NVIDIA_DRIVER_CAPABILITIES=all
USER root

# School-required desktop packages. All VNC packages are from one Ubuntu
# TigerVNC distribution; no second VNC implementation or startup manager.
RUN apt-get update \
    && apt-get install -y --no-install-recommends \
        tigervnc-standalone-server \
        tigervnc-common \
        tigervnc-xorg-extension \
        tigervnc-tools \
        xfce4 xfce4-goodies xorg dbus-x11 x11-xserver-utils \
        xfce4-terminal xauth xfonts-base \
        ca-certificates curl gpgv unzip procps iproute2 \
        libatomic1 libegl1 libgl1 libglu1-mesa libglx0 libgomp1 \
        libsm6 libxi6 libxrandr2 libxt6t64 libglib2.0-0t64 libnghttp2-14 \
        libvulkan1 vulkan-tools mesa-utils \
        libx11-6 libxext6 libxrender1 libxfixes3 libxcursor1 \
        libxinerama1 libxcomposite1 libxdamage1 \
        libxkbcommon0 libxkbcommon-x11-0 libasound2t64 libnss3 \
    && apt-get clean \
    && rm -rf /var/lib/apt/lists/*

# NVIDIA loader configuration follows the Isaac Sim 6.0.1 container layout.
# Actual NVIDIA libraries are supplied by the platform at container creation.
# Do not force VK_DRIVER_FILES globally: the runtime can provide its own ICDs.
RUN mkdir -p /usr/share/glvnd/egl_vendor.d /etc/vulkan/icd.d \
    && printf '%s\n' '{"file_format_version":"1.0.0","ICD":{"library_path":"libEGL_nvidia.so.0"}}' > /usr/share/glvnd/egl_vendor.d/10_nvidia.json \
    && printf '%s\n' '{"file_format_version":"1.0.0","ICD":{"library_path":"libGLX_nvidia.so.0","api_version":"1.3.194"}}' > /etc/vulkan/icd.d/nvidia_icd.json

RUN mkdir -p /root/.vnc /etc/skel/.vnc \
    && chmod 700 /root/.vnc /etc/skel/.vnc
COPY --chmod=0755 xstartup /root/.vnc/xstartup
COPY --chmod=0755 xstartup /etc/skel/.vnc/xstartup
COPY --chmod=0755 check-isaac-env /usr/local/bin/check-isaac-env

WORKDIR /root
EXPOSE 5901
# The school platform starts the desktop. Do not start a second VNC process.
# No password is embedded, and no unauthenticated service starts by default.
CMD ["sleep", "infinity"]
