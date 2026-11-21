# 安装部署 / Installation

> 中文在前，English below.

---

## 中文

MediaForge 通过 Docker 部署，支持 Linux / 群晖等各类 NAS / Docker。只需改 `.env` 里的宿主机路径，不用改代码。

### 0. 获取镜像

镜像托管在阿里云镜像仓库（ACR），拉取命令：

```bash
docker pull crpi-d1fqcfhokj0htk9o.cn-shenzhen.personal.cr.aliyuncs.com/mediafore/mediaforge:latest
```

> 支持 amd64 / arm64 双架构，`docker pull` 自动匹配。下方 `.env` 与 compose 里 `FSM_IMAGE_NAME` 填这个地址即可直接拉取运行，无需本地源码构建。**完整的 Docker/Linux 图文教程见 [Docker / Linux 部署教程](Docker-and-Linux)。**

### 1. 准备两个目录

在宿主机创建：

- 媒体挂载根目录，例如普通 Linux `/opt/mediaforge/media`、群晖 `/volume1/docker/media`
- STRM/NFO 输出目录，例如普通 Linux `/opt/mediaforge/strm`、群晖 `/volume1/docker/strm`

### 2. 配置 .env

复制模板并修改：

```bash
cp .env.example .env
```

至少改这几项：

```bash
FSM_MASTER_KEY=改成你自己的主密钥
FSM_SESSION_SECRET=改成你自己的会话密钥
FSM_PROXY_TOKEN=改成你自己的播放入口token
FSM_MEDIA_HOST_PATH=/你的宿主机媒体挂载目录
FSM_STRM_HOST_PATH=/你的宿主机strm目录
```

- `FSM_MEDIA_CONTAINER_PATH` 默认 `/mnt/media`
- `FSM_STRM_CONTAINER_PATH` 默认 `/strm`
- **在 Web 界面里填写路径时，用的是容器内路径**（如 `/mnt/media`、`/strm`）。

### 3. 启动（推荐：Docker Compose）

Compose 会自动完成挂载传播预处理，是**推荐方式**（挂载功能完整）。在 `.env` 里把 `FSM_IMAGE_NAME` 设为上面的 ACR 镜像地址，然后：

```bash
docker compose up -d
```

> 旧版命令用 `docker-compose up -d`。若想从源码本地构建（而非拉 ACR 镜像），加 `--build`。

### 一行命令运行（docker run）

如果只想快速起一个实例，也可以用一行命令（把下面的路径和三个密钥换成你的）：

```bash
docker run -d --name fsmount \
  --network host --privileged --init \
  --cap-add SYS_ADMIN --device /dev/fuse:/dev/fuse \
  --security-opt apparmor:unconfined \
  --restart unless-stopped \
  -e FSM_MASTER_KEY=你的主密钥 \
  -e FSM_SESSION_SECRET=你的会话密钥 \
  -e FSM_PROXY_TOKEN=你的播放token \
  -e FSM_MOUNT_HOST_PATH_PREFIX=/你的宿主机媒体目录 \
  -e FSM_MOUNT_RUNTIME_PATH_PREFIX=/mnt/media \
  -e FSM_STRM_HOST_PATH=/你的宿主机strm目录 \
  -e FSM_STRM_CONTAINER_PATH=/strm \
  -e FSM_LOCALFS_BROWSE_ROOT=/hostfs \
  -v /你的数据目录:/app/data \
  -v /你的宿主机媒体目录:/mnt/media:rshared \
  -v /你的宿主机strm目录:/strm \
  -v /:/hostfs:ro \
  crpi-d1fqcfhokj0htk9o.cn-shenzhen.personal.cr.aliyuncs.com/mediafore/mediaforge:latest
```

> `-v /:/hostfs:ro` 把宿主机根目录只读挂进容器，供 Web 界面里"浏览"本地路径使用，不会改动你的文件，请原样保留。

> ⚠️ 一行 `docker run` **不包含 compose 里的挂载传播预处理步骤**。如果你的宿主机目录默认不是 shared mount，挂载可能出现 `not a shared mount` 或删挂载后目录变空——这种情况请改用上面的 Compose 方式，或先在宿主机手动 `mount --make-rshared /你的媒体目录`。

### 4. 访问

- Web 管理界面：`http://宿主机IP:7860`
- 播放网关健康检查：`http://宿主机IP:17860/health`

### 关于 FUSE 挂载

挂载网盘需要 FUSE。compose 已内置 `privileged`、`/dev/fuse` 和 `rshared` 挂载传播。

如果某些 NAS 报 `not a shared mount`，说明该宿主机目录不支持挂载传播，需要把 `FSM_MEDIA_HOST_PATH` 换到支持传播的目录，或在宿主机上为该目录开启 shared propagation。

### 如果 Emby/Jellyfin/Plex 也在 Docker 里

