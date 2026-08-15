# 特性详解 / Features

> 中文在前，English below。本页讲清 MediaForge 与众不同的地方。

---

## 中文

### 🌐 真正通用，不绑单一平台

MediaForge 生成的媒体库是**真正通用**的，不绑定任何单一播放平台。

- 生成的 STRM 是**全播放器通用**格式，通过内置的 `strm-dav`（标准 WebDAV）对外提供。
- 任何支持 WebDAV 的播放器 / 媒体服务器都能直接接：**Emby / Jellyfin / Plex / Infuse / VLC** 以及各类客户端。
- 不锁定单一生态：你今天用 Emby，明天换 Jellyfin 或 Plex，同一批 STRM 不用重做。
- Emby 只是 MediaForge 支持的其中一个客户端，不是唯一选项。

### 👥 同厂商多账号，独立入库、精准不串号

你可以同时接入**同一网盘平台的多个账号**（比如两个甚至多个 115 网盘账号），每个账号的影片都会**独立生成各自的 STRM 文件**。

- **精准路由不串号**：播放时 MediaForge 通过网盘方分配的**稳定用户身份**精确识别每个 STRM 属于哪个账号，直连回对应账号取流，绝不会出现"点开 A 账号的片子却去请求 B 账号"。匹配不到宁可失败也不乱切账号。
- **重登自愈**：某个账号重新登录、换设备或重新扫码接入后，只要还是同一个真实网盘账号，原有 STRM 依然有效，**无需重新生成**。
- 💡 小提示：给多个同类账号分别设置**不同的别名**，生成的 STRM 目录会清晰区分、互不覆盖。

### 📦 多家网盘原生接入，全部走官方原生接口

MediaForge 深度对接主流网盘，**每家都用官方原生接口**，而不是简单挂个 WebDAV 套壳：

- 已接入：**115、阿里云盘、阿里 TV、百度网盘、夸克、夸克 TV、123、天翼云盘、移动云盘、光鸭**，以及 **OpenList 聚合接入**和**标准 WebDAV**。
- 原生接口带来更完整的能力：目录浏览、上传、改名、删除、直链播放全支持；命名整理用得上的原生批量改名、原生变更日志也都在。
- 通过 OpenList 还可接入更多网盘（取决于你自己的 OpenList 实例）。

### 🔑 多种登录方式，怎么方便怎么来

每家盘都提供最省心的登录方式，不强求单一路径：

- **115**：扫码 / Cookie / 开放平台三选一
- **天翼、移动云盘**：账号密码登录
- **光鸭**：设备码登录
- **阿里**：可扫 TV 码

### ⚡ 跨网盘秒传，文件搬家不下载不上传

在不同网盘之间转存文件时，MediaForge 用文件校验值直接在目标网盘"秒传"生成，**无需先下载再上传**，命中即几乎瞬间完成、不占本地流量和空间。

当前已支持的秒传方向：

- **115 ⇄ 阿里云盘**（相互秒传）
- **百度网盘 → 123云盘 / 光鸭云盘**
- **天翼云盘 → 123云盘 / 光鸭云盘**
- **123云盘 → 光鸭云盘**

> 后续将持续支持更多网盘之间的秒传。

### ⚡ 事件驱动、实时增量

MediaForge 直接对接每个网盘的**原生变更日志**（native change log），网盘里新增、改名、移动了哪个文件，就实时收到那一条事件、只处理那一个文件。

- **不做定时全盘扫描**：不用每隔几分钟把整个网盘目录树重爬一遍，既快又省资源，也不会把网盘 API 打爆。
- **实时**：新片一落地就开始处理，不用等下一个扫描周期。
- **增量、免打扰**：只动新增/变化的那部分，已整理好的内容不会被反复折腾。

### 🎬 STRM 一次生成、全平台通用、内外网自动切换

MediaForge 生成的 STRM **不写死播放地址**。配合内置的 `strm-dav`（STRM 专用 WebDAV），在播放那一刻**动态实时转换**：

