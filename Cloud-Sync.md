# 云同步（端到端加密）/ Cloud Sync (E2EE)

> 中文在前，English below.

---

## 中文

在 **「授权激活」** 页内的「云同步（端到端加密）」板块。它**只同步网盘账号凭证**，换设备登录后即用、免重扫码。

### 特点

- 加密密钥由你的登录**自动派生，无需单独设置口令 / 恢复密钥**。
- 服务器只存密文、**无法解密**你的凭证（真正的端到端加密）。
- 只同步网盘账号；其余设置（Emby / 通知 / 重命名 / 字幕 / NFO）为**纯本地，不上云**。

### 使用

- 登录 / 激活时、以及授权到期自动刷新时，会自动同步一次。
- `上传本机账号`：把本机网盘账号加密上传到云端。
- `从云端拉取账号`：把云端账号写回本机（按账号 ID 合并，保留本地专有凭证）。

### 换设备流程

1. 在新设备用**同一邮箱账号**登录（需邮箱验证码）。
2. 点 `从云端拉取账号`，网盘账号即刻可用，无需重新扫码。

---

## English

Under the "Cloud Sync (E2EE)" panel inside the **"License Activation"** page. It **syncs only cloud-drive credentials**, so a new device is ready after login without re-scanning QR codes.

### Highlights

- The encryption key is **derived automatically from your login — no separate passphrase / recovery key needed**.
- The server stores only ciphertext and **cannot decrypt** your credentials (true end-to-end encryption).
- Only drive accounts sync; everything else (Emby / notifications / rename / subtitles / NFO) is **local only, never uploaded**.

### Usage

- Syncs automatically on login/activation and on auto-refresh when the license renews.
- `Upload local accounts`: encrypt and upload this machine's drive accounts to the cloud.
- `Pull accounts from cloud`: write cloud accounts back locally (merged by account ID, keeping local-only credentials).

### Switching devices

1. Log in on the new device with the **same email account** (email code required).
2. Click `Pull accounts from cloud` — drive accounts are ready immediately, no re-scanning.