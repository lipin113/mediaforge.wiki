# STRM 库模式 / STRM Library

> 中文在前，English below.

---

## 中文

STRM 库模式为每个视频生成一个体积极小的 `.strm` 文本文件，放到本地的 STRM 输出目录，让 Emby 扫这个"STRM 库"。播放时由内置的 `strm-dav` 动态转成网盘直链——**不占本地空间、不占服务器带宽**。

### 工作方式

1. 网盘新增视频 → 自动 TMDB 规范重命名。
2. MediaForge 在 STRM 输出目录生成对应的 `.strm`（可选同时生成带豆瓣评分和中文简介的 `.nfo`，详见 [特性详解](Features)）。
3. Emby 扫描 STRM 库，识别为影片/剧集。
4. 播放时 `strm-dav` 按内外网动态解析：
   - 内网 → 本地代理读取，稳定不受直链有效期影响。
   - 外网 → 自动改写 `mode=302` 直链，跳源站播放，不吃服务器带宽。

### 配置详解（「STRM 生成」板块）

1. 开 `启用实时精准生成`（开启后轮询「已保存实时监听范围」里的网盘路径自动生成，不依赖本地挂载）。
2. 展开「高级设置」，填这几个关键项：
   - `STRM 输出目录`：填你的 NAS 实际路径，如 `/vol1/1000/strm` 或 `/volume1/strm`。
   - `内网 7860 地址`：留空自动推导。迁移 NAS 时只改这里，STRM 无需重新生成。
   - `外网 7860 地址`：如 `https://你的7860域名:443`。磁盘里的 STRM 固定写内网地址，外网通过 strm-dav 读取时才实时转成外网 302。
   - `排除目录名`：默认 `Featurettes, Extras, Trailers, Sample, 花絮, 预告片, 样片`（季目录请保持标准 `Season 01`）。
   - 勾选项：`复制同名字幕` / `复制同名元数据和海报` / `覆盖已有 STRM`。
3. 点 `保存实时配置`。手动补扫可去文件浏览选目录后点 `生成已选择内容`。

> 若 STRM 库要给 Emby 扫，需在「Emby 与通知」加一条路径映射；其他播放器挂载 `7860/strm-dav` 直接读取，不需要这条映射。

### 优点

- 本地几乎零占用（每片一个文本文件）。
- 一次生成，换设备/换播放器/内外网切换都不用重生成。
- 外网播放走 302 直链，服务器不中转大流量。

### 优点

- 本地几乎零占用（每片一个文本文件）。
- 一次生成，换设备/换播放器/内外网切换都不用重生成。
- 外网播放走 302 直链，服务器不中转大流量。

---

## English

STRM Library mode generates a tiny `.strm` text file per video into your local STRM output directory, so Emby scans this "STRM library". At playback, the built-in `strm-dav` resolves it to a live cloud link — **no local space, no server bandwidth**.

### How it works

1. New video in the drive → automatic TMDB-compliant rename.
2. MediaForge generates the matching `.strm` in the STRM output directory (optionally a `.nfo` carrying the Douban rating and Chinese plot too — see [Features](Features)).
3. Emby scans the STRM library and identifies movies/episodes.
4. At playback, `strm-dav` resolves dynamically by network:
   - LAN → served via local proxy, stable regardless of direct-link expiry.
   - WAN → rewritten to a `mode=302` direct link that plays from the source, using no server bandwidth.

### Configuration detail ("STRM Generation" section)

1. Turn on `Enable real-time precise generation` (polls the saved watch paths and generates automatically, without depending on a local mount).
2. Expand "Advanced" and set the key fields:
   - `STRM output directory`: your actual NAS path, e.g. `/vol1/1000/strm` or `/volume1/strm`.
   - `LAN 7860 address`: leave blank to auto-derive. On NAS migration, change only this — no STRM regeneration.
   - `WAN 7860 address`: e.g. `https://your-7860-domain:443`. The STRM on disk always stores the LAN address; the WAN 302 is applied live when read through strm-dav.
   - `Excluded folder names`: defaults to `Featurettes, Extras, Trailers, Sample, ...` (keep season folders as standard `Season 01`).
   - Checkboxes: `Copy matching subtitles` / `Copy matching metadata & posters` / `Overwrite existing STRM`.
3. Click `Save real-time settings`. For a manual backfill, pick folders in the file browser then click `Generate selected`.

> If the STRM library is scanned by Emby, add a path mapping under "Emby & Notifications"; other players read it directly by mounting `7860/strm-dav` and need no such mapping.

### Benefits

- Almost zero local footprint (one text file per video).
- Generated once; no regeneration when switching device/player/LAN-WAN.
- WAN playback uses 302 direct links, so the server never relays heavy traffic.

### Benefits

- Almost zero local footprint (one text file per video).
- Generated once; no regeneration when switching device/player/LAN-WAN.
- WAN playback uses 302 direct links, so the server never relays heavy traffic.
