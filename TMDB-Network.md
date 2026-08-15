# TMDB 网络配置 / TMDB Network

> 中文在前，English below.

---

## 中文

刮削依赖 TMDB，官方域名在部分网络下不稳。MediaForge 提供两类应对手段，可单用或并用。

### 一、TMDB 直连优选（「TMDB 网络」板块）

只作用于 TMDB 官方 API 与图片域名，不改变网盘 / AI / 字幕 / Emby / 通知等其他请求。它保留官方 HTTPS 地址、Host、TLS 校验，只把连接目标切到测速通过的公网 IP。

1. `直连优选`：选 `启用`。
2. `自动重新优选（分钟）`：默认 30（范围 5–1440）。
3. `DNS 解析服务器`：每行一个，支持 `system` 或 DNS IP，如 `223.5.5.5` / `119.29.29.29` / `1.1.1.1` / `8.8.8.8`。
4. 点 `保存设置`，再点 `立即解析并测速`；在「TMDB 节点状态」看结果。
5. 关闭后立即恢复系统 DNS。

### 二、反代 / 代理（在各功能板块内）

反代地址和代理服务器**不在「TMDB 网络」页**，而是在用到 TMDB 的功能板块里各自配置：

- [自动重命名](Auto-Rename) 板块：`TMDB 反代地址（仅 TMDB API）`、`TMDB 代理服务器`。
- [NFO 生成](NFO-and-Douban) 板块：同样有 TMDB 反代 / 代理字段。

要点：
- 反代地址**需带 `/3` 版本段**，如 `https://你的域名/3`。
- 代理服务器注意：容器内 `127.0.0.1` 指容器自身，**要填宿主机局域网 IP**。

---

## English

Scraping relies on TMDB, whose official domains can be unstable on some networks. MediaForge offers two approaches, usable alone or together.

### 1. TMDB direct-connect optimization ("TMDB Network" section)

Affects only TMDB official API and image domains — not drives / AI / subtitles / Emby / notifications. It keeps the official HTTPS URL, Host, and TLS checks, switching only the connection target to a speed-tested public IP.

1. `Direct-connect optimization`: set to `Enabled`.
2. `Auto re-optimize (minutes)`: default 30 (range 5–1440).
3. `DNS resolvers`: one per line, `system` or a DNS IP, e.g. `223.5.5.5` / `1.1.1.1` / `8.8.8.8`.
4. Click `Save`, then `Resolve & speed-test now`; check "TMDB node status".
5. Turning it off restores system DNS immediately.

### 2. Reverse-proxy / proxy (inside feature sections)

The reverse-proxy URL and proxy server are **not on the "TMDB Network" page**; they are configured within each feature that uses TMDB:

- [Auto-Rename](Auto-Rename) section: `TMDB reverse-proxy URL (TMDB API only)`, `TMDB proxy server`.
- [NFO Generation](NFO-and-Douban) section: the same TMDB reverse-proxy / proxy fields.

Notes:
- The reverse-proxy URL **must include the `/3` version segment**, e.g. `https://your.domain/3`.
- For the proxy, `127.0.0.1` inside the container means the container itself — **use the host LAN IP**.