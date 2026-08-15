# MediaForge Wiki

> 中文在前，English below.

---

## 中文

**MediaForge** 是一套面向家庭影音的全自动媒体整理引擎。它把多个网盘统一接入，网盘里一有新影视落地，就自动按 TMDB 规范重命名、生成全播放器通用的 STRM，让**任意支持 WebDAV 的播放器/媒体服务器**都能直接播放刮削——全程无需你手动扫描或整理。

MediaForge 是**事件驱动**的：网盘里新增/改动了哪个文件，就只处理哪个，实时、增量、免打扰，不做定时全盘扫描。

### 为什么选 MediaForge（核心亮点）

- 🌐 **真正通用，不绑单一平台** —— 生成全播放器通用的 STRM，走标准 WebDAV，**Emby / Jellyfin / Plex / Infuse / VLC 等任意支持 WebDAV 的播放器都能直接用**，不挑播放器。
- 📦 **多家网盘原生接入** —— 115 / 阿里 / 阿里TV / 百度 / 夸克 / 夸克TV / 123 / 天翼 / 移动 / 光鸭 / OpenList / WebDAV，每家都走官方原生接口，非 WebDAV 套壳。
- ⚡ **事件驱动、实时增量** —— 基于网盘原生变更日志监听，新增哪个文件就只处理哪个，不做定时全盘扫描，快而省资源、不打扰。
- 🎬 **STRM 一次生成、全平台通用** —— 内网走本地代理、外网自动 302 直链，换设备/换播放器/内外网切换都无需重新生成，不占服务器带宽、不占本地空间。
- 🔀 **两套 302 直链通路** —— Emby 302（`:17860` 入口，Emby 播挂载库自动跳源站）+ WebDAV 302（`strm-dav`，任意播放器播 STRM 外网转直链），两条通路各走各的。
- 🏷️ **智能命名引擎** —— 不止 TMDB 规范化：跨季集号映射、特典/花絮归位、广告文件清理、自定义映射、AI 辅助识别，专治非标准命名。
- 🎭 **豆瓣中文元数据 + 评分** —— 可生成带豆瓣评分和中文简介的 NFO，配合配套 Emby 插件在界面直接显示豆瓣评分。
- 📥 **自动字幕下载** —— 聚合射手 / 字幕库 / ASSRT / OpenSubtitles / SubHD 五大字幕源自动匹配下载。
- 🔐 **端到端加密云同步** —— 网盘账号 E2EE 同步多设备，换设备免重扫码，服务器只存密文无法解密。
- 🌏 **TMDB 直连优选** —— 自动测速优选官方域名 + 反代/代理，绕开网络限制，刮削不卡。
- 👥 **同厂商多账号，独立不串号** —— 可同时接入同一平台的多个账号（如多个 115），各自独立生成 STRM，播放时凭稳定用户身份精准回到对应账号，绝不串号。
- 💻 **全平台运行** —— Windows / macOS / Linux / 安卓 / 群晖等 NAS / Docker，一套逻辑到处跑。

详见 [特性详解 Features](Features)。

### 入库方式

MediaForge 主打 **STRM 库模式**：为每个视频生成一个体积极小的 `.strm` 文件放到本地，Emby 扫这个 STRM 库，播放时动态转成网盘直链，不占服务器带宽、不占本地空间。见 [STRM 库模式](STRM-Library)。

> 也支持把网盘挂载成本地目录让 Emby 直扫（可选，按需开启）。

### 核心能力

- 多网盘原生接入（115 / 阿里 / 阿里TV / 百度 / 夸克 / 夸克TV / 123 / 天翼 / 移动 / 光鸭 / OpenList / WebDAV），走官方原生接口
- 多种登录方式（扫码 / Cookie / 开放平台 / 账密 / 设备码）
- 全播放器通用：标准 WebDAV，不绑单一媒体服务器
- 基于网盘原生变更日志的实时增量监听
- 智能命名引擎：TMDB 规范化 + 跨季集号映射 + 特典归位 + 广告清理 + 自定义映射 + AI 辅助
- 豆瓣中文元数据（评分+简介），配套 Emby 插件显示豆瓣评分
- 自动字幕下载，聚合五大字幕源
- STRM 一次生成、全平台通用，两套 302 直链通路（Emby 302 + WebDAV 302）内外网自动切换
- 端到端加密云同步，多设备共享、换设备免重扫码
- TMDB 直连优选（自动测速 + 反代/代理），绕开网络限制
- 全平台运行（Windows / macOS / Linux / 安卓 / NAS / Docker）
- Emby 等媒体服务器的自动扫描与到位通知

### 快速导航

**入门**
- [特性详解](Features) · [安装部署](Installation) · [快速上手](Quick-Start)

**配置指南**
- [登录与激活](Login-and-Activation) · [添加网盘账号](Add-Cloud-Drives) · [自动重命名](Auto-Rename)
- [STRM 库](STRM-Library) · [NFO 与豆瓣](NFO-and-Douban) · [Emby 配置](Emby-Setup)
- [字幕下载](Subtitles) · [云同步](Cloud-Sync) · [TMDB 网络](TMDB-Network) · [通知渠道](Notifications)

