# 通知渠道 / Notifications

> 中文在前，English below.

---

## 中文

在 **「Emby 与通知」** 页内的「通知渠道」板块配置。支持 webhook、企业微信、钉钉、飞书、Telegram 和 Server 酱。

### 添加渠道

1. 点 `新建渠道`，选 `类型`（webhook / wecom / dingtalk / feishu / telegram / serverchan）。
2. 填 `名称`、`Endpoint`（webhook URL 或 Server 酱地址）、`Secret`（按渠道填签名密钥 / SendKey / Bot Token）。
3. `启用状态` 选启用。
4. 点 `测试通知` 验证，再 `保存通知渠道`。

> `Secret` 留空表示保留已保存值；编辑时不回显 Secret。

### 触发事件（勾选要通知的阶段）

- `捕获到变更`：监听到新增 / 删除 / 重命名等文件变化。
- `扫描已开始`
- `扫描已完成`（默认勾选）
- `部分失败`（默认勾选）
- `扫描异常`（默认勾选）
- `挂载成功` / `卸载成功`

### 通知模板

`通知模板` 留空则用默认模板；需要自定义可填。

---

## English

Configure under the "Notifications" panel inside the **"Emby & Notifications"** page. Supports webhook, WeCom, DingTalk, Feishu, Telegram, and ServerChan.

### Add a channel

1. Click `New channel`, pick a `Type` (webhook / wecom / dingtalk / feishu / telegram / serverchan).
2. Fill `Name`, `Endpoint` (webhook URL or ServerChan address), `Secret` (signing key / SendKey / Bot Token per channel).
3. Set `Status` to enabled.
4. Click `Test notification`, then `Save channel`.

> A blank `Secret` keeps the saved value; the Secret is not echoed back when editing.

### Trigger events (check the stages to notify)

- `Change captured`: a file was added / deleted / renamed.
- `Scan started`
- `Scan completed` (default on)
- `Partial failure` (default on)
- `Scan error` (default on)
- `Mount succeeded` / `Unmount succeeded`

### Notification template

Leave `Template` blank for the default, or fill in a custom one.