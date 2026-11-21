# Linux 原生部署（不装 Docker）/ Native Linux (no Docker)

> 中文在前，English below. 适合不想装 Docker、或环境装不了 Docker 的 Linux 服务器。直接跑原生二进制。

> 想用 Docker 的看这页：[Docker / Linux 部署教程](Docker-and-Linux)。

---

## 中文

MediaForge 的原生二进制**就打包在官方镜像里**（`/app/fsdockerd`）。**不需要 Docker**，直接在系统上跑。二进制是**静态编译**的（不依赖系统库版本），任何 x86_64 / arm64 的 Linux 都能跑。

## 🚀 一条命令安装（推荐，全自动）

用 **root**（或 sudo）在你的 Linux 服务器上执行**这一条命令**，全自动完成：装依赖 → 从镜像取二进制 → 生成密钥 → 建服务 → 启动 + 开机自启：

```bash
curl -fsSL https://cdn.jsdelivr.net/gh/lipin113/mediaforge@main/deploy/install-native.sh | sudo bash
```

跑完会打印出访问地址（`http://你的服务器IP:7860`），打开就能用。

- **架构自动识别**（x86_64 / arm64），**密钥自动生成并保存**在 `/opt/mediaforge/mediaforge.env`（请备份此文件）。
- **升级/重装**：再跑一次同一条命令即可——会拉取最新二进制并**复用原密钥**（不会导致已保存账号失效）。
- 装完的常用命令：`systemctl restart mediaforge`（重启）、`journalctl -u mediaforge -f`（看日志）、`systemctl stop mediaforge`（停止）。
- 若 `cdn.jsdelivr.net` 拉不动，把命令里的地址换成 `https://raw.githubusercontent.com/lipin113/mediaforge/main/deploy/install-native.sh`。

> 挂载网盘功能依赖 `fuse3` 和 `rclone`，脚本已自动安装。只用 STRM 不用挂载则无所谓。

### 📁 脚本把东西装在哪（重要，先看清楚）

一键脚本全部装在 **`/opt/mediaforge/`** 下，自动建好这些目录：

| 用途 | 路径 | 说明 |
|------|------|------|
| **网盘挂载位置（media）** | `/opt/mediaforge/media` | 网盘挂载到本地后，**真实媒体文件显示在这里**。给 Emby/Jellyfin/Plex 扫库时，指向这个目录（或其子目录）。 |
| **STRM / NFO 存放** | `/opt/mediaforge/strm` | 生成的 `.strm` / `.nfo` 文件放这里。STRM 媒体库指向这个目录。 |
| 程序数据 | `/opt/mediaforge/data` | 配置、缓存、加密后的账号凭证。 |
| 二进制 | `/opt/mediaforge/fsdockerd` | 主程序。 |
| 密钥文件 | `/opt/mediaforge/mediaforge.env` | 三个密钥 + 路径配置，**请务必备份**（尤其 `FSM_MASTER_KEY`，丢了已保存的账号解不开）。 |

**⚠️ 关于在 Web 界面里填路径：**

- **挂载目录**：媒体挂载路径已由脚本写死为 `/opt/mediaforge/media`（`mediaforge.env` 里的 `FSM_MOUNT_HOST_PATH_PREFIX` 和 `FSM_MOUNT_RUNTIME_PATH_PREFIX`）。在网盘挂载设置里，挂载点填 `/opt/mediaforge/media` 或它下面的子目录（如 `/opt/mediaforge/media/电影`）。
- **STRM 输出目录**：脚本只是**预建了空目录** `/opt/mediaforge/strm`，并没有写进配置。你要在 **Web 界面的 STRM 设置里手动填** `/opt/mediaforge/strm`（原生方式直接用宿主机真实路径，不像 Docker 要区分容器内外）。

**想换到别的位置**（比如挂到大容量数据盘 `/data`）：

- 改 **media**：编辑 `/opt/mediaforge/mediaforge.env`，把 `FSM_MOUNT_HOST_PATH_PREFIX` 和 `FSM_MOUNT_RUNTIME_PATH_PREFIX` 两行都改成你的新路径（两者必须一致），然后 `systemctl restart mediaforge`。
- 改 **STRM**：直接在 Web 界面 STRM 设置里填你想要的目录即可，不用改配置文件。
- 换路径前先建好目录并给权限：`mkdir -p /你的新目录 && chmod 755 /你的新目录`。

