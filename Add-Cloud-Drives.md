# 添加网盘账号 / Add Cloud Drives

> 中文在前，English below.

---

## 中文

在左侧 **「网盘驱动」** 板块的「接入或编辑账号」面板里添加网盘。

### 通用步骤

1. 选 `驱动`（网盘类型）。
2. 填 `账号别名`（如 `115-1` / `家庭影音`）。
3. 按该网盘的登录方式登录（见下）。
4. 点 `测试连接` 确认可用，再点 `保存账号`。
5. 保存后在「已接入驱动账号」列表里可 `打开文件浏览` 浏览目录。

### 各网盘登录方式

- **115**：`Cookie 登录` / `扫码登录` / `开放平台登录` 三选一。
  - 扫码：点 `生成 115 扫码` → 手机 115 App 扫 → `完成扫码登录`。
  - Cookie：粘贴 UID/CID/SEID/KID Cookie。
- **阿里云盘**：`扫码登录` / `Refresh Token 导入` / `Access Token 导入`。可绑定网页版变更日志做原生增量同步（第二次扫码）。
- **阿里云盘 TV**：只用扫码登录。
- **夸克**：`扫码登录` / `网页登录 Cookie`。注意：普通夸克只用于容量、目录和本地代理读取，**不提供 302；需要 302 播放请用夸克 TV 驱动**。
- **夸克 TV**：扫码登录，提供 302。
- **天翼云盘**：`扫码` / `账号密码` / `Cookie 导入` / `Access Token 导入`。可选个人云 / 家庭云。
- **光鸭**：设备码登录，点 `生成光鸭登录码` → 按提示确认 → `完成登录`。支持 Refresh Token 自动续期。
- **移动云盘**：扫码 / 账号密码 / Authorization 导入。
- **百度网盘**：扫码 / 网页 Cookie / BDUSS。
- **123**：账号密码 / 网页登录授权 / 开放平台。
- **OpenList**：作为聚合层接入，可点 `填入 OpenList 示例` 参考。
- **标准 WebDAV**：填 WebDAV 地址、账号密码接入。

> 常见可选参数：`根目录`、`目录分页大小`、`每秒最大查询次数`（限速保护）、`直链有效期秒数`、`API 代理 / 数据代理`。一般保持默认即可。

---

## English

Add drives under the **"Cloud Drives"** section, in the "Add or edit account" panel.

### General steps

1. Pick a `Driver` (drive type).
2. Enter an `Account alias` (e.g. `115-1` / `Home Media`).
3. Log in with that drive's method (below).
4. Click `Test connection`, then `Save account`.
5. After saving, use `Open file browser` in the "Connected accounts" list to browse.

### Login method per drive

- **115**: `Cookie` / `QR` / `Open Platform`.
  - QR: click `Generate 115 QR` → scan with the 115 app → `Finish QR login`.
  - Cookie: paste the UID/CID/SEID/KID cookie.
- **Aliyun**: `QR` / `Refresh Token import` / `Access Token import`. Can bind the web change log for native incremental sync (a second scan).
- **Aliyun TV**: QR login only.
- **Quark**: `QR` / `Web Cookie`. Note: plain Quark is for capacity, browsing, and local-proxy reads only — **it does not provide 302; use the Quark TV driver for 302 playback**.
- **Quark TV**: QR login, provides 302.
- **Tianyi**: `QR` / `password` / `Cookie import` / `Access Token import`. Personal or family cloud.
- **Guangyapan**: device-code login — click `Generate login code` → confirm → `Finish login`. Supports Refresh Token auto-renewal.
- **China Mobile**: QR / password / Authorization import.
- **Baidu**: QR / web Cookie / BDUSS.
- **123**: password / web auth / Open Platform.
- **OpenList**: connect as an aggregation layer; click `Fill OpenList example` for reference.
- **Standard WebDAV**: connect with a WebDAV URL + username/password.

> Common optional params: `Root path`, `Page size`, `Max queries per second` (rate-limit guard), `Direct-link TTL`, `API / data proxy`. Defaults are usually fine.