- **内网访问** → 走本地代理读取，稳定，不受源站直链有效期影响。
- **外网访问** → 自动改写为 `mode=302` 直链，跳源站播放，**不吃服务器带宽**。

同一批 STRM，换设备、换播放器、内外网切换，都**无需重新生成**。任何支持 WebDAV 的播放器（Emby / Jellyfin / Plex / Infuse / VLC 等）连上 `strm-dav` 即可直接播放。

### 🔀 两套 302 直链通路：Emby 302 与 WebDAV 302

“302 直链”是指播放时不经过 MediaForge 中转流量，而是返回一个 302 跳转，让播放器**直接连网盘源站**拉流。这样服务器只做一次轻量跳转，**不吃带宽、不做中转**，多人同时播也不卡在服务器上。

MediaForge 针对两种完全不同的播放通路，各提供一套 302 机制。两者互不干扰，可只用一套，也可同时用。

#### 一、Emby 302（挂载库播放通路，入口端口 `:17860`）

面向**用挂载库刮削入库**的 Emby 用户。Emby 扫的是挂载到本地的真实目录，播放时 MediaForge 在 `:17860` 这个 Emby 反代入口拦截，按 Emby 内部文件路径自动匹配到对应网盘，对支持直链的网盘返回 302 跳源站。

- **怎么用**：Emby 客户端把服务器地址指向 `宿主机IP:17860`（而不是 Emby 原生端口），播放即自动走 302。
- **怎么配**：在「Emby 自动 302」板块填 4 项即可 —— ① Emby 局域网地址（同机填 `127.0.0.1` 最稳）② Emby API Key ③ Emby 路径到挂载路径的映射 ④ 确认 Emby 用的就是这些挂载目录。
- **优点**：推荐模式，零手工规则，MediaForge 自动完成路径匹配和直链跳转。

#### 二、WebDAV 302（STRM 播放通路，`strm-dav`）

面向**用 STRM 库**的所有播放器（Emby / Jellyfin / Plex / Infuse / VLC 等）。STRM 文件里写的是 MediaForge 的 STRM 专用 WebDAV 地址（`strm-dav`），播放器读取时由 MediaForge 实时解析：

- **内网播放** → 走本地代理稳定读取，不受网盘直链有效期影响。
- **外网播放** → 通过 STRM 专用 WebDAV（`7860/strm-dav`，注意不是飞牛系统 5888 那个 WebDAV）实时把地址转换成外网 302 直链，直连源站播放。
- **迁移友好**：磁盘里的 STRM 固定写内网地址，换 NAS / 换内外网只改配置里的“内网/外网 7860 地址”，**STRM 无需重新生成**。

#### 两套怎么选

- 想让 Emby 像扫本地盘一样刮削挂载库 → 用 **Emby 302**。
- 想省本地空间、且要全平台播放器通吃、内外网自由切换 → 用 **WebDAV 302 + STRM**。
- 两套可同时启用，各走各的通路，互不影响。

### 🏷️ 智能命名引擎：先规范命名、再刮削

MediaForge 在把内容交给播放器之前，先把命名整理到位——**总是"重命名之后"才触发刮削**。它不只是套个 TMDB 模板，而是一套能对付各种非标准命名的智能引擎：

- **TMDB 规范化**：电影、电视剧、季/集自动识别。
- **非标准命名处理**：简写季号、画质中间层、发布组噪声等复杂目录都能理清。
- **绝对集号跨季映射**：把连续编号的集数（如 E57）正确映射到 TMDB 的季/集。
- **特典 / 花絮 / OVA 自动归位**：预告、PV、CM、花絮等自动归到特别季（S00），不污染正片。
- **广告伪装文件自动清理**：伪装成视频的小体积广告文件自动识别删除。
- **自定义名称映射规则**：内置识别不准时，你可以按剧名 / 季 / 特典 / 集四类自定义映射，命中即生效。
- **AI 辅助识别（可选）**：疑难命名可交给 AI 辅助判断，支持 DeepSeek / OpenAI / Google，还可开第二个 AI 同时辅助。

