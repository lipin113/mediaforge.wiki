# 常见问题 / FAQ

> 中文在前，English below.

---

## 中文

**Q：新增的影视多久会自动入库？**
A：MediaForge 基于网盘原生变更日志实时监听，新片落地后很快就会被识别、重命名并触发 Emby。不需要你手动扫描。

**Q：为什么我的媒体没有自动处理？**
A：先确认三点：① 授权在有效期内（后台服务才会运行）；② 该网盘账号已登录且能浏览目录；③ 自动重命名已开启并填了 TMDB API Key。

**Q：STRM 播放为什么内外网表现不一样？**
A：这是设计如此。内网走本地代理稳定读取；外网自动改写成 302 直链跳源站播放、不吃服务器带宽。同一批 STRM 不用为内外网分别生成。

**Q：换了播放器 / 换了设备，STRM 要重新生成吗？**
A：不用。STRM 不写死地址，任何支持 WebDAV 的播放器连上 `strm-dav` 就能播，内外网自动切换。

**Q：Emby 识别错了 / 没刮到怎么办？**
A：MediaForge 先按 TMDB 规范重命名再交给 Emby，命中率较高。若个别识别不对，检查该片重命名结果是否规范；也可在 Emby 里手动纠正该条目。

**Q：Emby 也在 Docker 里，删挂载重挂后 Emby 看不到内容？**
A：媒体服务器容器的媒体目录需要开启挂载传播（`:rslave`），详见 [安装部署](Installation)。

**Q：NAS 报 `not a shared mount`？**
A：该宿主机目录不支持挂载传播。把 `FSM_MEDIA_HOST_PATH` 换到支持传播的目录，或在宿主机为该目录开启 shared propagation。见 [安装部署](Installation)。

**Q：忘了改默认管理员密码？**
A：首次启动后请立即在控制台修改管理员密码，别用默认口令。

---

## English

**Q: How soon is new content imported automatically?**
A: MediaForge watches each drive's native change log in real time. New content is detected, renamed, and handed to Emby shortly after it lands — no manual scanning needed.

**Q: Why wasn't my media processed automatically?**
A: Check three things: (1) your authorization is valid (the background service only runs while it is); (2) the drive account is logged in and can browse directories; (3) auto-rename is enabled and a TMDB API Key is set.

**Q: Why does STRM playback behave differently on LAN vs WAN?**
A: By design. LAN is served stably via the local proxy; WAN is rewritten to a 302 direct link that plays from the source, using no server bandwidth. The same STRM files serve both — no separate generation.

**Q: Do I need to regenerate STRM after switching player or device?**
A: No. STRM does not hard-code a URL. Any WebDAV-capable player can play by connecting to `strm-dav`, with automatic LAN/WAN switching.

**Q: Emby matched the wrong title / didn't scrape it?**
A: MediaForge renames to TMDB-compliant names before handing off to Emby, so match rates are high. If one item is off, check whether its renamed result is well-formed; you can also fix that entry manually in Emby.

**Q: Emby also runs in Docker and shows nothing after remounting?**
A: The media-server container's media volume needs mount propagation (`:rslave`). See [Installation](Installation).

**Q: NAS reports `not a shared mount`?**
A: That host directory doesn't support mount propagation. Move `FSM_MEDIA_HOST_PATH` to a directory that does, or enable shared propagation for it on the host. See [Installation](Installation).

**Q: Forgot to change the default admin password?**
A: Change the admin password in the console right after first launch — don't keep the default.
