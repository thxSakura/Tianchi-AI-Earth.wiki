## 1. 拉取镜像

tensorflow2.4.1建议使用cuda11.0版本。

<pre>
docker pull nvidia/cuda:11.0.3-cudnn8-devel-ubuntu20.04
</pre>

## 2. 安装python3环境

此处安装的是python3.7.9

<pre>
nvidia-docker run  --user root -e GRANT_SUDO=yes -v /xxxx/xxxx/xxxx:/home/jovyan/work \ 
  --name xxxx -it nvidia/cuda:11.0.3-cudnn8-devel-ubuntu20.04 /bin/bash
</pre>

设置apt-get镜像源，文件路径 `/etc/apt/sources.list`，建议备份一下

<pre>
# 默认注释了源码镜像以提高 apt update 速度，如有需要可自行取消注释
deb http://mirrors.tuna.tsinghua.edu.cn/ubuntu/ focal main restricted universe multiverse
# deb-src https://mirrors.tuna.tsinghua.edu.cn/ubuntu/ focal main restricted universe multiverse
deb http://mirrors.tuna.tsinghua.edu.cn/ubuntu/ focal-updates main restricted universe multiverse
# deb-src https://mirrors.tuna.tsinghua.edu.cn/ubuntu/ focal-updates main restricted universe multiverse
deb http://mirrors.tuna.tsinghua.edu.cn/ubuntu/ focal-backports main restricted universe multiverse
# deb-src https://mirrors.tuna.tsinghua.edu.cn/ubuntu/ focal-backports main restricted universe multiverse
deb http://mirrors.tuna.tsinghua.edu.cn/ubuntu/ focal-security main restricted universe multiverse
# deb-src https://mirrors.tuna.tsinghua.edu.cn/ubuntu/ focal-security main restricted universe multiverse
</pre>

安装Python的先决条件

<pre>
apt-get install build-essential checkinstall
</pre>