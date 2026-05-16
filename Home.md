# Docker 镜像离线打包工具

无需 Docker 守护进程，从任意镜像仓库下载 Docker/OCI 镜像，打包为离线文件。支持多镜像源自动选择。

**开发者: [JinkaiNiu](https://kaneniu.com)  |  主页: https://kaneniu.com**

## 功能特性

- 无需安装 Docker，纯 Python 标准库实现
- 支持 Docker Hub 及任意 OCI 兼容仓库
- 内置 7 个国内可用镜像源，自动选最优
- 命令行向导模式，新手友好
- GUI 图形界面，双击即用
- 多架构支持 (linux/amd64, linux/arm64 等)
- SHA256 校验 + 自动重试
- 多线程并发下载镜像层，大幅提升下载速度
- 分段式进度条，实时显示速度和 ETA
- gzip 压缩输出

## 快速开始

### 方式一：GUI 图形界面

```bash
python docker-packager-gui.py
```

### 方式二：命令行向导

```bash
python docker-packager.py
```

### 方式三：命令行直接操作

```bash
# 下载镜像
python docker-packager.py pull nginx:latest

# 指定镜像源
python docker-packager.py pull --mirror https://docker.m.daocloud.io nginx:latest

# 查看仓库标签
python docker-packager.py tags nginx

# 配置镜像源
python docker-packager.py config --preset-mirror daocloud
```

## 配置镜像源

编辑 `config.json`：

```json
{
  "mirrors": [
    "https://docker.m.daocloud.io",
    "https://dockerproxy.net",
    "https://dockerhub.timeweb.cloud",
    "https://docker.registry.cyou"
  ],
  "presets": {}
}
```

预设镜像源（在 `presets` 中可覆盖/追加）：daocloud, dockerproxy, timeweb, registrycyou, sjtug, ustc, tencent

## 输出

下载后生成标准 `.tar` 文件，在目标机器上加载：

```bash
docker load -i nginx_latest.tar
```

如果启用了 gzip 压缩：

```bash
gunzip -c nginx_latest.tar.gz | docker load
```

## 文件结构

```
├── docker-packager.py          # 核心模块（命令行 + 向导）
├── docker-packager-gui.py      # GUI 图形界面
├── config.json                 # 配置文件
├── config.example.json         # 配置模板
├── app.ico                     # 应用图标
└── images/                     # 默认输出目录
```

## 许可证

Copyright (c) 2025 JinkaiNiu (https://kaneniu.com)