媒体服务器容器要读取 MediaForge 挂载到宿主机的真实媒体目录时，媒体服务器那个容器的媒体目录挂载必须开启传播：

```yaml
volumes:
  - /你的宿主机媒体挂载目录:/media:rslave
```

否则删除某个网盘挂载再重挂后，宿主机能看到内容，但媒体服务器容器里会变成空目录。

---

## English

MediaForge runs on Docker — Linux / Synology & other NAS / Docker. You only edit host paths in `.env` — no code changes.

### 0. Get the image

The image is hosted on Alibaba Cloud Container Registry (ACR):

```bash
docker pull crpi-d1fqcfhokj0htk9o.cn-shenzhen.personal.cr.aliyuncs.com/mediafore/mediaforge:latest
```

> Multi-arch (amd64 / arm64), auto-selected by `docker pull`. Set `FSM_IMAGE_NAME` in `.env` / compose to this address to pull and run directly, without building from source. **Full Docker/Linux walkthrough: [Docker & Linux Guide](Docker-and-Linux).**

### 1. Prepare two directories

On the host, create:

- A media mount root, e.g. plain Linux `/opt/mediaforge/media` or Synology `/volume1/docker/media`
- A STRM/NFO output directory, e.g. `/opt/mediaforge/strm` or `/volume1/docker/strm`

### 2. Configure .env

Copy the template and edit it:

```bash
cp .env.example .env
```

At minimum set:

```bash
FSM_MASTER_KEY=your-own-master-key
FSM_SESSION_SECRET=your-own-session-secret
FSM_PROXY_TOKEN=your-own-playback-token
FSM_MEDIA_HOST_PATH=/your/host/media/mount/dir
FSM_STRM_HOST_PATH=/your/host/strm/dir
```

- `FSM_MEDIA_CONTAINER_PATH` defaults to `/mnt/media`
- `FSM_STRM_CONTAINER_PATH` defaults to `/strm`
- **When entering paths in the Web UI, use the container-internal paths** (e.g. `/mnt/media`, `/strm`).

### 3. Start (recommended: Docker Compose)

Compose performs the mount-propagation preprocessing automatically and is the **recommended** method (full mount support). Set `FSM_IMAGE_NAME` in `.env` to the ACR image address above, then:

```bash
docker compose up -d
```

> Legacy command: `docker-compose up -d`. To build from source instead of pulling the ACR image, add `--build`.

### One-line run (docker run)

For a quick single instance, you can also use one command (replace the paths and three secrets with your own):

```bash
docker run -d --name fsmount \
  --network host --privileged --init \
  --cap-add SYS_ADMIN --device /dev/fuse:/dev/fuse \
  --security-opt apparmor:unconfined \
  --restart unless-stopped \
  -e FSM_MASTER_KEY=your-master-key \
  -e FSM_SESSION_SECRET=your-session-secret \
  -e FSM_PROXY_TOKEN=your-playback-token \
  -e FSM_MOUNT_HOST_PATH_PREFIX=/your/host/media/dir \
  -e FSM_MOUNT_RUNTIME_PATH_PREFIX=/mnt/media \
  -e FSM_STRM_HOST_PATH=/your/host/strm/dir \
  -e FSM_STRM_CONTAINER_PATH=/strm \
  -e FSM_LOCALFS_BROWSE_ROOT=/hostfs \
  -v /your/data/dir:/app/data \
  -v /your/host/media/dir:/mnt/media:rshared \
  -v /your/host/strm/dir:/strm \
  -v /:/hostfs:ro \
  crpi-d1fqcfhokj0htk9o.cn-shenzhen.personal.cr.aliyuncs.com/mediafore/mediaforge:latest
```

> `-v /:/hostfs:ro` mounts the host root read-only for the Web UI's local path "Browse". It never changes your files — keep it as is.

> ⚠️ The one-line `docker run` **does not include the mount-propagation preprocessing** that compose does. If your host directory is not a shared mount by default, mounting may fail with `not a shared mount`, or a directory may go empty after remounting — in that case use the Compose method above, or first run `mount --make-rshared /your/media/dir` on the host.

### 4. Access

- Web admin UI: `http://HOST_IP:7860`
- Playback gateway health check: `http://HOST_IP:17860/health`

### About FUSE mounting

Mounting a cloud drive requires FUSE. The compose file already includes `privileged`, `/dev/fuse`, and `rshared` mount propagation.

If a NAS reports `not a shared mount`, that host directory does not support mount propagation. Move `FSM_MEDIA_HOST_PATH` to a directory that does, or enable shared propagation for it on the host.

### If Emby/Jellyfin/Plex also run in Docker

For the media-server container to read the real media directory MediaForge mounts on the host, that container's media volume must enable propagation:

```yaml
volumes:
  - /your/host/media/mount/dir:/media:rslave
```

Otherwise, after you remove and re-add a drive mount, the host will see the content but the media-server container will show an empty directory.
