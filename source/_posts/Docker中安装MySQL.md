---
title: Docker中安装MySQL
date: 2025-03-07 02:47:15
tags: [Docker, MySQL, 数据库]
categories: [运维部署]
---

# docker中安装mysql并使用
首先我们要知道为什么使用docker部署mysql，而不是在物理机中直接部署数据库服务呢。在上节docker的部署我们说到docker是一个容器化平台，每个docker容器都是独立的环境，在docker中部署mysql可以确保数据库与其他应用程序组件之间的隔离性，这种隔离机制有助于防止一个应用程序对MySQL的影响扩散到其他应用程序，从而提高了系统的稳定性和安全性。

下面开始安装步骤：
## 一、配置Docker镜像加速器
使用docker拉取镜像的时候，有时候会卡在中途死活下载不完。一般这种情况就是因为docker默认的镜像源是Dockerhub，而这个网站在域外。所以和Ubuntu换国内源一样，我们也可以对docker换国内镜像源。docker的镜像源文件配置在`/etc/docker/daemon.json`处，如果没有的话我们就创建一个然后再修改。
1. 打开终端。
2. 使用以下命令编辑Docker的配置文件：
```bash
sudo vim /etc/docker/daemon.json
```
如果文件不存在，你可以创建一个新的。
3. 在文件中写入以下内容：
```json
{
    "registry-mirrors": [
        "https://docker.unsee.tech",
        "https://dockerpull.org",
        "https://docker.1panel.live",
        "https://dockerhub.icu"
    ]
}
```
确保JSON格式正确，每个镜像地址后面都有一个逗号（除了最后一个之外），并且整个配置被大括号包围。
4. 保存并关闭文件。
5. 重启Docker服务以使配置生效：
```bash
sudo systemctl restart docker
```
现在，你的Docker应该已经配置了镜像加速器，可以加速从Docker Hub等镜像仓库拉取镜像的速度。
## 二、部署mysql
1. 默认拉取最新版本mysql镜像包：
```bash
sudo docker pull mysql
```
也可以获取指定版本：
```bash
sudo docker pull mysql:5.7
```
2. 查看镜像：
```bash
docker images
```
3. 启动mysql容器（创建镜像实例）：
```bash
sudo docker run \
-p 3306:3306 \
--restart=always \
--name mysql \
--privileged=true \
-v /home/docker/mysql/log:/var/log/mysql \
-v /home/docker/mysql/data:/var/lib/mysql \
-v /home/docker/mysql/conf:/etc/mysql/conf \
-e MYSQL_ROOT_PASSWORD=root \
-d mysql
```
命令含义：
- `docker run`：在docker中启动一个容器实例
- `-p 3306:3306`：容器与主机映射端口为，主机3306，容器3306
- `--restart=always`：重启策略 
- `--name mysql`：容器运行后的名称
- `-v /home/docker/mysql/log:/var/log/mysql`：将容器`/var/log/mysql`目录下的数据，备份到主机的`/home/docker/mysql/log`目录下
- `-v /home/docker/mysql/data:/var/lib/mysql`：将容器`/var/lib/mysql`目录下的数据，备份到主机的`/home/docker/mysql/data`目录下
- `-v /home/docker/mysql/conf:/etc/mysql/conf`：将容器`/etc/mysql`目录下的数据，备份到主机的`/home/docker/mysql/conf`目录下
- `-e MYSQL_ROOT_PASSWORD=root`：设置当前mysql实例的密码为root
- `-d`：该容器在后台运行
- `mysql`：需要运行的容器名称(默认版本号是latest)
4. 查看mysql的容器ID：
```bash
sudo docker ps -a
```
5. 进入容器并登录
```bash
#进入容器 
sudo docker exec -it ${容器ID} /bin/bash
#登录
mysql -u root -p
```
输入密码:

通过如上步骤，基本完成了mysql的安装工作。
