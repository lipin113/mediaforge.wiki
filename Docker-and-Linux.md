# Docker / Linux 部署教程 / Docker & Linux Guide

> 中文在前，English below. 适用于 Linux 服务器、群晖/威联通等各类 NAS、以及任何装了 Docker 的环境。

> 不想装 Docker？看 [Linux 原生部署（不装 Docker）](Native-Linux)。

---

## 中文

## 🚀 NAS 用户：一条命令自动装好（群晖 / 飞牛 / 威联通 / 绿联 / 铁威马）

NAS 用户**最省事的方式** —— SSH 登录你的 NAS，用 root 执行**这一条命令**，全自动完成：识别 NAS 类型 → 拉镜像 → 自动建目录（在 File Station 看得到）→ 处理挂载传播 → 生成密钥 → 启动 + 开机自启：

```bash
curl -fsSL https://cdn.jsdelivr.net/gh/lipin113/mediaforge@main/deploy/install-nas.sh | sudo bash
```

跑完打印访问地址（`http://你的NAS_IP:7860`），打开就能用。

- **自动适配**：群晖 / 绿联 / 铁威马（`/volume1`）、飞牛（`/vol1/1000`）、威联通（`/share`），数据放各家 `docker` 共享文件夹下的 `mediaforge/`，**File Station 里能看到**。
- **升级/重装**：再跑一次同一条命令即可（拉最新镜像 + 复用原密钥，不会导致已保存账号失效）。
- 密钥自动生成并存在 `.../mediaforge/mediaforge.env`（**请备份**）。
- 若 `cdn.jsdelivr.net` 慢，把地址换成 `https://raw.githubusercontent.com/lipin113/mediaforge/main/deploy/install-nas.sh`。
- **万一提示"未能自动识别数据卷"**（少数机型/铁威马某些版本路径特殊）：在命令末尾加上你在 File Station 里能看到的 docker 共享文件夹真实路径即可，例如：
  ```bash
  curl -fsSL https://cdn.jsdelivr.net/gh/lipin113/mediaforge@main/deploy/install-nas.sh | sudo bash -s -- /你的共享文件夹/docker
  ```
- 怎么进 NAS 的 SSH：群晖在「控制面板 → 终端机和 SNMP → 启用 SSH」，其它 NAS 类似。装完就不用再碰命令行了，全在网页管理。

> 下面是**手动部署**方式（想自己控制路径、或非 NAS 的普通服务器用）。不想装 Docker 的看 [Linux 原生部署](Native-Linux)。

---

MediaForge 以 Docker 镜像发布，已托管在**阿里云镜像仓库（公开，无需登录即可拉取）**。你**不需要下载源码、不需要本地构建**，拉取镜像直接运行即可。

> **镜像地址**
> ```
> crpi-d1fqcfhokj0htk9o.cn-shenzhen.personal.cr.aliyuncs.com/mediafore/mediaforge:latest
> ```
> 支持 **amd64（x86_64）和 arm64（如群晖 ARM、树莓派、部分 NAS）双架构**，`docker pull` 会自动匹配你的 CPU 架构。

### 0. 前提

- 一台装了 Docker 的机器（Linux / 群晖 / 威联通 / 任意支持 Docker 的 NAS）。
- Docker 版本建议 20.10 以上（支持 `docker compose` 子命令）。
- 挂载网盘需要 **FUSE**（绝大多数 Linux/NAS 自带；群晖需确认已支持 `/dev/fuse`）。

### 1. 拉取镜像

```bash
docker pull crpi-d1fqcfhokj0htk9o.cn-shenzhen.personal.cr.aliyuncs.com/mediafore/mediaforge:latest
```

拉取后 `docker images` 能看到这个镜像就说明成功了。

> **⚠️ 拉不下来怎么办（最常见问题）**
> - 这是**公开仓库，不需要 `docker login`**。如果提示 `unauthorized` 或 `pull access denied`，多半是你之前登录过别的私有仓库导致的，先 `docker logout crpi-d1fqcfhokj0htk9o.cn-shenzhen.personal.cr.aliyuncs.com` 再重新 pull。
> - 如果提示 `no matching manifest for ...`：说明你的架构特殊，本镜像只提供 amd64 和 arm64，其它架构（如 armv7 32位）不支持。
> - 如果卡住或超时：换个网络重试，或给 Docker 配置镜像加速。**地址一个字都不能错**，尤其 `mediafore`（不是 mediaforge）、`cn-shenzhen`。建议直接复制本页地址。
> - 群晖用户：在「Container Manager / Docker」套件里，注册表搜索用不了这种自建仓库地址，请用 SSH 登录群晖后用命令行 `docker pull`（见下方群晖专门说明）。

### 2. 准备三个宿主机目录

在宿主机上创建三个目录（**路径你自己定，下面只是示例**）：

