# Gemini Desktop 代理交接

先读 `HANDOFF.md`。那份是到 2026-12-17 为止的完整记录，含路径、偏移、失败日志和下一步。

目标：Gemini Desktop 1.27.4 走本机 Clash 混合端口，不打开 TUN，不打开 Windows 系统代理。代理地址从开始菜单快捷方式的 `--proxy-server=` 读，不要写死 `127.0.0.1:7777`。

已经做成的：窗口流量（Electron / Chromium）和原生换 token 都会走快捷方式里的代理。`patch_gemini_proxy.py` 会在 `gemini_native.node` 里拦住「把 `CURLOPT_NOPROXY` 设成 `*`」的那次调用。命令行有 `--proxy-server=` 时，先给这个 curl handle 设上该代理（scheme 保留），再把 `*` 换成 `localhost,127.0.0.1`。2026-12-17 15:43:58 UTC 换 token 返回 HTTP 200，用户确认登录成功。

重新打补丁：先退出 Gemini，再运行 `python patch_gemini_proxy.py`。`--check` 只看不写。不要用备份覆盖当前文件。

不要做：

- 不要打开 Clash TUN，不要把 `ProxyEnable` 设为 1。
- 不要把 `HTTP_PROXY` / `HTTPS_PROXY` 写成用户或系统环境变量。进程级变量可以留在现有快捷方式里，但 Chromium 和这条原生登录路径都不会因此走代理。
- 不要改 ChatGPT 快捷方式，不要重建桌面 Gemini 快捷方式，不要改登录自启动，除非用户明确要求。
- 不要用备份覆盖当前文件，除非要整体回滚。`*.bak-before-proxy` 是改之前的原件。
- 更新会换掉 `app-1.27.4`，两处补丁都会丢。
