# 字幕下载 / Subtitles

> 中文在前，English below.

---

## 中文

在 **「字幕下载」** 板块配置。它独立监听视频，调用字幕 API，把字幕保存到视频同目录。

### 基本配置

1. 开 `启用字幕下载`。
2. `下载模式`：`增量监听`（自动）或 `手动下载`。
3. `字幕语言`（默认 `zh-CN, zh, Chinese`）、`字幕扩展名`（默认 `srt, ass, ssa, vtt`）。
4. 需要时勾 `覆盖已有字幕`。
5. 点 `保存字幕配置`。手动下载可点 `按路径下载字幕`，运行中可点 `停止任务`。

### 字幕来源（五大源聚合）

在「字幕来源列表」里按需新增来源，命中率更高：

- `ASSRT`、`字幕库（Zimuku）`、`SubHD`、`OpenSubtitles`、`通用 API`。
- 每个来源的 API 字段（Endpoint / Key 等）新增后按提示填写。

### 监听 / 下载路径

- 本地：填 `本地挂载路径`（每行一个），用于监听或手动下载。
- **网盘远端下载（免挂载）**：从文件浏览选网盘目录或视频，直接扫远端搜字幕，不需要本地挂载；点 `开始远端下载`。

### 进阶

- 折叠「AI 辅助搜索」：开 `启用小米 MiMo 辅助提取字幕搜索词`，帮助提高搜索命中。
- `无字幕结果重试小时`（默认 168）：一段时间后对没搜到字幕的重试。

---

## English

Configure under the **"Subtitles"** section. It watches videos independently, calls subtitle APIs, and saves subtitles next to the video.

### Basic setup

1. Turn on `Enable subtitle download`.
2. `Mode`: `Incremental watch` (automatic) or `Manual`.
3. `Subtitle languages` (default `zh-CN, zh, Chinese`), `Subtitle extensions` (default `srt, ass, ssa, vtt`).
4. Optionally check `Overwrite existing subtitles`.
5. Click `Save subtitle settings`. For manual runs use `Download subtitles by path`; use `Stop task` while running.

### Subtitle sources (five aggregated)

Add sources as needed in the "Subtitle sources" list for a higher hit rate:

- `ASSRT`, `Zimuku`, `SubHD`, `OpenSubtitles`, `Generic API`.
- Fill each source's API fields (endpoint / key, etc.) after adding.

### Watch / download paths

- Local: enter `Local mount paths` (one per line) for watching or manual download.
- **Remote download (no mount)**: pick a drive folder or video in the file browser and search subtitles directly on the remote — no local mount needed; click `Start remote download`.

### Advanced

- "AI-assisted search" panel: enable Xiaomi MiMo to extract better search terms.
- `Retry hours when no subtitle found` (default 168): retries items with no result after a while.