- **媒体挂载根目录**：网盘挂载到本地后，真实媒体文件显示在这里。
- **STRM/NFO 输出目录**：生成的 `.strm` 和 `.nfo` 文件保存在这里。
- **运行数据目录**：保存配置、缓存、加密后的账号凭证等。

> **📌 不同平台路径不一样，按你的系统选**（这是本教程通用的关键，别照抄群晖路径）：
>
> | 平台 | 建议路径示例 |
> |---|---|
> | **普通 Linux 服务器**（Ubuntu/Debian/CentOS 等） | `/opt/mediaforge/media`、`/opt/mediaforge/strm`、`/opt/mediaforge/data` |
> | **群晖 Synology** | `/volume1/docker/mediaforge/media` 等（`/volume1` 是群晖的存储卷） |
> | **威联通 QNAP** | `/share/Container/mediaforge/media` 等 |
> | **飞牛 / 极空间 / 其它 NAS** | 各家共享文件夹的实际路径，例如 `/vol1/...`、`/mnt/...` |
>
> 下面的示例统一用普通 Linux 的 `/opt/mediaforge/...`。**你只要把命令里的路径换成你自己系统上真实存在的目录即可**，其它参数都不用改。

以普通 Linux 为例创建目录：

```bash
mkdir -p /opt/mediaforge/media /opt/mediaforge/strm /opt/mediaforge/data
```

### 3. 方式一：一行命令运行（docker run）

适合快速起一个实例。**把下面的路径和三个密钥换成你自己的**，然后整段复制粘贴执行（用 root 或 sudo 运行）。

> 命令分两半：前半段自动把媒体/STRM 目录准备成可传播挂载点（bind + make-rshared，解决 `not a shared mount`），`&&` 后半段才起容器。**一次粘贴即可，不用分步。**

**先看图解**（`←` 后面是每行说明，标了哪些要改、哪些别动）。普通 Linux 服务器/电脑：**只改 3 个 `★必须改` 的密钥，所有 `/opt/mediaforge` 路径原样不动**。

```text
sudo sh -c '
for d in /opt/mediaforge/media /opt/mediaforge/strm /opt/mediaforge/data; do mkdir -p "$d"; done   ← 自动建3个目录,不用改
for d in /opt/mediaforge/media /opt/mediaforge/strm; do
  grep -q " $d " /proc/self/mountinfo || mount --bind "$d" "$d"    ← 挂载传播预处理,不用改
  mount --make-rshared "$d"
done
' && sudo docker run -d --name mediaforge \
  --network host --privileged --init \
  --cap-add SYS_ADMIN --device /dev/fuse:/dev/fuse \
  --security-opt apparmor:unconfined \
  --restart unless-stopped \
  -e FSM_MASTER_KEY=你的主密钥 \                        ← ★必须改:换成你自己编的复杂字母数字
  -e FSM_SESSION_SECRET=你的会话密钥 \                  ← ★必须改:再换一串不一样的
  -e FSM_PROXY_TOKEN=你的播放token \                    ← ★必须改:再换一串不一样的
  -e FSM_MOUNT_HOST_PATH_PREFIX=/opt/mediaforge/media \  ← 媒体目录(你服务器上的),普通Linux不用改;NAS换
  -e FSM_MOUNT_RUNTIME_PATH_PREFIX=/mnt/media \          ← 容器内路径,【绝对不要改】
  -e FSM_STRM_HOST_PATH=/opt/mediaforge/strm \           ← strm目录(你服务器上的),和下面 strm 那行冒号左边一致
  -e FSM_STRM_CONTAINER_PATH=/strm \                     ← 容器内路径,【绝对不要改】
  -e FSM_LOCALFS_BROWSE_ROOT=/hostfs \                   ← 本地路径浏览用,【绝对不要改】
  -v /opt/mediaforge/data:/app/data \                   ← 数据缓存目录。冒号左可改,右/app/data别改
  -v /opt/mediaforge/media:/mnt/media:rshared \          ← 挂载目录。冒号左可改,右/mnt/media别改
  -v /opt/mediaforge/strm:/strm \                       ← strm文件目录。冒号左可改,右/strm别改
  -v /:/hostfs:ro \                                     ← 宿主机根目录只读挂进容器(本地路径浏览用),【绝对不要改】
  crpi-d1fqcfhokj0htk9o.cn-shenzhen.personal.cr.aliyuncs.com/mediafore/mediaforge:latest   ← 镜像地址,不要改
```

⚠️ **上面那段带 `←` 说明的是图解，别直接复制**（`←` 注释会让命令跑不了）。看懂后，**复制下面这段干净的去运行**（普通 Linux 只改 3 个密钥，路径不动）：