---

<details>
<summary><b>手动分步安装（想了解每一步、或脚本跑不通时用，点击展开）</b></summary>

下面是脚本内部做的事，手动一步步执行也一样。用 `skopeo`（轻量工具，**不需要 Docker 守护进程**）从阿里云镜像仓库把二进制取出来。

### 0. 前提

- 一台 Linux 服务器（x86_64 或 arm64），有 root / sudo。
- 挂载网盘需要 **FUSE**（`fuse3`）和 **rclone**（下面会装）。

### 1. 安装取二进制的工具 skopeo

```bash
# Debian / Ubuntu
sudo apt-get update && sudo apt-get install -y skopeo
# CentOS / RHEL / Rocky
# sudo yum install -y skopeo
```

### 2. 从阿里云镜像仓库取出原生二进制

镜像是双架构的，按你的 CPU 架构取（`uname -m` 看架构：`x86_64` 用 amd64，`aarch64` 用 arm64）。

整段复制执行（**amd64 机器**用下面这段；arm64 把两处 `amd64` 改成 `arm64`）：

```bash
mkdir -p /opt/mediaforge && cd /opt/mediaforge

# 1) 从阿里云镜像仓库拉镜像到本地 OCI 目录（不需要 Docker）
skopeo copy --override-arch amd64 --override-os linux \
  docker://crpi-d1fqcfhokj0htk9o.cn-shenzhen.personal.cr.aliyuncs.com/mediafore/mediaforge:latest \
  oci:/opt/mediaforge/_img:latest

# 2) 从镜像层里解出二进制和配置文件
for b in /opt/mediaforge/_img/blobs/sha256/*; do
  tar tzf "$b" 2>/dev/null | grep -q '^app/fsdockerd$'          && tar xzf "$b" -C /opt/mediaforge app/fsdockerd
  tar tzf "$b" 2>/dev/null | grep -q 'app/configs/config'       && tar xzf "$b" -C /opt/mediaforge app/configs/config.example.json
done
mv /opt/mediaforge/app/fsdockerd /opt/mediaforge/fsdockerd
mkdir -p /opt/mediaforge/configs
mv /opt/mediaforge/app/configs/config.example.json /opt/mediaforge/configs/config.json
rm -rf /opt/mediaforge/_img /opt/mediaforge/app
chmod +x /opt/mediaforge/fsdockerd

# 3) 确认
/opt/mediaforge/fsdockerd -h >/dev/null 2>&1; ls -lh /opt/mediaforge/fsdockerd
```

取完 `/opt/mediaforge/` 下就有 `fsdockerd`（二进制）和 `configs/config.json`（配置）。

### 3. 安装运行依赖（挂载功能需要）

挂载网盘要用 `fuse3`（提供 `/dev/fuse`）和 `rclone`：

```bash
# Debian / Ubuntu
sudo apt-get install -y fuse3 rclone
# CentOS / RHEL
# sudo yum install -y fuse3 rclone
```

> 只用 STRM、不用挂载功能的话，这步可以先跳过（挂载时才需要）。

### 4. 准备目录和配置

建数据目录、媒体目录、STRM 目录：

```bash
mkdir -p /opt/mediaforge/data /opt/mediaforge/media /opt/mediaforge/strm
```

- `data`：程序运行数据（配置、缓存、加密后的账号凭证）
- `media`：网盘挂载到本地后，真实媒体文件显示这里
- `strm`：生成的 `.strm` / `.nfo` 文件

### 5. 手动前台运行（先测试能不能起来）

先手动跑一次，确认能起来（**三个密钥换成你自己编的**，各不相同、越长越乱越好，第一次设好别再改）：

```bash
cd /opt/mediaforge
export FSM_MASTER_KEY=你自己编的复杂密钥
export FSM_SESSION_SECRET=你自己编的另一串密钥
export FSM_PROXY_TOKEN=你自己编的播放token
export FSM_DATA_ROOT=/opt/mediaforge/data
export FSM_MOUNT_CACHE_DIR=/opt/mediaforge/data/cache
export FSM_HTTP_LISTEN=:7860
export FSM_PROXY_LISTEN=:17860
export FSM_MOUNT_HOST_PATH_PREFIX=/opt/mediaforge/media
export FSM_MOUNT_RUNTIME_PATH_PREFIX=/opt/mediaforge/media
export FSM_STRM_HOST_PATH=/opt/mediaforge/strm
export FSM_STRM_CONTAINER_PATH=/opt/mediaforge/strm
export FSM_LOCALFS_BROWSE_ROOT=/
./fsdockerd -config /opt/mediaforge/configs/config.json
```