命名先到位，刮削的**命中率更高**，少出"识别错 / 刮不到"。

### 🎭 豆瓣中文元数据 + 配套 Emby 插件显示豆瓣评分

除了 STRM，MediaForge 还能**生成带豆瓣评分和简介的 NFO 中文元数据**，和 STRM 放在同一目录——这对国内用户是实打实的加分项：

- NFO 里写入**豆瓣评分、中文简介**等信息，中文展示更地道。
- 配合 MediaForge 提供的**配套 Emby 插件**，可在 Emby 界面直接**显示豆瓣评分**，不再只有 TMDB/IMDb 评分。
- 与 STRM 配套一并落地，是否生成可在「NFO 生成」里开关，按需使用。
- 任何能读 NFO 的播放器都能用到这些中文元数据；豆瓣评分展示则由配套 Emby 插件提供。

### 📥 自动字幕下载，聚合五大字幕源

新媒体入库时自动匹配、下载中文字幕，保存到视频同目录：

- 聚合 **射手、字幕库（Zimuku）、ASSRT、OpenSubtitles、SubHD** 五大字幕源，比单一来源命中率更高。
- 自动按视频路径匹配，无需你手动搜字幕。

### 🔐 端到端加密云同步，换设备免重扫码

网盘账号配置可**端到端加密（E2EE）同步**到你的多台设备：

- 换设备 / 换平台登录后，网盘账号立即可用，**免重新扫码**。
- 加密密钥由你的登录自动派生，**服务器只存密文、永远无法解密你的凭证**——隐私真正掌握在自己手里。
- 登录采用零知识密码校验 + 邮箱验证码，换设备 / 重新登录都要验证码，防盗号。
- 一个账号最多绑定 3 台设备，不区分平台，多端通用。

### 🌏 TMDB 直连优选，刮削不卡在网络

刮削依赖 TMDB，但官方域名在部分网络环境下不稳。MediaForge 内置应对：

- **自动测速优选** TMDB 官方可直连的域名节点，挑最快的用。
- 也支持填 **TMDB 反代地址**或走**代理出网**，绕开网络对 TMDB 的限制。
- 只影响 TMDB 请求，不干扰其他网络访问。

### 💻 全平台运行

同一套逻辑跨平台运行，不挑环境：

- **Windows / macOS / Linux** 桌面端
- **安卓**
- **群晖等 NAS / Docker**

无论主力设备是 PC、手机还是 NAS，都能跑同一套 MediaForge。

---

## English

This page explains what sets MediaForge apart.

### 🌐 Truly universal, not tied to one platform

The media library MediaForge produces is **genuinely universal** and not tied to any single playback platform.

- The generated STRM is a **player-agnostic** format, served via the built-in `strm-dav` (standard WebDAV).
- Any WebDAV-capable player / media server can connect directly: **Emby / Jellyfin / Plex / Infuse / VLC** and various clients.
- No single-ecosystem lock-in: use Emby today, switch to Jellyfin or Plex tomorrow — the same STRM files need no rework.
- Emby is just one of the clients MediaForge supports, not the only option.

### 👥 Multiple accounts of the same provider — independent, no mix-ups

You can connect **multiple accounts of the same cloud platform** (e.g. two or more 115 accounts), and each account's media gets its **own STRM files** generated independently.

- **Precise routing, no mix-ups**: at playback, MediaForge identifies which account each STRM belongs to via the **stable user identity** assigned by the cloud provider, and streams straight from the correct account. It never plays "account A's file but requests account B". If it can't match, it fails rather than silently switching accounts.
- **Self-healing on re-login**: after an account re-logs in, switches device, or re-scans a QR, existing STRM files stay valid as long as it's the same real cloud account — **no regeneration needed**.
- 💡 Tip: give each same-provider account a **distinct alias** so the generated STRM directories stay cleanly separated and never overwrite each other.

### 📦 Native integration with many cloud drives, all via official APIs

MediaForge integrates deeply with mainstream cloud drives, **each via its official native API** rather than a thin WebDAV wrapper:

