---
title: Ubuntu22.04下Docker的安装
date: 2025-03-07 01:59:15
tags: ["虚拟机", "Docker"]
categories: [安装指南]
---

# Ubuntu 22.04 下 Docker 的安装

Docker 是一种容器化平台，它通过容器技术允许开发人员将应用程序及其依赖项打包到一个独立的、可移植的容器中。Docker 中的每一个容器都是镜像的运行实例，每个容器都有自己的文件系统、环境变量和资源隔离机制，从而确保应用程序可以在任何环境中快速、一致地运行。

Docker 容器可以在任何支持 Docker 的环境中运行，无论是开发机、测试环境还是生产环境，这意味着可以轻松地在不同的环境中部署和移植应用程序。Docker 拥有一个庞大的生态系统，包括 Docker Hub、Docker Compose、Docker Swarm 等工具，这些工具极大地简化了容器的管理和使用。

## 安装步骤

### 1. 卸载操作系统默认安装的 Docker
```bash
sudo apt-get remove docker docker-engine docker.io containerd runc
```

### 2. 更新 apt 源

以 Ubuntu 22.04 为例，默认注释了源码镜像以提高 apt update 速度，如有需要可自行取消注释。

```plaintext
deb https://mirrors.tuna.tsinghua.edu.cn/ubuntu/ noble main restricted universe multiverse
# deb-src https://mirrors.tuna.tsinghua.edu.cn/ubuntu/ noble main restricted universe multiverse
deb https://mirrors.tuna.tsinghua.edu.cn/ubuntu/ noble-updates main restricted universe multiverse
# deb-src https://mirrors.tuna.tsinghua.edu.cn/ubuntu/ noble-updates main restricted universe multiverse
deb https://mirrors.tuna.tsinghua.edu.cn/ubuntu/ noble-backports main restricted universe multiverse
# deb-src https://mirrors.tuna.tsinghua.edu.cn/ubuntu/ noble-backports main restricted universe multiverse

# 以下安全更新软件源包含了官方源与镜像站配置，如有需要可自行修改注释切换
deb http://security.ubuntu.com/ubuntu/ noble-security main restricted universe multiverse
# deb-src http://security.ubuntu.com/ubuntu/ noble-security main restricted universe multiverse

# 预发布软件源，不建议启用
# deb https://mirrors.tuna.tsinghua.edu.cn/ubuntu/ noble-proposed main restricted universe multiverse
# deb-src https://mirrors.tuna.tsinghua.edu.cn/ubuntu/ noble-proposed main restricted universe multiverse
```

### 3. 更新软件包
```bash
sudo apt-get update
sudo apt-get upgrade
```

### 4. 安装依赖包
```bash
sudo apt install apt-transport-https ca-certificates curl software-properties-common gnupg lsb-release
```

添加 GPG key（推荐使用阿里的 gpg KEY）：
```bash
curl -fsSL https://mirrors.aliyun.com/docker-ce/linux/ubuntu/gpg | sudo gpg --dearmor -o /usr/share/keyrings/docker-archive-keyring.gpg
```

### 5. 安装 Docker
```bash
sudo apt install docker-ce docker-ce-cli containerd.io
```

### 6. 查看 Docker 版本以及运行状态
```bash
sudo docker version
sudo systemctl status docker
```

### 7. 配置允许非 root 用户执行 Docker 命令
```bash
# 添加 docker 用户组
sudo groupadd docker

# 将当前用户添加到 docker 用户组
sudo usermod -aG docker $USER

# 使权限生效
newgrp docker
```

经过以上步骤，就完成 Docker 的基本配置，可以开始使用啦！