浏览器打开 `http://服务器IP:7860` 能看到登录界面就说明起来了。按 `Ctrl+C` 停掉，进入下一步做成后台服务。

> **原生方式和 Docker 的一个区别**：原生进程直接跑在宿主机上，挂载路径就是宿主机真实路径（不用像 Docker 那样区分「容器内/外」路径，也不用做挂载传播）。`FSM_MOUNT_HOST_PATH_PREFIX` 和 `FSM_MOUNT_RUNTIME_PATH_PREFIX` 都填同一个宿主机媒体目录即可。

### 6. 做成后台服务（systemd，开机自启 + 常驻）

**① 把密钥写进环境文件**（`/opt/mediaforge/mediaforge.env`，三个密钥换成你上一步用的同样的值）：

```bash
cat > /opt/mediaforge/mediaforge.env <<'EOF'
FSM_MASTER_KEY=你自己编的复杂密钥
FSM_SESSION_SECRET=你自己编的另一串密钥
FSM_PROXY_TOKEN=你自己编的播放token
FSM_DATA_ROOT=/opt/mediaforge/data
FSM_MOUNT_CACHE_DIR=/opt/mediaforge/data/cache
FSM_HTTP_LISTEN=:7860
FSM_PROXY_LISTEN=:17860
FSM_MOUNT_HOST_PATH_PREFIX=/opt/mediaforge/media
FSM_MOUNT_RUNTIME_PATH_PREFIX=/opt/mediaforge/media
FSM_STRM_HOST_PATH=/opt/mediaforge/strm
FSM_STRM_CONTAINER_PATH=/opt/mediaforge/strm
FSM_LOCALFS_BROWSE_ROOT=/
EOF
chmod 600 /opt/mediaforge/mediaforge.env
```

> ⚠️ 密钥要和第 5 步前台测试时用的**完全一致**（尤其 `FSM_MASTER_KEY`，变了已保存的账号凭证会解不开）。

**② 建 systemd 服务**：

```bash
cat > /etc/systemd/system/mediaforge.service <<'EOF'
[Unit]
Description=MediaForge
After=network-online.target
Wants=network-online.target

[Service]
Type=simple
WorkingDirectory=/opt/mediaforge
EnvironmentFile=/opt/mediaforge/mediaforge.env
ExecStart=/opt/mediaforge/fsdockerd -config /opt/mediaforge/configs/config.json
Restart=always
RestartSec=5
# 挂载功能需要（无挂载需求可去掉这两行）
DeviceAllow=/dev/fuse rw
CapabilityBoundingSet=CAP_SYS_ADMIN CAP_SETUID CAP_SETGID

[Install]
WantedBy=multi-user.target
EOF
```

**③ 启动 + 开机自启**：

```bash
sudo systemctl daemon-reload
sudo systemctl enable --now mediaforge
sudo systemctl status mediaforge --no-pager   # 看是否 active (running)
```

常用命令：

```bash
sudo systemctl restart mediaforge     # 重启
sudo systemctl stop mediaforge        # 停止
sudo journalctl -u mediaforge -f      # 看实时日志
```

**升级到新版本**：重新执行第 2 步（skopeo 取二进制覆盖 `/opt/mediaforge/fsdockerd`），然后 `sudo systemctl restart mediaforge`。

### 7. 访问

- Web 管理界面：`http://服务器IP:7860`
- 播放网关健康检查：`http://服务器IP:17860/health`

第一次打开是登录/注册界面。用邮箱注册账号后即可直接使用。

</details>

---

## English

MediaForge's native binary **is bundled inside the official image** (`/app/fsdockerd`). **No Docker needed.** The binary is **statically compiled** — runs on any x86_64 / arm64 Linux.

## 🚀 One-command install (recommended, fully automatic)

Run **this single command** as root (or sudo) — it installs deps, extracts the binary from the image, generates keys, creates the service, and starts it with auto-start on boot:

```bash
curl -fsSL https://cdn.jsdelivr.net/gh/lipin113/mediaforge@main/deploy/install-native.sh | sudo bash
```

It prints the access URL (`http://YOUR_IP:7860`) when done.