- Integrated: **115, Aliyun, Aliyun TV, Baidu, Quark, Quark TV, 123, Tianyi, China Mobile, Guangyapan**, plus **OpenList aggregation** and **standard WebDAV**.
- Native APIs mean fuller capabilities: browse, upload, rename, delete, and direct-link playback — plus native batch-rename and native change logs used by the organizer.
- Through OpenList you can reach even more drives (depending on your own OpenList instance).

### 🔑 Multiple login methods, whichever is easiest

Each drive offers the most convenient login, without forcing a single path:

- **115**: QR / Cookie / Open Platform
- **Tianyi, China Mobile**: username + password
- **Guangyapan**: device code
- **Aliyun**: scan a TV code

### ⚡ Cross-drive instant transfer — move files without download/upload

When transferring files between drives, MediaForge uses the file checksum to "instant-transfer" directly into the target drive, **without downloading then re-uploading** — on a hash hit it completes almost instantly, using no local bandwidth or space.

Currently supported directions:

- **115 ⇄ Aliyun** (mutual)
- **Baidu → 123 / Guangyapan**
- **Tianyi → 123 / Guangyapan**
- **123 → Guangyapan**

> More cross-drive instant-transfer routes are coming.

### ⚡ Event-driven, real-time incremental

MediaForge hooks directly into each drive's **native change log**. When a file is added, renamed, or moved in the drive, it receives exactly that event in real time and processes only that one file.

- **No scheduled full-library scans**: it never re-crawls the whole directory tree every few minutes — faster, lighter on resources, and it won't hammer the drive's API.
- **Real-time**: new content is processed the moment it lands, no waiting for the next scan cycle.
- **Incremental & unobtrusive**: only the new/changed part is touched; already-organized content is left alone.

### 🎬 STRM generated once, universal, auto LAN/WAN switching

The STRM files MediaForge generates **do not hard-code a playback URL**. Together with the built-in `strm-dav` (a WebDAV endpoint dedicated to STRM), the link is **resolved dynamically at playback time**:

- **LAN access** → served through the local proxy: stable, unaffected by source direct-link expiry.
- **WAN access** → automatically rewritten to a `mode=302` direct link that plays from the source, **using no server bandwidth**.

The same STRM files need **no regeneration** when you switch device, player, or between LAN and WAN. Any WebDAV-capable player (Emby / Jellyfin / Plex / Infuse / VLC, etc.) can play them by connecting to `strm-dav`.

### 🔀 Two 302 direct-link paths: Emby 302 and WebDAV 302

A "302 direct link" means that at playback, traffic does not flow through MediaForge; instead a 302 redirect sends the player straight to the cloud drive's source to stream. The server only does one lightweight redirect — **no bandwidth cost, no relaying** — so many simultaneous streams don't bottleneck on the server.

MediaForge provides one 302 mechanism for each of two entirely different playback paths. They are independent; use one or both.

#### 1. Emby 302 (mount-library path, entry port `:17860`)

For Emby users who scrape via the **mount library**. Emby scans the real mounted directory; at playback, MediaForge intercepts at the `:17860` Emby reverse-proxy entry, matches the drive by Emby's internal file path, and 302-redirects to the source for drives that support direct links.

- **How to use**: point the Emby client's server address to `HOST_IP:17860` (instead of Emby's native port); playback then uses 302 automatically.
- **How to configure**: fill 4 fields in the "Emby Auto 302" panel — (1) Emby LAN address (`127.0.0.1` is most stable when co-located) (2) Emby API Key (3) Emby-path-to-mount-path mapping (4) confirm Emby uses those mount dirs.
- **Upside**: the recommended mode, zero manual rules; MediaForge handles path matching and redirects automatically.

#### 2. WebDAV 302 (STRM path, `strm-dav`)

For all players using the **STRM library** (Emby / Jellyfin / Plex / Infuse / VLC, etc.). The STRM file points to MediaForge's STRM-dedicated WebDAV (`strm-dav`), resolved in real time when a player reads it:

