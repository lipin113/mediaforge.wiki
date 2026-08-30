# 快速上手 / Quick Start

> 中文在前，English below.

---

## 中文

装好并启动后（见 [安装部署](Installation)），按下面几步就能跑起全自动流程。

### 1. 注册 / 登录

打开 `http://宿主机IP:7860`，用邮箱注册账号，注册完即可直接使用，后台服务随即启动挂载和自动流程。

### 2. 添加网盘账号

进入网盘管理，选择网盘类型（115 / 阿里 / 百度 / 夸克 / 夸克TV / 123 / 天翼 / 移动 / 光鸭 等），按提示登录：

- 扫码登录：手机 App 扫码确认
- Cookie / 设备码等：按各网盘对应入口录入

登录成功后即可浏览该网盘目录。

### 3. 使用 STRM 库

开启 **STRM 库模式**：为每个视频生成本地 `.strm`，Emby 扫这个库，播放时动态转直链，省空间、内外网通吃。见 [STRM 库模式](STRM-Library)。（也可选把网盘挂载成本地目录让 Emby 直扫，按需开启。）

### 4. 开启自动重命名

在自动重命名设置里填入 TMDB API Key、开启监听。之后网盘新增的影视会自动按 TMDB 规范重命名（电影 / 电视剧 / 季集）。

> 重要：**总是在"重命名之后"才触发 Emby**。也就是说，先规范命名，再刮削入库。

### 5. 配置 Emby（可选，但推荐）

在「Emby 与通知」里填 Emby 地址和 API Key，配置媒体库映射，MediaForge 就能在整理完成后自动通知 Emby 扫描对应库。见 [Emby 配置](Emby-Setup)。

### 全自动流程一览

```
网盘新增影视
   → 实时监听（原生变更日志）
   → 自动 TMDB 规范重命名
   → 生成 .strm/.nfo → Emby 扫 STRM 库
   → Emby 刮削入库
   → 到位通知
```

---

## English

After installing and starting (see [Installation](Installation)), a few steps get the full pipeline running.

### 1. Register / log in

Open `http://HOST_IP:7860` and register with your email — you can use it right away, and the background service starts mounts and automation immediately.

### 2. Add a cloud-drive account

Go to drive management, pick the drive type (115 / Aliyun / Baidu / Quark / Quark TV / 123 / Tianyi / China Mobile / Guangyapan, etc.) and log in as prompted:

- QR login: scan with the drive's mobile app to confirm
- Cookie / device code, etc.: enter via the matching entry for that drive

Once logged in you can browse that drive's directories.

### 3. Use the STRM library

Enable **STRM Library mode**: a local `.strm` is generated per video, Emby scans this library, and the link resolves live at playback — saving space and working on both LAN and WAN. See [STRM Library](STRM-Library). (Mounting a drive as a local directory for Emby to scan directly is also available, optional.)

### 4. Enable auto-rename

In auto-rename settings, enter your TMDB API Key and turn on watching. New video content in the drive is then automatically renamed to TMDB-compliant names (movie / TV / season-episode).

> Important: **Emby is always triggered only AFTER renaming.** Names are normalized first, then scraped/imported.

### 5. Configure Emby (optional but recommended)

Under "Emby & Notifications", enter your Emby URL and API Key and set up library mappings. MediaForge then notifies Emby to scan the right library after organizing finishes. See [Emby Setup](Emby-Setup).

### Full pipeline at a glance

```
New video in cloud drive
   → real-time watch (native change log)
   → automatic TMDB-compliant rename
   → generate .strm/.nfo → Emby scans STRM library
   → Emby scrape & import
   → completion notification
```
