# Docker下部署COLMAP

参考[博客](https://zhuanlan.zhihu.com/p/361936953)

## DockerFile

```bash
#由于本人习惯了22.04系统，加上cuda版本为12.4，可以根据自己情况修改
ARG UBUNTU_VERSION=22.04
ARG NVIDIA_CUDA_VERSION=12.3.2

#
# Docker builder stage.
#
FROM nvidia/cuda:${NVIDIA_CUDA_VERSION}-devel-ubuntu${UBUNTU_VERSION} AS builder

ARG COLMAP_GIT_COMMIT=main
ARG CUDA_ARCHITECTURES=all-major
ENV QT_XCB_GL_INTEGRATION=xcb_egl

# Prevent stop building ubuntu at time zone selection.
ENV DEBIAN_FRONTEND=noninteractive

# Prepare and empty machine for building.
RUN apt-get update && \
    apt-get install -y \
        git \
        cmake \
        ninja-build \
        build-essential \
        libboost-program-options-dev \
        libboost-graph-dev \
        libboost-system-dev \
        libeigen3-dev \
        libfreeimage-dev \
        libmetis-dev \
        libgoogle-glog-dev \
        libgtest-dev \
        libgmock-dev \
        libsqlite3-dev \
        libglew-dev \
        qt6-base-dev \
        libqt6opengl6-dev \
        libqt6openglwidgets6 \
        libcgal-dev \
        libceres-dev \
        libcurl4-openssl-dev \
        libssl-dev \
        libmkl-full-dev
```

因为在dockerfile中直接安装colmap报错不易解决，因此先构建好nvidia-docker容器后，逐步安装

安装镜像

``` bash
docker build -t colmap .   
```

创建容器

``` bash
sudo docker run -itd \  # 使用 sudo 权限运行 Docker 容器，启动容器并在后台运行
  -v /home/argue/Code/3D/02_3DGS/colmap_docker:/workspace \  # 将主机的 "/home/argue/Code/3D/02_3DGS/colmap_docker" 目录挂载到容器的 "/workspace" 目录
  -v /tmp/.X11-unix:/tmp/.X11-unix \  # 将主机的 "/tmp/.X11-unix" 目录挂载到容器的 "/tmp/.X11-unix" 目录（使容器可以使用 X11 图形化显示）
  -e DISPLAY=unix$DISPLAY \  # 设置 DISPLAY 环境变量，将主机的显示输出转发到容器内
  -e GDK_SCALE \  # 设置 GDK 相关的环境变量，控制屏幕的缩放
  -e GDK_DPI_SCALE \  # 设置 GDK DPI 环境变量，控制显示的 DPI
  --ipc=host \  # 使用 --ipc=host 共享主机的进程间通信空间，通常用于多容器共享内存
  --privileged=true \  # 启用特权模式，容器将获得更多的主机资源访问权限
  --gpus all \  # 使用所有可用的 GPU 资源，确保容器能够访问 NVIDIA GPU
  --name colmap_docker \  # 设置容器的名称为 "colmap_docker"，方便后续引用容器
  -w /workspace \  # 设置容器的工作目录为 "/workspace"，容器启动后会直接进入该目录
  colmap \  # 指定要运行的 Docker 镜像名是 "colmap"
  /bin/bash  # 启动容器后执行 "/bin/bash"，进入容器并打开一个 bash shell 进行交互

```



这里已经下载好`libceres-dev`因此无需额外本地编译安装`ceres-solver`

## 安装COLMAP

``` bash
git clone https://github.com/colmap/colmap.git
git checkout dev
mkdir build && cd build
cmake .. -DCMAKE_CUDA_ARCHITECTURES="75"
make -j4	
make install
```

这里的`-DCMAKE_CUDA_ARCHITECTURES="75"`根据自己的GPU选择，自寻查找对应版本。