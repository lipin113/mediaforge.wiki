# PC 桌面端使用说明 / Desktop (Windows)

> 中文在前，English below.

---

## 中文

MediaForge 提供 Windows 桌面版，下载即用：在电脑上运行 MediaForge，把网盘整理成媒体库，供**整个局域网**里的电视、手机、其他设备的播放器观看。用法与 NAS / Docker 版一致，只是本机直接跑，无需容器。

### 1. 安装与启动

- 从 [Releases](https://github.com/lipin113/mediaforge/releases) 下载 Windows 版（`.exe`）。
- 运行后，用浏览器打开 **`http://127.0.0.1:7860`** 进入管理界面，用邮箱注册 / 登录后添加网盘账号。
- 若系统防火墙弹窗，请**允许** MediaForge 访问网络（否则局域网其他设备连不上）。

### 2. STRM 内网地址填「本机局域网 IP」

这是和[安卓端](Android)最大的区别：

- **安卓**是本机自用，内网地址固定 `127.0.0.1`。
- **PC 是给整个局域网用**：STRM 的内网地址要填**本机的局域网 IP**（如 `192.168.1.x`），端口默认 `7860`。这样局域网里的电视 / 手机 / 其他播放器才能连过来播放。
- 查看本机局域网 IP：命令行运行 `ipconfig`，看「IPv4 地址」。
- 建议给电脑设**固定局域网 IP**（在路由器里绑定 MAC，或系统里设静态 IP），否则重启后 IP 变了，STRM 里的内网地址就失效。

### 3. 播放

任意支持 WebDAV 的播放器（Emby / Jellyfin / Plex / Infuse / VLC 等）连接 MediaForge 自带的 WebDAV：

- **`http://本机局域网IP:7860/dav`** —— 真实网盘媒体
- **`http://本机局域网IP:7860/strm-dav`** —— STRM 库

或让媒体服务器（Emby 等）扫描 MediaForge 生成的 STRM 目录入库。

### 外网也能看（免 NAS 免云服务器）

和[安卓端](Android)一样，PC 也能当**内外网通吃的影音服务器**：把本机局域网地址（`本机IP:7860`）通过内网穿透（如 **ddnsto** 等）映射到公网，在外网时 MediaForge 的 WebDAV 会自动转成 **302 直链**，让播放器**直接连网盘源站拉流**，不吃你家里的上行带宽。一台旧电脑就能顶一台影音服务器，不用买 NAS、不用租云服务器。

### 4. 其余配置

添加网盘、自动重命名、STRM 库、NFO/豆瓣、字幕、云同步等所有功能配置，与 NAS / Docker 版**完全一致**，详见各配置文档：

- [添加网盘账号](Add-Cloud-Drives) · [自动重命名](Auto-Rename) · [STRM 库](STRM-Library) · [NFO 与豆瓣](NFO-and-Douban) · [Emby 配置](Emby-Setup)

> 💡 PC 桌面版与 [NAS / Docker 部署](Installation) 是同一套逻辑，区别只在“本机直接运行 exe”和“内网地址填本机局域网 IP”。

---

## English

MediaForge offers a Windows desktop build — download and run: it runs on your PC, organizes cloud drives into a media library, and serves players across your **entire LAN** (TVs, phones, other devices). It works the same as the NAS / Docker build, just running natively without a container.

### 1. Install & start

- Download the Windows build (`.exe`) from [Releases](https://github.com/lipin113/mediaforge/releases).
- After launching, open **`http://127.0.0.1:7860`** in a browser for the admin UI; register / log in with email and add cloud-drive accounts.
- If the firewall prompts, **allow** MediaForge network access (otherwise other LAN devices can't connect).

### 2. Set the STRM LAN address to your PC's LAN IP

This is the key difference from the [Android](Android) build:

- **Android** is for the phone itself, so the LAN address is fixed to `127.0.0.1`.
- **PC serves the whole LAN**: set the STRM LAN address to your **PC's LAN IP** (e.g. `192.168.1.x`), port `7860` by default, so TVs / phones / other players on the LAN can connect.
- Find your LAN IP: run `ipconfig` and look at "IPv4 Address".
- Give the PC a **static LAN IP** (bind MAC in the router, or set a static IP in the OS); otherwise the IP may change on reboot and the LAN address baked into STRM would break.

### 3. Playback

Any WebDAV-capable player (Emby / Jellyfin / Plex / Infuse / VLC, etc.) connects to MediaForge's built-in WebDAV:

- **`http://YOUR_PC_LAN_IP:7860/dav`** — real cloud-drive media
- **`http://YOUR_PC_LAN_IP:7860/strm-dav`** — the STRM library

Or have a media server (Emby, etc.) scan the STRM directory MediaForge generates.

### Watch from outside too (no NAS, no cloud server)

Like the [Android](Android) build, a PC can be a **LAN + WAN media server**: map its LAN address (`PC_LAN_IP:7860`) to a public one via a tunnel (e.g. **ddnsto**). When you're away, MediaForge's WebDAV auto-rewrites to **302 direct links**, so players **stream straight from the cloud source**, using none of your home upload bandwidth. One old PC replaces a media server — no NAS, no rented cloud server.

### 4. Everything else

Adding drives, auto-rename, STRM library, NFO/Douban, subtitles, cloud sync — all configuration is **identical** to the NAS / Docker build. See:

- [Add Cloud Drives](Add-Cloud-Drives) · [Auto-Rename](Auto-Rename) · [STRM Library](STRM-Library) · [NFO & Douban](NFO-and-Douban) · [Emby Setup](Emby-Setup)

> 💡 The desktop build shares the same logic as the [NAS / Docker deployment](Installation); the only differences are "run the exe natively" and "use your PC's LAN IP for the LAN address".