- **LAN playback** → served via local proxy, stable regardless of direct-link expiry.
- **WAN playback** → the STRM-dedicated WebDAV (`7860/strm-dav`, not the fnOS 5888 WebDAV) rewrites the address to a WAN 302 direct link in real time, streaming straight from the source.
- **Migration-friendly**: the STRM on disk always stores the LAN address; when changing NAS or LAN/WAN, only edit the "LAN/WAN 7860 address" in settings — **no STRM regeneration**.

#### Which to choose

- Want Emby to scrape the mount library like a local disk → use **Emby 302**.
- Want to save local space, work across all players, and switch LAN/WAN freely → use **WebDAV 302 + STRM**.
- Both can run at once, each on its own track, without interfering.

### 🏷️ Smart naming engine: normalize first, then scrape

Before handing content to a player, MediaForge gets the naming right — **scraping is always triggered only after renaming**. It is more than a TMDB template; it is a smart engine built for messy, non-standard names:

- **TMDB normalization**: automatic movie / TV / season-episode detection.
- **Non-standard naming**: abbreviated season numbers, quality-tier intermediate folders, release-group noise, and more.
- **Absolute-episode cross-season mapping**: maps continuous episode numbers (e.g. E57) to the correct TMDB season/episode.
- **Specials / extras / OVA auto-placement**: trailers, PV, CM, extras go into the special season (S00), keeping the main show clean.
- **Auto-cleanup of ad files disguised as video**: small junk files masquerading as videos are detected and removed.
- **Custom naming rules**: when built-in detection is off, define your own mappings by title / season / special / episode — applied on match.
- **AI-assisted recognition (optional)**: tricky names can be handed to AI (DeepSeek / OpenAI / Google), with an optional second AI assisting in parallel.

With correct names first, the **match rate is higher** — fewer "wrong match / not found" outcomes.

### 🎭 Douban Chinese metadata + companion Emby plugin for Douban ratings

Beyond STRM, MediaForge can **generate NFO metadata carrying Douban ratings and plot summaries**, placed in the same directory as the STRM — a real plus for users in China:

- The NFO includes the **Douban rating and Chinese plot summary** for more native Chinese display.
- With MediaForge's **companion Emby plugin**, the **Douban rating shows right in the Emby UI** — no longer only TMDB/IMDb scores.
- Generated alongside STRM as a set; toggle it under "NFO Generation" and use as needed.
- Any NFO-capable player can use this Chinese metadata; the Douban rating display is provided by the companion Emby plugin.

### 📥 Automatic subtitle download, five sources aggregated

New media automatically matches and downloads Chinese subtitles into the same directory as the video:

- Aggregates five sources — **Shooter, Zimuku, ASSRT, OpenSubtitles, SubHD** — for a higher hit rate than any single source.
- Matched by video path automatically; no manual subtitle searching.

### 🔐 End-to-end encrypted sync, no re-scanning on new devices

Cloud-drive account settings can be **end-to-end encrypted (E2EE) and synced** across your devices:

- After logging in on a new device or platform, your drive accounts are ready immediately — **no re-scanning QR codes**.
- The encryption key is derived from your login; **the server only stores ciphertext and can never decrypt your credentials** — your privacy stays truly yours.
- Login uses zero-knowledge password verification plus an email code; a new device or re-login always requires the code, guarding against account theft.
- One account binds up to 3 devices, platform-agnostic, usable everywhere.

### 🌏 TMDB direct-connect optimization, so scraping isn't blocked by the network

Scraping relies on TMDB, whose official domains can be unstable on some networks. MediaForge handles this built-in:

- **Automatic speed-testing** to pick the fastest directly reachable TMDB official domain.
- Also supports a **TMDB reverse-proxy URL** or routing through a **proxy** to bypass network restrictions on TMDB.
- Affects TMDB requests only; other network access is untouched.

### 💻 Runs on every platform

The same logic runs across platforms, whatever your environment:

- **Windows / macOS / Linux** desktop
- **Android**
- **Synology & other NAS / Docker**

Whether your main device is a PC, a phone, or a NAS, it runs the same MediaForge.