**参考 / 关于**
- [常见问题 FAQ](FAQ) · [联系与支持](Support) · [开源致谢](Credits) · [声明](Disclaimer)

---

## English

**MediaForge** is a fully automated media-organizing engine for home theaters. It connects multiple cloud drives into one place; the moment new video content lands in a drive, it is automatically renamed to a TMDB-compliant name and turned into universal STRM files that **any WebDAV-capable player or media server** can play and scrape directly — with no manual scanning or tidying on your part.

MediaForge is **event-driven**: it processes only the file that was added or changed, in real time and incrementally, without getting in your way — no scheduled full-library scans.

### Why MediaForge (key highlights)

- 🌐 **Truly universal, not tied to one platform** — generates player-agnostic STRM over standard WebDAV, so **Emby / Jellyfin / Plex / Infuse / VLC — any WebDAV-capable player works**.
- 📦 **Native integration with many drives** — 115 / Aliyun / Aliyun TV / Baidu / Quark / Quark TV / 123 / Tianyi / China Mobile / Guangyapan / OpenList / WebDAV, each via its official native API, not a WebDAV wrapper.
- ⚡ **Event-driven, real-time incremental** — watches each drive's native change log and processes only the newly added file. No scheduled full-library scans: fast, light on resources, unobtrusive.
- 🎬 **STRM generated once, universal everywhere** — local proxy on LAN, automatic 302 direct link on WAN; no regeneration when switching device, player, or LAN/WAN. Uses no server bandwidth and almost no local space.
- 🔀 **Two 302 direct-link paths** — Emby 302 (`:17860` entry, auto source-redirect when Emby plays the mount library) + WebDAV 302 (`strm-dav`, WAN direct-link when any player reads a STRM). Each on its own track.
- 🏷️ **Smart naming engine** — beyond TMDB normalization: cross-season episode mapping, specials/extras placement, ad-file cleanup, custom mappings, AI-assisted recognition — built for non-standard names.
- 🎭 **Douban Chinese metadata + ratings** — generate NFO with Douban rating and Chinese plot; with the companion Emby plugin, the Douban rating shows right in the UI.
- 📥 **Automatic subtitle download** — aggregates five sources (Shooter / Zimuku / ASSRT / OpenSubtitles / SubHD) to match and fetch subtitles.
- 🔐 **End-to-end encrypted sync** — E2EE sync of drive accounts across devices; no re-scan on new devices; the server stores only ciphertext it cannot decrypt.
- 🌏 **TMDB direct-connect optimization** — auto speed-test of official domains plus reverse-proxy/proxy to bypass network limits, so scraping isn't blocked.
- 👥 **Multiple accounts of one provider, no mix-ups** — connect several accounts of the same platform (e.g. multiple 115 accounts); each generates its own STRM, and playback routes precisely to the right account via its stable user identity.
- 💻 **Runs on every platform** — Windows / macOS / Linux / Android / Synology & other NAS / Docker, one codebase everywhere.

See [Features](Features) for details.

### How import works

MediaForge's main mode is the **STRM Library**: it generates a tiny `.strm` file per video on local disk, Emby scans this STRM library, and on playback the link is resolved to a live cloud direct link — using no server bandwidth and almost no local space. See [STRM Library](STRM-Library).

> Mounting a cloud drive as a local directory for Emby to scan directly is also supported (optional, enable as needed).

### Key features

- Native integration with many drives (115 / Aliyun / Aliyun TV / Baidu / Quark / Quark TV / 123 / Tianyi / China Mobile / Guangyapan / OpenList / WebDAV) via official APIs
- Multiple login methods (QR / Cookie / Open Platform / password / device code)
- Player-agnostic: standard WebDAV, not tied to a single media server
- Real-time incremental watching based on each drive's native change log
- Smart naming engine: TMDB normalization + cross-season episode mapping + specials placement + ad cleanup + custom mappings + AI assist
- Douban Chinese metadata (rating + plot); companion Emby plugin shows Douban ratings
- Automatic subtitle download aggregating five sources
- STRM generated once, universal across platforms; two 302 direct-link paths (Emby 302 + WebDAV 302) with LAN/WAN auto-switching
- End-to-end encrypted sync; multi-device sharing; no re-scan on new devices
- TMDB direct-connect optimization (auto speed-test + reverse-proxy/proxy) to bypass network limits
- Runs on every platform (Windows / macOS / Linux / Android / NAS / Docker)
- Automatic scanning and completion notifications for Emby and other media servers

### Navigation

**Getting Started**
- [Features](Features) · [Installation](Installation) · [Quick Start](Quick-Start)

**Configuration**
- [Login & Activation](Login-and-Activation) · [Add Cloud Drives](Add-Cloud-Drives) · [Auto-Rename](Auto-Rename)
- [STRM Library](STRM-Library) · [NFO & Douban](NFO-and-Douban) · [Emby Setup](Emby-Setup)
- [Subtitles](Subtitles) · [Cloud Sync](Cloud-Sync) · [TMDB Network](TMDB-Network) · [Notifications](Notifications)

**Reference / About**
- [FAQ](FAQ) · [Contact & Support](Support) · [Credits](Credits) · [Disclaimer](Disclaimer)
