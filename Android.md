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

**① STRM 内网地址：看你怎么用**

安卓端有两种玩法，内网地址填法不同：

- **只在这台手机上自己看** → STRM 内网地址填 **`127.0.0.1`**（端口默认 `7860`）。MediaForge 和播放器在同一台手机，走本机回环最省事。
- **当影音服务器，给局域网 / 外网其他设备看**（推荐，见下方「把旧手机变成影音服务器」）→ STRM 内网地址填**手机的局域网 IP**（WiFi 分配的地址，如 `192.168.x.x`），**不要填 `127.0.0.1`**，否则别的设备连不上。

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

### 4. 把旧手机变成影音服务器（内外网通吃，免 NAS 免云服务器）

这是 MediaForge 的一大优势：**一台闲置的安卓手机放在家里，就能当私人影音服务器**，局域网和外网都能看，不用买 NAS、不用租云服务器。

**步骤：**

1. **给手机设固定局域网 IP** —— 在路由器里把这台手机的 WiFi IP 固定下来（绑定 MAC），比如 `192.168.1.50`，避免重启后 IP 变了。
2. **STRM 内网地址填这个局域网 IP**（不是 `127.0.0.1`），端口 `7860`。
3. **局域网内直接看** —— 家里的电视、其他手机、平板上的播放器（Emby / Jellyfin / VLC / Infuse 等），连 `http://手机局域网IP:7860/dav`（真实网盘媒体）或 `http://手机局域网IP:7860/strm-dav`（STRM 库）即可播放。
4. **外网也能看** —— 用内网穿透（如 **ddnsto** 等）把这个局域网地址映射到公网。在外面时，MediaForge 的 WebDAV 会自动把地址转成 **302 直链**，让播放器**直接连网盘源站拉流** —— 不经过你家里的手机中转、**不吃家庭上行带宽**，多人同时看也不卡在手机上。

> 💪 这正是 MediaForge 强大的 **302 直链**能力带来的：播放走网盘源站,你的手机只做一次轻量跳转。所以哪怕是一台旧手机,也扛得住外网点播。

> 📌 记得保持 [三项必做设置](#2-三项必做设置很重要不做会不正常) 里的**通知**和**电池无限制**，否则手机息屏后服务会被系统杀掉，外网就连不上了。

### 常见问题

- **后台一会儿就停？** 检查前面的 ②通知 和 ③电池无限制 是否都做了。
- **播放器连不上？** 确认端口是 `7860`、MediaForge 正在运行；本机自用填 `127.0.0.1`，当服务器给别的设备用则填**手机局域网 IP**。
- **外网连不上？** 确认内网穿透（ddnsto 等）已把手机的局域网 IP + 端口 `7860` 映射到公网，且手机保活设置都做了。

---

## English

MediaForge offers an Android APK that runs directly on your phone: the phone is both the MediaForge host and the player. New media in your cloud drives is auto-organized into a library, STRM files are generated to phone storage, and a local WebDAV player plays them.

### 1. Install

- Download the APK from [Releases](https://github.com/lipin113/mediaforge/releases) and install it.
- If prompted about "unknown sources" on first install, allow it as the system suggests.
- Opening the app shows the MediaForge admin UI; register / log in with email, then add cloud-drive accounts.

### 2. Three required settings (important — skipping these breaks things)

**① STRM LAN address: depends on how you use it**

There are two ways to use the Android build, with different LAN-address settings:

- **Watch only on this phone** → set the STRM LAN address to **`127.0.0.1`** (default port `7860`). MediaForge and the player are on the same phone; loopback is simplest.
- **Run it as a media server for other LAN / WAN devices** (recommended — see "Turn an old phone into a media server" below) → set the STRM LAN address to the **phone's LAN IP** (the WiFi-assigned address, e.g. `192.168.x.x`), **not `127.0.0.1`**, otherwise other devices can't connect.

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

> When running as a media server (below), replace `127.0.0.1` with the phone's LAN IP in these URLs.

### 4. Turn an old phone into a media server (LAN + WAN, no NAS, no cloud server)

A major MediaForge advantage: **a spare Android phone at home can be your private media server** — watchable on both LAN and WAN, with no NAS and no rented cloud server.

**Steps:**

1. **Give the phone a static LAN IP** — in your router, fix this phone's WiFi IP (bind by MAC), e.g. `192.168.1.50`, so it won't change on reboot.
2. **Set the STRM LAN address to that LAN IP** (not `127.0.0.1`), port `7860`.
3. **Watch on the LAN** — players on your TV, other phones, or tablets (Emby / Jellyfin / VLC / Infuse, etc.) connect to `http://PHONE_LAN_IP:7860/dav` (real cloud media) or `http://PHONE_LAN_IP:7860/strm-dav` (STRM library).
4. **Watch from outside too** — use a tunneling service (e.g. **ddnsto**) to map that LAN address to a public one. When you're away, MediaForge's WebDAV automatically rewrites links to **302 direct links**, so the player **streams straight from the cloud source** — not relayed through your home phone, **using no home upload bandwidth**. Many simultaneous streams won't bottleneck on the phone.

> 💪 This is exactly what MediaForge's powerful **302 direct-link** capability enables: playback goes to the cloud source, your phone only does one lightweight redirect — so even an old phone handles WAN streaming.

> 📌 Keep the **notification** and **unrestricted battery** settings from [section 2](#2-three-required-settings-important--skipping-these-breaks-things); otherwise the phone kills the service after the screen sleeps and WAN access drops.

### Troubleshooting

- **Stops in the background?** Check that ② notifications and ③ unrestricted battery are both set.
- **Player can't connect?** Make sure port is `7860` and MediaForge is running; for phone-only use fill `127.0.0.1`, for server use fill the **phone's LAN IP**.
- **WAN not reachable?** Make sure the tunnel (ddnsto, etc.) maps the phone's LAN IP + port `7860` to a public address, and the keep-alive settings are done.