- Auto-detects arch (x86_64 / arm64); **keys auto-generated** and saved to `/opt/mediaforge/mediaforge.env` (back this up).
- **Upgrade/reinstall**: run the same command again — pulls the latest binary and **reuses your existing keys**.
- Ops: `systemctl restart mediaforge`, `journalctl -u mediaforge -f`, `systemctl stop mediaforge`.
- If `cdn.jsdelivr.net` is slow, use `https://raw.githubusercontent.com/lipin113/mediaforge/main/deploy/install-native.sh` instead.

### 📁 Where the script puts things (important — read first)

Everything goes under **`/opt/mediaforge/`**. The script creates these directories automatically:

| Purpose | Path | Notes |
|---------|------|-------|
| **Cloud-drive mount location (media)** | `/opt/mediaforge/media` | Once a drive is mounted, **real media files show up here**. Point Emby/Jellyfin/Plex at this directory (or a subdir). |
| **STRM / NFO output** | `/opt/mediaforge/strm` | Generated `.strm` / `.nfo` files go here. Point your STRM library at this directory. |
| Program data | `/opt/mediaforge/data` | Config, cache, encrypted account credentials. |
| Binary | `/opt/mediaforge/fsdockerd` | Main program. |
| Key file | `/opt/mediaforge/mediaforge.env` | Three secrets + path config — **back this up** (especially `FSM_MASTER_KEY`; lose it and saved accounts can't be decrypted). |

**⚠️ About entering paths in the Web UI:**

- **Mount directory**: the media mount path is hard-set by the script to `/opt/mediaforge/media` (`FSM_MOUNT_HOST_PATH_PREFIX` and `FSM_MOUNT_RUNTIME_PATH_PREFIX` in `mediaforge.env`). In the drive mount settings, use `/opt/mediaforge/media` or a subdir under it (e.g. `/opt/mediaforge/media/Movies`).
- **STRM output directory**: the script only **pre-creates the empty dir** `/opt/mediaforge/strm` — it is not written into config. You must **fill `/opt/mediaforge/strm` in the Web UI STRM settings** yourself (native mode uses the real host path directly — no container/host split like Docker).

**To use a different location** (e.g. a large data disk `/data`):

- Change **media**: edit `/opt/mediaforge/mediaforge.env`, set both `FSM_MOUNT_HOST_PATH_PREFIX` and `FSM_MOUNT_RUNTIME_PATH_PREFIX` to your new path (they must match), then `systemctl restart mediaforge`.
- Change **STRM**: just enter the directory you want in the Web UI STRM settings — no config file edit needed.
- Create the dir with permissions first: `mkdir -p /your/new/dir && chmod 755 /your/new/dir`.

---

<details>
<summary><b>Manual step-by-step (what the script does; use if the script fails)</b></summary>

Uses `skopeo` (lightweight, **no Docker daemon**) to extract the binary from the registry.

### 0. Prerequisites

- A Linux server (x86_64 or arm64) with root / sudo.
- Mounting cloud drives needs **FUSE** (`fuse3`) and **rclone** (installed below).

### 1. Install skopeo (to extract the binary)

```bash
# Debian / Ubuntu
sudo apt-get update && sudo apt-get install -y skopeo
# CentOS / RHEL / Rocky
# sudo yum install -y skopeo
```

### 2. Extract the native binary from the registry

Multi-arch image; pick your arch (`uname -m`: `x86_64`→amd64, `aarch64`→arm64). **amd64** shown below; for arm64 change both `amd64` to `arm64`:

```bash
mkdir -p /opt/mediaforge && cd /opt/mediaforge
skopeo copy --override-arch amd64 --override-os linux \
  docker://crpi-d1fqcfhokj0htk9o.cn-shenzhen.personal.cr.aliyuncs.com/mediafore/mediaforge:latest \
  oci:/opt/mediaforge/_img:latest
for b in /opt/mediaforge/_img/blobs/sha256/*; do
  tar tzf "$b" 2>/dev/null | grep -q '^app/fsdockerd$'    && tar xzf "$b" -C /opt/mediaforge app/fsdockerd
  tar tzf "$b" 2>/dev/null | grep -q 'app/configs/config' && tar xzf "$b" -C /opt/mediaforge app/configs/config.example.json
done
mv /opt/mediaforge/app/fsdockerd /opt/mediaforge/fsdockerd
mkdir -p /opt/mediaforge/configs
mv /opt/mediaforge/app/configs/config.example.json /opt/mediaforge/configs/config.json
rm -rf /opt/mediaforge/_img /opt/mediaforge/app
chmod +x /opt/mediaforge/fsdockerd
ls -lh /opt/mediaforge/fsdockerd
```

### 3. Install runtime deps (for mounting)

```bash
sudo apt-get install -y fuse3 rclone      # Debian/Ubuntu
```

> Skip if you only use STRM and not mounting.

### 4. Prepare directories

```bash
mkdir -p /opt/mediaforge/data /opt/mediaforge/media /opt/mediaforge/strm
```

### 5. Test-run in foreground

Replace the three secrets with your own (all different, long; never change after first run):

```bash
cd /opt/mediaforge
export FSM_MASTER_KEY=your-own-master-key
export FSM_SESSION_SECRET=your-own-session-secret
export FSM_PROXY_TOKEN=your-own-playback-token
export FSM_DATA_ROOT=/opt/mediaforge/data
export FSM_MOUNT_CACHE_DIR=/opt/mediaforge/data/cache
export FSM_HTTP_LISTEN=:7860
export FSM_PROXY_LISTEN=:17860
export FSM_MOUNT_HOST_PATH_PREFIX=/opt/mediaforge/media
export FSM_MOUNT_RUNTIME_PATH_PREFIX=/opt/mediaforge/media
export FSM_STRM_HOST_PATH=/opt/mediaforge/strm
export FSM_STRM_CONTAINER_PATH=/opt/mediaforge/strm
export FSM_LOCALFS_BROWSE_ROOT=/
./fsdockerd -config /opt/mediaforge/configs/config.json
```

Open `http://SERVER_IP:7860`. `Ctrl+C` to stop, then set up the service below.

> Unlike Docker, the native process runs directly on the host — the mount path is the real host path (no container/host path split, no mount propagation). Set both `FSM_MOUNT_HOST_PATH_PREFIX` and `FSM_MOUNT_RUNTIME_PATH_PREFIX` to the same host media dir.

### 6. Run as a service (systemd, auto-start + persistent)

**① Secrets in an env file** (`/opt/mediaforge/mediaforge.env`, same values as step 5):

```bash
cat > /opt/mediaforge/mediaforge.env <<'EOF'
FSM_MASTER_KEY=your-own-master-key
FSM_SESSION_SECRET=your-own-session-secret
FSM_PROXY_TOKEN=your-own-playback-token
FSM_DATA_ROOT=/opt/mediaforge/data
FSM_MOUNT_CACHE_DIR=/opt/mediaforge/data/cache
FSM_HTTP_LISTEN=:7860
FSM_PROXY_LISTEN=:17860
FSM_MOUNT_HOST_PATH_PREFIX=/opt/mediaforge/media
FSM_MOUNT_RUNTIME_PATH_PREFIX=/opt/mediaforge/media
FSM_STRM_HOST_PATH=/opt/mediaforge/strm
FSM_STRM_CONTAINER_PATH=/opt/mediaforge/strm
FSM_LOCALFS_BROWSE_ROOT=/
EOF
chmod 600 /opt/mediaforge/mediaforge.env
```

**② Create the service**:

```bash
cat > /etc/systemd/system/mediaforge.service <<'EOF'
[Unit]
Description=MediaForge
After=network-online.target
Wants=network-online.target

[Service]
Type=simple
WorkingDirectory=/opt/mediaforge
EnvironmentFile=/opt/mediaforge/mediaforge.env
ExecStart=/opt/mediaforge/fsdockerd -config /opt/mediaforge/configs/config.json
Restart=always
RestartSec=5
DeviceAllow=/dev/fuse rw
CapabilityBoundingSet=CAP_SYS_ADMIN CAP_SETUID CAP_SETGID

[Install]
WantedBy=multi-user.target
EOF
```

**③ Start + enable**:

```bash
sudo systemctl daemon-reload
sudo systemctl enable --now mediaforge
sudo systemctl status mediaforge --no-pager
```

Ops: `systemctl restart|stop mediaforge`, `journalctl -u mediaforge -f`.
**Upgrade**: redo step 2 (skopeo overwrites the binary), then `systemctl restart mediaforge`.

### 7. Access

- Web UI: `http://SERVER_IP:7860`
- Playback gateway health: `http://SERVER_IP:17860/health`

</details>
