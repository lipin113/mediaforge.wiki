# 安卓使用说明 / Android

> 中文在前，English below.

---

## 中文

MediaForge 提供安卓 APK，直接装在手机上运行：手机既是 MediaForge 的运行端，也是播放端。网盘里的新片会自动整理成媒体库，STRM 生成到手机存储，本机的 WebDAV 播放器直接播放。

### 1. 安装

- 从 [Releases](https://github.com/lipin113/mediaforge/releases) 下载 APK，直接安装。
- 首次安装若提示“未知来源”，按系统提示允许即可。
- 打开 App 即为 MediaForge 的管理界面，用邮箱注册 / 登录后添加网盘账号。

### 2. 三项必做设置（很重要，不做会不正常）

**① STRM 内网地址固定填 `127.0.0.1`**

安卓端 MediaForge 和播放器在**同一台手机**上，走本机回环。所以在设置里，STRM 的**内网地址必须填 `127.0.0.1`**（端口默认 `7860`），不要填手机的局域网 IP。

**② 开启通知权限**

在系统「设置 → 应用 → MediaForge → 通知」里**允许通知**。MediaForge 靠常驻通知维持后台运行，关掉通知后台会被系统限制。

**③ 电池优化改为「无限制」**

在系统「设置 → 应用 → MediaForge → 电池」里，把电池优化 / 后台限制改成**「无限制」**（不同品牌叫法不同：无限制 / 不优化 / 允许后台活动）。否则手机息屏后 MediaForge 会被系统杀掉，自动同步就停了。

> 📌 ②③ 是安卓保活的关键。手机系统默认会限制后台，不放行的话 MediaForge 无法持续监听网盘变更。

### 3. 播放

MediaForge 会把整理好的媒体库以 STRM 形式生成到**手机存储**。本机任意支持 WebDAV 的播放器（如 nPlayer、Infuse、VLC 等），用下面两个地址之一连接 MediaForge 自带的 WebDAV：

- **`http://127.0.0.1:7860/dav`** —— 真实网盘媒体（直接浏览播放网盘里的原始文件）
- **`http://127.0.0.1:7860/strm-dav`** —— STRM 库（重命名刮削整理后的媒体库）

也可以让播放器**直接读取手机存储里的 STRM 文件**播放。两种方式都能随网盘更新实时同步。

> 💡 两个都是 MediaForge 自己提供的 WebDAV 地址，不是网盘官方地址。`/dav` 看原始文件，`/strm-dav` 看整理好的库，按需选用。

### 常见问题

- **后台一会儿就停？** 检查上面的 ②通知 和 ③电池无限制 是否都做了。
- **播放器连不上？** 确认内网地址填的是 `127.0.0.1`、端口 `7860`，且 MediaForge 正在前台或后台运行。
- **想让局域网其他设备也能看？** 安卓端定位是“本机自用”。若要给电视、其他手机播放，建议用 PC / NAS 部署（见 [PC 桌面端](Desktop) 与 [安装部署](Installation)）。

---

## English

MediaForge offers an Android APK that runs directly on your phone: the phone is both the MediaForge host and the player. New media in your cloud drives is auto-organized into a library, STRM files are generated to phone storage, and a local WebDAV player plays them.

### 1. Install

- Download the APK from [Releases](https://github.com/lipin113/mediaforge/releases) and install it.
- If prompted about "unknown sources" on first install, allow it as the system suggests.
- Opening the app shows the MediaForge admin UI; register / log in with email, then add cloud-drive accounts.

### 2. Three required settings (important — skipping these breaks things)

**① Set the LAN address to `127.0.0.1`**

On Android, MediaForge and the player are on the **same phone**, using the loopback interface. So in settings, the STRM **LAN address must be `127.0.0.1`** (default port `7860`) — do not use the phone's LAN IP.

**② Enable notifications**

Go to System Settings → Apps → MediaForge → Notifications and **allow notifications**. MediaForge uses a persistent notification to stay alive in the background; without it the system will restrict it.

**③ Set battery optimization to "Unrestricted"**

In System Settings → Apps → MediaForge → Battery, set battery optimization / background restriction to **"Unrestricted"** (names vary by brand: Unrestricted / Don't optimize / Allow background activity). Otherwise the system kills MediaForge after the screen turns off, stopping auto-sync.

> 📌 ② and ③ are the keys to keeping it alive on Android. The OS restricts background apps by default; without these, MediaForge can't keep watching the cloud drives.

### 3. Playback

MediaForge generates the organized library as STRM files into **phone storage**. Any local WebDAV-capable player (nPlayer, Infuse, VLC, etc.) can connect to MediaForge's built-in WebDAV via one of:

- **`http://127.0.0.1:7860/dav`** — real cloud-drive media (browse and play the original files directly)
- **`http://127.0.0.1:7860/strm-dav`** — the STRM library (the renamed & scraped, organized library)

Alternatively, let the player **read the STRM files directly from phone storage**. Both stay in sync as the cloud drives update.

> 💡 Both are WebDAV addresses served by MediaForge itself, not official cloud-drive URLs. `/dav` shows original files; `/strm-dav` shows the organized library — pick per need.

### Troubleshooting

- **Stops in the background?** Check that ② notifications and ③ unrestricted battery are both set.
- **Player can't connect?** Make sure the LAN address is `127.0.0.1`, port `7860`, and MediaForge is running.
- **Want other LAN devices to watch too?** The Android build is meant for "this phone only." To serve a TV or other phones, deploy on PC / NAS instead (see [Desktop](Desktop) and [Installation](Installation)).