```bash
sudo sh -c '
for d in /opt/mediaforge/media /opt/mediaforge/strm /opt/mediaforge/data; do mkdir -p "$d"; done
for d in /opt/mediaforge/media /opt/mediaforge/strm; do
  grep -q " $d " /proc/self/mountinfo || mount --bind "$d" "$d"
  mount --make-rshared "$d"
done
' && sudo docker run -d --name mediaforge \
  --network host --privileged --init \
  --cap-add SYS_ADMIN --device /dev/fuse:/dev/fuse \
  --security-opt apparmor:unconfined \
  --restart unless-stopped \
  -e FSM_MASTER_KEY=你的主密钥 \
  -e FSM_SESSION_SECRET=你的会话密钥 \
  -e FSM_PROXY_TOKEN=你的播放token \
  -e FSM_MOUNT_HOST_PATH_PREFIX=/opt/mediaforge/media \
  -e FSM_MOUNT_RUNTIME_PATH_PREFIX=/mnt/media \
  -e FSM_STRM_HOST_PATH=/opt/mediaforge/strm \
  -e FSM_STRM_CONTAINER_PATH=/strm \
  -e FSM_LOCALFS_BROWSE_ROOT=/hostfs \
  -v /opt/mediaforge/data:/app/data \
  -v /opt/mediaforge/media:/mnt/media:rshared \
  -v /opt/mediaforge/strm:/strm \
  -v /:/hostfs:ro \
  crpi-d1fqcfhokj0htk9o.cn-shenzhen.personal.cr.aliyuncs.com/mediafore/mediaforge:latest
```

启动后访问 `http://宿主机IP:7860` 就能看到登录界面。

#### 📝 命令里每一项要不要改（对照这张表，一目了然）

| 命令里的内容 | 要不要改 | 说明 |
|---|---|---|
| `FSM_MASTER_KEY=你的主密钥` | ✅ **必须改** | 换成你自己编的复杂字母数字，如 `MyKey_a8x2K9plmZ`（**别照抄示例**） |
| `FSM_SESSION_SECRET=你的会话密钥` | ✅ **必须改** | 再编一串**不一样**的，如 `MySess_q7wE2rT5yu`（别照抄） |
| `FSM_PROXY_TOKEN=你的播放token` | ✅ **必须改** | 再编一串**不一样**的，如 `MyTok_z3c8V1bnM6`（别照抄） |
| 所有 `/opt/mediaforge` 路径 | ⭕ **普通 Linux 不用改** | 直接用，命令会自动建目录；NAS 才换（见下） |
| `FSM_MOUNT_RUNTIME_PATH_PREFIX=/mnt/media`、`FSM_STRM_CONTAINER_PATH=/strm`、`FSM_LOCALFS_BROWSE_ROOT=/hostfs` | ❌ **不要改** | 容器内部路径 |
| 冒号右边：`/app/data`、`/mnt/media`、`/strm` | ❌ **不要改** | 容器内部路径 |
| `-v /:/hostfs:ro` | ❌ **不要改** | 把宿主机根目录只读挂进容器，供本地路径浏览使用；只读，不会改动你的文件 |
| 最后一行镜像地址 `crpi-....../mediaforge:latest` | ❌ **不要改** | 官方镜像地址 |

> **关于三个密钥**：示例值（`MyKey_...` 那些）**只是样子，千万别照抄**，否则和别人用同一个密钥不安全。自己编三串各不相同、越长越乱越好；**第一次设好就别再改**（改了已保存的网盘账号会解不开）；用记事本记下来。

> **关于路径**：`docker run` 里形如 `-v /opt/mediaforge/data:/app/data`，**冒号 `:` 左边**是你服务器上的路径（可改），**右边**是容器内路径（别动）。命令里所有 `/opt/mediaforge` 要换就**全部一起换成同一个新路径**（包括 `FSM_STRM_HOST_PATH` 那一行），漏一处就会失败。`-v /:/hostfs:ro` 里的 `/` 是宿主机根目录，不是 `/opt/mediaforge`，不要换。

**NAS 用户把所有 `/opt/mediaforge` 换成：**

| 平台 | 换成 |
|---|---|
| 普通 Linux 服务器 / 电脑 | **不用换**，`/opt/mediaforge` |
| 群晖 Synology | `/volume1/docker/mediaforge` |
| 飞牛 fnOS | `/vol1/1000/docker/mediaforge` |
| 威联通 QNAP | `/share/Container/mediaforge` |
>
> **权限**：`mount` 需要 root，所以命令用了 `sudo`（群晖/NAS 管理员账号默认可用）。如果你已经是 root，可把 `sudo` 去掉。

### 4. 方式二：Docker Compose（推荐，挂载功能最完整）

`docker run` 方式不包含**挂载传播预处理**，某些 NAS 上删除网盘挂载后目录会变空，或报 `not a shared mount`。如果你要用挂载功能，**推荐用 Compose**，它会自动处理挂载传播。

