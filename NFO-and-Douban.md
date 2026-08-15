# NFO 与豆瓣元数据 / NFO & Douban Metadata

> 中文在前，English below.

---

## 中文

在 **「NFO 生成」** 板块配置。NFO 写到 STRM 输出目录，和 STRM 文件同名同路径，供播放器读取中文元数据（含豆瓣评分和简介）。

### 基本配置

1. 开 `启用重命名完成后的 NFO 自动生成`（只接重命名后的规范路径，不会从原始文件名直接写 NFO）。
2. 展开「元数据设置」：
   - `NFO 输出目录`：默认和 STRM 输出目录一致，如 `/vol1/1000/strm`。
   - `TMDB 语言`（默认 `zh-CN`）、`分级地区`（默认 `CN`，可选 CN/US/HK/TW/JP）。
   - `TMDB API Key`、`TMDB 反代地址 / 代理`（同 [自动重命名](Auto-Rename) 的 TMDB 网络说明）。
3. 点 `保存实时配置`。

### 豆瓣元数据

在「元数据设置」里填豆瓣相关字段，NFO 就会带上豆瓣评分和中文简介：

- `豆瓣 Base URL`（占位提示为 `https://movie.douban.com`）、`豆瓣 API Key`、`豆瓣辅助 Endpoint`（可留空）。
- `豆瓣 Cookie`：用于搜索豆瓣条目并读取评分；可另填 `备用豆瓣 Cookie 池`（一行一个）。
- `豆瓣随机最小/最大间隔毫秒`（默认 2000/5000，大库建议保持，避免请求过快）。
- 可选「AI 辅助豆瓣匹配」：开 `启用 AI 辅助识别豆瓣中文名和别名`，帮助把外文名匹配到豆瓣中文条目（如 Virgin River → 维琴河）。

### 在 Emby 里显示豆瓣评分（配套插件）

NFO 里已写入豆瓣评分。要在 **Emby 界面直接显示豆瓣评分**，需安装 MediaForge 配套的 Emby 插件。

> 📌 插件安装与配置方法：待补充。（插件在 Emby 端单独安装，不在本项目 Web 界面里配置。）

任何能读 NFO 的播放器都能用到 NFO 里的中文标题、简介等；豆瓣评分的界面展示由配套 Emby 插件提供。

---

## English

Configure under the **"NFO Generation"** section. NFO files are written to the STRM output directory, matching the STRM file's name and path, so players can read Chinese metadata (including Douban rating and plot).

### Basic setup

1. Turn on `Auto-generate NFO after renaming` (only for renamed, normalized paths — never from raw filenames).
2. Expand "Metadata settings":
   - `NFO output directory`: defaults to the same as the STRM output directory, e.g. `/vol1/1000/strm`.
   - `TMDB language` (default `zh-CN`), `Rating region` (default `CN`; CN/US/HK/TW/JP).
   - `TMDB API Key`, `TMDB reverse-proxy / proxy` (same as the TMDB network notes in [Auto-Rename](Auto-Rename)).
3. Click `Save real-time settings`.

### Douban metadata

Fill the Douban fields under "Metadata settings" so the NFO carries the Douban rating and Chinese plot:

- `Douban Base URL` (placeholder shows `https://movie.douban.com`), `Douban API Key`, `Douban helper endpoint` (optional).
- `Douban Cookie`: used to search Douban entries and read ratings; you may add a `backup Douban cookie pool` (one per line).
- `Douban random min/max interval (ms)` (default 2000/5000; keep for large libraries to avoid rate limits).
- Optional "AI-assisted Douban matching": enable to match foreign titles to Douban Chinese entries (e.g. Virgin River → 维琴河).

### Showing Douban ratings in Emby (companion plugin)

The Douban rating is already written into the NFO. To **display the Douban rating directly in the Emby UI**, install MediaForge's companion Emby plugin.

> 📌 Plugin install & configuration: to be added. (The plugin is installed separately on the Emby side, not configured in this project's Web UI.)

Any NFO-capable player can use the Chinese title, plot, etc. from the NFO; the in-UI Douban rating display is provided by the companion Emby plugin.