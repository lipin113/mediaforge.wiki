# Emby 配置 / Emby Setup

> 中文在前，English below.

---

## 中文

在「Emby 与通知」页里配置 Emby 连接和媒体库映射，MediaForge 就能在整理完成后自动通知 Emby 扫描对应库。

### 1. 连接 Emby

- 填入 Emby 地址（Base URL）和 API Key。
- 点「测试 Emby」确认连通，再「保存 Emby 配置」。

### 2. 媒体库映射

一条映射对应一个 Emby 媒体库路径前缀。**挂载网盘库和 STRM 库都按 Emby 里实际看到的路径填写。**

- 媒体库名称：与 Emby 里的库对应。
- 挂载或监听路径前缀：Emby 实际看到的该库根路径。STRM 库填 STRM 库在 Emby 里的路径（如 `/strm`）。
- 「强制全量扫描」：一般不用勾，MediaForge 默认走精准增量扫描，只扫变化的目标，更快更省。

> 若额外启用了把网盘挂载给 Emby 直扫，再加一条对应挂载目录的映射即可。

> 其他播放器的 WebDAV 播放不走这里的映射（映射只用于通知 Emby 扫描）。

### 3. 通知阶段

可勾选哪些阶段发通知：

- 扫描已完成：扫描和刮削整体结束时通知。
- 扫描异常：Emby 接口失败、超时或流程异常终止时通知。
- 卸载成功：目录被主动卸载/删除挂载时通知。

### 4. Manual scan

When needed, click "Trigger scan manually" to make Emby scan immediately — handy for verifying the setup or catching up.

---

## English

Configure the Emby connection and library mappings on the "Emby & Notifications" page, and MediaForge will notify Emby to scan the right library once organizing finishes.

### 1. Connect Emby

- Enter the Emby Base URL and API Key.
- Click "Test Emby" to verify connectivity, then "Save Emby settings".

### 2. Library mappings

Each mapping corresponds to one Emby media library path prefix. **Fill in the path exactly as Emby sees it.**

- Library name: matches the library in Emby.
- Mount or watch path prefix: the root path Emby actually sees for that library. For the STRM library, use its path in Emby (e.g. `/strm`).
- "Force full scan": usually leave off — MediaForge uses precise incremental scanning by default, touching only changed targets, which is faster and lighter.

> If you additionally enable mounting a drive for Emby to scan directly, just add one more mapping for that mount directory.

> WebDAV playback from other players does not use these mappings (they are only for notifying Emby to scan).

### 3. Notification stages

Choose which stages send a notification:

- Scan completed: when scanning and scraping finish overall.
- Scan error: when an Emby API call fails, times out, or the flow ends abnormally.
- Unmount succeeded: when a directory is actively unmounted / a mount is removed.

### 4. Manual scan

When needed, click "Trigger scan manually" to make Emby scan immediately — handy for verifying the setup or catching up.