> **✅ 最省事：直接下载现成文件**（无需源码）
> 我们在主仓库准备了可直接下载的 compose 和 .env 模板：
> - [`deploy/docker-compose.yml`](https://github.com/lipin113/mediaforge/blob/main/deploy/docker-compose.yml)
> - [`deploy/.env.example`](https://github.com/lipin113/mediaforge/blob/main/deploy/.env.example)
>
> 下载到同一个目录，然后：
> ```bash
> cp .env.example .env    # 编辑 .env 填你自己的密钥和路径
> docker compose up -d
> ```

或者手动新建一个目录，在里面建两个文件：

**`.env`**（填你自己的值）：

```bash
FSM_IMAGE_NAME=crpi-d1fqcfhokj0htk9o.cn-shenzhen.personal.cr.aliyuncs.com/mediafore/mediaforge:latest
FSM_CONTAINER_NAME=mediaforge

FSM_MASTER_KEY=自己随便写一串复杂密钥
FSM_SESSION_SECRET=自己随便写一串复杂密钥
FSM_PROXY_TOKEN=自己随便写一串复杂token

FSM_MEDIA_HOST_PATH=/opt/mediaforge/media
FSM_STRM_HOST_PATH=/opt/mediaforge/strm
FSM_DATA_HOST_PATH=/opt/mediaforge/data
```

> 群晖/威联通等把上面三个路径换成你系统里的真实目录（见第 2 步的平台路径表）。

**`docker-compose.yml`**（纯拉镜像版，无需源码）：

```yaml
services:
  mediaforge-prepare:
    image: ${FSM_IMAGE_NAME}
    container_name: ${FSM_CONTAINER_NAME:-mediaforge}-prepare
    privileged: true
    pid: host
    entrypoint: ["/bin/sh", "-lc"]
    command:
      - |
        set -eu
        for t in "${FSM_MEDIA_HOST_PATH:?}" "${FSM_STRM_HOST_PATH:?}"; do
          nsenter -t 1 -m -- sh -lc '
            set -eu
            mkdir -p "$$1"
            grep -F " $$1 " /proc/self/mountinfo >/dev/null 2>&1 || mount --bind "$$1" "$$1"
            mount --make-rshared "$$1"
          ' sh "$$t"
        done
    restart: "no"

  mediaforge:
    image: ${FSM_IMAGE_NAME}
    container_name: ${FSM_CONTAINER_NAME:-mediaforge}
    depends_on:
      mediaforge-prepare:
        condition: service_completed_successfully
    init: true
    restart: unless-stopped
    network_mode: host
    privileged: true
    cap_add:
      - SYS_ADMIN
    devices:
      - /dev/fuse:/dev/fuse
    security_opt:
      - apparmor:unconfined
    environment:
      FSM_MASTER_KEY: ${FSM_MASTER_KEY:?}
      FSM_SESSION_SECRET: ${FSM_SESSION_SECRET:?}
      FSM_PROXY_TOKEN: ${FSM_PROXY_TOKEN:?}
      FSM_HTTP_LISTEN: ":7860"
      FSM_PROXY_LISTEN: ":17860"
      FSM_DATA_ROOT: /app/data
      FSM_MOUNT_CACHE_DIR: /app/data/cache
      FSM_MOUNT_HOST_PATH_PREFIX: ${FSM_MEDIA_HOST_PATH:?}
      FSM_MOUNT_RUNTIME_PATH_PREFIX: /mnt/media
      FSM_STRM_HOST_PATH: ${FSM_STRM_HOST_PATH:?}
      FSM_STRM_CONTAINER_PATH: /strm
      FSM_LOCALFS_BROWSE_ROOT: /hostfs
      FSM_DOCKER_HAIRPIN_FIX_ENABLED: "true"
    volumes:
      - ${FSM_DATA_HOST_PATH:-./data}:/app/data
      - type: bind
        source: ${FSM_MEDIA_HOST_PATH:?}
        target: /mnt/media
        bind:
          propagation: rshared
      - type: bind
        source: ${FSM_STRM_HOST_PATH:?}
        target: /strm
      # 宿主机根目录只读挂进容器，供本地路径浏览使用
      - type: bind
        source: /
        target: /hostfs
        read_only: true
```

然后启动：

```bash
docker compose up -d
```

> 旧版 Docker 用 `docker-compose up -d`。更新镜像：`docker compose pull && docker compose up -d`。

### 5. 访问

- **Web 管理界面**：`http://宿主机IP:7860`
- **播放网关健康检查**：`http://宿主机IP:17860/health`

第一次打开是登录/注册界面。用邮箱注册账号后即可直接使用（说明见 [登录与激活](Login-and-Activation) 和 [联系与支持](Support)）。

> **在 Web 界面里填路径时用的是容器内路径**：媒体填 `/mnt/media`，STRM/NFO 填 `/strm`（不是宿主机路径）。

### 6. 关于 FUSE 挂载

挂载网盘需要 FUSE。上面的 compose 已内置 `privileged`、`/dev/fuse`、`rshared` 挂载传播。

如果某些 NAS 报 `not a shared mount`，说明该宿主机目录不支持挂载传播——把 `FSM_MEDIA_HOST_PATH` 换到支持传播的目录，或在宿主机上手动执行 `mount --make-rshared /你的媒体目录`。

> **关于 PUID / PGID / TZ（用惯 MoviePilot、群晖套件的用户请看）**
> 本镜像**不需要**也**不使用** `PUID` / `PGID` / `UMASK` / `TZ` 这些变量，填了也不生效——请不要照搬其它项目的这几个参数。
> - **权限**：容器以 `privileged` 运行，直接读写你映射的宿主机目录，无需设用户/组 ID。
> - **时区**：程序内部已固定使用东八区（Asia/Shanghai），无需设置 `TZ`。
>
> 本镜像认的环境变量只有 `FSM_` 开头的那些（见上面的 `.env` / `docker run` 示例），照着填即可。

### 7. 如果 Emby / Jellyfin / Plex 也在 Docker 里

媒体服务器容器要读取 MediaForge 挂载到宿主机的真实媒体目录时，媒体服务器那个容器的媒体卷必须开启传播：

```yaml
volumes:
  - /你的宿主机媒体挂载目录:/media:rslave
```

否则删除某个网盘挂载再重挂后，宿主机能看到内容，但媒体服务器容器里会变成空目录。

### 8. 常用运维命令

```bash
docker logs -f mediaforge          # 看运行日志
docker restart mediaforge          # 重启
docker compose pull && docker compose up -d   # 更新到最新镜像
docker stop mediaforge && docker rm mediaforge # 停止并删除容器（数据在宿主机目录里，不会丢）
```

### 9. 卸载 / 彻底删除

> **⚠️ 遇到「停了 Docker、删了容器，数据文件夹却删不掉，报『删除失败，请检查您是否有适当的权限』」？这是正常现象，不是权限问题。**
>
> **原因**：安装时为了让网盘 FUSE 挂载在宿主机可见，对 `media`、`strm` 两个目录做了 `mount --bind` + `--make-rshared`。这层挂载建在宿主机上、**不归 Docker 容器生命周期管**——所以容器删了之后，这两个目录仍是「活的挂载点」，File Station 删它就会报权限错（其实是挂载点被占用）。手动 `docker stop` / `docker rm` 解决不了这一层。

**最省事：一条命令自动卸载**（停容器 + 卸载所有残留挂载，**保留**数据目录，之后你就能在 File Station 里正常删了）：

```bash
curl -fsSL https://cdn.jsdelivr.net/gh/lipin113/mediaforge@main/deploy/uninstall-nas.sh | sudo bash
```

想**连数据目录一起删掉**（含密钥 `mediaforge.env` 和加密缓存 `data/`），加 `--purge`：

```bash
curl -fsSL https://cdn.jsdelivr.net/gh/lipin113/mediaforge@main/deploy/uninstall-nas.sh | sudo bash -s -- --purge
```

- 若安装时手动指定过路径，卸载也照样传：`... | sudo bash -s -- /你的docker路径`（要删目录再补 `--purge`）。
- 脚本会自动定位数据目录、按「先子挂载后父挂载」的顺序把残留挂载卸干净，卸不动的会用延迟卸载兜底。
- `cdn.jsdelivr.net` 慢就换 `https://raw.githubusercontent.com/lipin113/mediaforge/main/deploy/uninstall-nas.sh`。

**手动卸载**（不想用脚本时，SSH 登录 NAS 用 root 执行；把路径换成你自己的）：

```bash
# 1) 停并删容器
docker rm -f mediaforge
# 2) 卸载残留挂载(先卸 media 下的网盘子挂载,再卸 media/strm 自身的 bind 挂载)
#    先看还有哪些挂载点:
grep mediaforge /proc/self/mountinfo
#    逐个卸载(群晖示例路径,按上面查到的实际路径卸):
umount /volume1/docker/mediaforge/media 2>/dev/null || umount -l /volume1/docker/mediaforge/media
umount /volume1/docker/mediaforge/strm  2>/dev/null || umount -l /volume1/docker/mediaforge/strm
# 3) 确认没残留后就能删目录了
grep mediaforge /proc/self/mountinfo   # 无输出=干净
rm -rf /volume1/docker/mediaforge      # 或直接在 File Station 里删
```

> 实在卸不动（被别的进程占用）时，**重启一次 NAS** 就会释放所有挂载，之后即可正常删除目录。

---

## English

MediaForge ships as a Docker image, hosted on **Alibaba Cloud Container Registry (public — no login needed to pull)**. You **don't need the source code and don't need to build locally** — just pull the image and run.

> **Image address**
> ```
> crpi-d1fqcfhokj0htk9o.cn-shenzhen.personal.cr.aliyuncs.com/mediafore/mediaforge:latest
> ```
> **Multi-arch: amd64 (x86_64) and arm64** (e.g. ARM Synology, Raspberry Pi, some NAS). `docker pull` auto-selects your CPU architecture.

### 0. Prerequisites

- A machine with Docker (Linux / Synology / QNAP / any Docker-capable NAS).
- Docker 20.10+ recommended (supports the `docker compose` subcommand).
- Mounting cloud drives needs **FUSE** (built into most Linux/NAS; on Synology confirm `/dev/fuse` is available).

### 1. Pull the image

```bash
docker pull crpi-d1fqcfhokj0htk9o.cn-shenzhen.personal.cr.aliyuncs.com/mediafore/mediaforge:latest
```

### 2. Prepare two host directories

Pick paths that exist on **your** system — the examples below are just examples:

| Platform | Example paths |
|---|---|
| **Plain Linux server** | `/opt/mediaforge/media`, `/opt/mediaforge/strm`, `/opt/mediaforge/data` |
| **Synology** | `/volume1/docker/mediaforge/...` (`/volume1` is Synology's volume) |
| **QNAP** | `/share/Container/mediaforge/...` |
| **Other NAS** | your share's real path, e.g. `/vol1/...`, `/mnt/...` |

- **Media mount root** — where mounted cloud files appear.
- **STRM/NFO output** — where `.strm` and `.nfo` files are written.
- **Runtime data** — config, cache, encrypted account credentials.

Examples use plain-Linux `/opt/mediaforge/...`. **Just replace the paths with real directories on your system**; leave everything else unchanged.

```bash
mkdir -p /opt/mediaforge/media /opt/mediaforge/strm /opt/mediaforge/data
```

### 3. Option A: one-line run (docker run)

**Read the diagram first** (`←` marks each line — what to change, what to leave). On a plain Linux server/PC: **change only the 3 `★CHANGE` secrets; leave every `/opt/mediaforge` path as-is**.

```text
sudo sh -c '
for d in /opt/mediaforge/media /opt/mediaforge/strm /opt/mediaforge/data; do mkdir -p "$d"; done   ← auto-creates 3 dirs, keep
for d in /opt/mediaforge/media /opt/mediaforge/strm; do
  grep -q " $d " /proc/self/mountinfo || mount --bind "$d" "$d"    ← mount-propagation prep, keep
  mount --make-rshared "$d"
done
' && sudo docker run -d --name mediaforge \
  --network host --privileged --init \
  --cap-add SYS_ADMIN --device /dev/fuse:/dev/fuse \
  --security-opt apparmor:unconfined \
  --restart unless-stopped \
  -e FSM_MASTER_KEY=your-master-key \                    ← ★CHANGE: your own random string
  -e FSM_SESSION_SECRET=your-session-secret \            ← ★CHANGE: a different one
  -e FSM_PROXY_TOKEN=your-playback-token \               ← ★CHANGE: another different one
  -e FSM_MOUNT_HOST_PATH_PREFIX=/opt/mediaforge/media \  ← host media dir; plain Linux keep, NAS replace
  -e FSM_MOUNT_RUNTIME_PATH_PREFIX=/mnt/media \          ← in-container path, DO NOT change
  -e FSM_STRM_HOST_PATH=/opt/mediaforge/strm \           ← host strm dir; same as the left side of the strm line below
  -e FSM_STRM_CONTAINER_PATH=/strm \                     ← in-container path, DO NOT change
  -e FSM_LOCALFS_BROWSE_ROOT=/hostfs \                   ← for the local path browser, DO NOT change
  -v /opt/mediaforge/data:/app/data \                    ← data/cache dir. left changeable, right /app/data keep
  -v /opt/mediaforge/media:/mnt/media:rshared \          ← mount dir. left changeable, right /mnt/media keep
  -v /opt/mediaforge/strm:/strm \                        ← strm files dir. left changeable, right /strm keep
  -v /:/hostfs:ro \                                      ← host root, read-only, for the local path browser. DO NOT change
  crpi-d1fqcfhokj0htk9o.cn-shenzhen.personal.cr.aliyuncs.com/mediafore/mediaforge:latest   ← image, DO NOT change
```

⚠️ **The block above (with `←`) is a diagram — don't copy it** (the `←` notes break the command). Once you understand it, **copy the clean block below to run** (plain Linux: change only the 3 secrets, keep paths):

```bash
sudo sh -c '
for d in /opt/mediaforge/media /opt/mediaforge/strm /opt/mediaforge/data; do mkdir -p "$d"; done
for d in /opt/mediaforge/media /opt/mediaforge/strm; do
  grep -q " $d " /proc/self/mountinfo || mount --bind "$d" "$d"
  mount --make-rshared "$d"
done
' && sudo docker run -d --name mediaforge \
  --network host --privileged --init \
  --cap-add SYS_ADMIN --device /dev/fuse:/dev/fuse \
  --security-opt apparmor:unconfined \
  --restart unless-stopped \
  -e FSM_MASTER_KEY=your-master-key \
  -e FSM_SESSION_SECRET=your-session-secret \
  -e FSM_PROXY_TOKEN=your-playback-token \
  -e FSM_MOUNT_HOST_PATH_PREFIX=/opt/mediaforge/media \
  -e FSM_MOUNT_RUNTIME_PATH_PREFIX=/mnt/media \
  -e FSM_STRM_HOST_PATH=/opt/mediaforge/strm \
  -e FSM_STRM_CONTAINER_PATH=/strm \
  -e FSM_LOCALFS_BROWSE_ROOT=/hostfs \
  -v /opt/mediaforge/data:/app/data \
  -v /opt/mediaforge/media:/mnt/media:rshared \
  -v /opt/mediaforge/strm:/strm \
  -v /:/hostfs:ro \
  crpi-d1fqcfhokj0htk9o.cn-shenzhen.personal.cr.aliyuncs.com/mediafore/mediaforge:latest
```

Then open `http://HOST_IP:7860`.

#### 📝 What to change (at a glance)

| Item in the command | Change? | Notes |
|---|---|---|
| `FSM_MASTER_KEY=your-master-key` | ✅ **Must change** | Your own random string, e.g. `MyKey_a8x2K9plmZ` (**don't copy the example**) |
| `FSM_SESSION_SECRET=your-session-secret` | ✅ **Must change** | A **different** one, e.g. `MySess_q7wE2rT5yu` |
| `FSM_PROXY_TOKEN=your-playback-token` | ✅ **Must change** | Another **different** one, e.g. `MyTok_z3c8V1bnM6` |
| All `/opt/mediaforge` paths | ⭕ **Keep on plain Linux** | Auto-created; NAS users replace (see below) |
| `FSM_MOUNT_RUNTIME_PATH_PREFIX=/mnt/media`, `FSM_STRM_CONTAINER_PATH=/strm`, `FSM_LOCALFS_BROWSE_ROOT=/hostfs` | ❌ **Don't change** | In-container paths |
| Right of colon: `/app/data`, `/mnt/media`, `/strm` | ❌ **Don't change** | In-container paths |
| `-v /:/hostfs:ro` | ❌ **Don't change** | Host root mounted read-only for the local path browser; it never changes your files |
| Last line image `crpi-....../mediaforge:latest` | ❌ **Don't change** | Official image address |

> **Secrets**: the `MyKey_...` examples are **just samples — never copy them verbatim** (sharing a key with others is insecure). Invent three different, long, random strings; **never change them after the first run** (saved credentials would fail to decrypt); save them offline.

> **Paths**: in `-v /opt/mediaforge/data:/app/data`, **left of `:`** is your host path (changeable), **right** is in-container (leave it). If you change `/opt/mediaforge`, change **every** occurrence to the same path (including the `FSM_STRM_HOST_PATH` line). The `/` in `-v /:/hostfs:ro` is the host root, not `/opt/mediaforge` — leave it.

**NAS users replace every `/opt/mediaforge` with:**

| Platform | Replace with |
|---|---|
| Plain Linux server / PC | keep `/opt/mediaforge` (no change) |
| Synology | `/volume1/docker/mediaforge` |
| fnOS (Feiniu) | `/vol1/1000/docker/mediaforge` |
| QNAP | `/share/Container/mediaforge` |

> **Permissions**: `mount` needs root, hence `sudo`. If you're already root, drop it.

### 4. Option B: Docker Compose (recommended, full mount support)

> **✅ Easiest: download ready-made files** (no source needed)
> - [`deploy/docker-compose.yml`](https://github.com/lipin113/mediaforge/blob/main/deploy/docker-compose.yml)
> - [`deploy/.env.example`](https://github.com/lipin113/mediaforge/blob/main/deploy/.env.example)
>
> Download both into one directory, then:
> ```bash
> cp .env.example .env    # edit .env with your secrets and paths
> docker compose up -d
> ```

Or manually create a directory with two files:

**`.env`**:

```bash
FSM_IMAGE_NAME=crpi-d1fqcfhokj0htk9o.cn-shenzhen.personal.cr.aliyuncs.com/mediafore/mediaforge:latest
FSM_CONTAINER_NAME=mediaforge

FSM_MASTER_KEY=your-own-master-key
FSM_SESSION_SECRET=your-own-session-secret
FSM_PROXY_TOKEN=your-own-playback-token

FSM_MEDIA_HOST_PATH=/opt/mediaforge/media
FSM_STRM_HOST_PATH=/opt/mediaforge/strm
FSM_DATA_HOST_PATH=/opt/mediaforge/data
```

**`docker-compose.yml`** (pull-only, no source needed) — same file as the Chinese section above; copy it verbatim.

Then:

```bash
docker compose up -d
```

> Legacy Docker: `docker-compose up -d`. Update: `docker compose pull && docker compose up -d`.

### 5. Access

- **Web admin UI**: `http://HOST_IP:7860`
- **Playback gateway health check**: `http://HOST_IP:17860/health`

First launch shows the login/register screen. Register with your email and you can use it right away (see [Login & Activation](Login-and-Activation) and [Contact & Support](Support)).

> **In the Web UI, enter container paths**: media `/mnt/media`, STRM/NFO `/strm` (not host paths).

### 6. About FUSE mounting

The compose above already includes `privileged`, `/dev/fuse`, and `rshared` propagation. If a NAS reports `not a shared mount`, move `FSM_MEDIA_HOST_PATH` to a directory that supports propagation, or run `mount --make-rshared /your/media/dir` on the host.

> **About PUID / PGID / TZ (if you're used to MoviePilot or Synology packages)**
> This image does **not** use `PUID` / `PGID` / `UMASK` / `TZ` — setting them has no effect, so don't copy those from other projects.
> - **Permissions**: the container runs `privileged` and reads/writes your mapped host dirs directly; no user/group ID needed.
> - **Timezone**: the app is fixed to UTC+8 (Asia/Shanghai) internally; no `TZ` needed.
>
> The only env vars this image reads are the `FSM_`-prefixed ones shown above.

### 7. If Emby / Jellyfin / Plex also run in Docker

The media-server container's media volume must enable propagation:

```yaml
volumes:
  - /your/host/media/dir:/media:rslave
```

Otherwise, after removing and re-adding a drive mount, the host sees content but the media-server container shows an empty directory.

### 8. Handy ops commands

```bash
docker logs -f mediaforge
docker restart mediaforge
docker compose pull && docker compose up -d
docker stop mediaforge && docker rm mediaforge   # data stays in host dirs
```

### 9. Uninstall / fully remove

> **⚠️ Stopped Docker, removed the container, but the data folder won't delete — "delete failed, check your permissions"? This is expected, not a real permission problem.**
>
> **Why**: to make cloud-drive FUSE mounts visible on the host, the installer runs `mount --bind` + `--make-rshared` on the `media` and `strm` directories. Those mounts live on the host and are **not tied to the container's lifecycle** — so after the container is gone, the two directories are still *live mount points*, and File Station refuses to delete them (the "permission" error really means "mount point busy"). Plain `docker stop` / `docker rm` doesn't clear this layer.

**Easiest — one command** (stops the container + unmounts all leftovers, **keeps** the data dir so you can then delete it normally in File Station):

```bash
curl -fsSL https://cdn.jsdelivr.net/gh/lipin113/mediaforge@main/deploy/uninstall-nas.sh | sudo bash
```

To **also delete the data directory** (including the `mediaforge.env` keys and the encrypted `data/` cache), add `--purge`:

```bash
curl -fsSL https://cdn.jsdelivr.net/gh/lipin113/mediaforge@main/deploy/uninstall-nas.sh | sudo bash -s -- --purge
```

- If you passed a custom path at install time, pass it here too: `... | sudo bash -s -- /your/docker/path` (append `--purge` to delete the dir).
- The script auto-locates the data dir and unmounts leftovers child-first, with lazy unmount as a fallback.
- If `cdn.jsdelivr.net` is slow, use `https://raw.githubusercontent.com/lipin113/mediaforge/main/deploy/uninstall-nas.sh`.

**Manual uninstall** (SSH into the NAS as root; replace paths with yours):

```bash
# 1) stop & remove the container
docker rm -f mediaforge
# 2) unmount leftovers (child mounts under media first, then the media/strm bind mounts)
grep mediaforge /proc/self/mountinfo                 # see what's still mounted
umount /volume1/docker/mediaforge/media 2>/dev/null || umount -l /volume1/docker/mediaforge/media
umount /volume1/docker/mediaforge/strm  2>/dev/null || umount -l /volume1/docker/mediaforge/strm
# 3) once clean, the folder deletes fine
grep mediaforge /proc/self/mountinfo                 # no output = clean
rm -rf /volume1/docker/mediaforge                    # or delete in File Station
```

> If a mount stubbornly stays busy, **rebooting the NAS** releases all mounts, after which the folder deletes normally.

