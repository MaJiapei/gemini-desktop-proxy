# Gemini Desktop 走快捷方式代理

日期：2026-12-17。用户用中文，回复用中文。Shell 已是 PowerShell 7，命令不要再套一层 `pwsh.exe`。

用户要的结果：Gemini Desktop 使用现有 Clash Verge 混合代理，不打开 TUN，不打开 Windows 系统代理。代理字符串以开始菜单快捷方式的 `--proxy-server=` 为准，不要在二进制里写死地址。今天快捷方式传入的是 `--proxy-server=http://127.0.0.1:7777`。这只是今天的值。

## 现在停在哪

窗口路径可用。欢迎页能打开，子进程会连到快捷方式里的代理端口。

原生登录在 2026-12-17 15:15:18 UTC 换 token，15:15:24 仍是 curl 28。那一次主进程命令行里已经有 `--proxy-server=http://127.0.0.1:7777`。原因：没有系统代理时，`curl_api` 把 `CURLOPT_NOPROXY` 设成字面量 `*`，然后直接去设 URL，根本不会调用 `CURLOPT_PROXY`。上一版钩子挂在 `CURLOPT_PROXY` 上，这条路径走不到。

现在的钩子改挂在那次 `CURLOPT_NOPROXY = "*"` 上。命令行有 `--proxy-server=` 时，先 `curl_easy_setopt(handle, CURLOPT_PROXY, 该字符串)`，再把 `*` 换成文件里已有的 `localhost,127.0.0.1`。没有这个开关时不改。副本上三种命令行都测过。安装目录里的 `gemini_native.node` 现在是这个哈希：`BE96E468591B96AD63C535D61B7E448E917C003E8D3A9125BD2A6258703AA864`。

2026-12-17 15:43:58 UTC 换 token 已经走通。授权码交换后 0.84 秒收到 HTTP 200，接着刷新 access token 也是 200。`HandleAuthStatus` 为 `status=OK, has_token=1`，活动账号设成 `user1`，`startNewOAuth callback 0`。用户确认登录成功。没有新的 curl 28。

系统代理仍是关的（`ProxyEnable = 0`，`ProxyServer` 空）。TUN 没开。没有把 `HTTP_PROXY` 写进用户或系统环境变量。备份没被覆盖。

这次进程是用 WMI 按开始菜单快捷方式拉起来的，主进程命令行带 `--proxy-server=`。开机自启动仍然没有这个参数，那条路径不会走代理。

## 约束

- 不要打开 Clash TUN（`enable_tun_mode: false`，`tun.enable: false`）。
- 不要打开 Windows 系统代理。
- 不要持久化 `HTTP_PROXY` / `HTTPS_PROXY` / `ALL_PROXY`。快捷方式里的进程级环境变量可以留着。Chromium 不看它们。libcurl 在包装层把 `CURLOPT_PROXY` 设成空指针后也不再看它们。
- 不要改开始菜单 ChatGPT 快捷方式。
- 不要重建 `%USERPROFILE%\Desktop\Gemini.lnk`。用户要求删掉的。
- 不要改开机自启动，除非用户再要求。自启动走 `GeminiAppLauncher.exe`，没有 `--proxy-server`。那个启动窗口会直连，原生登录也不会改用代理。
- 不要为了 `.node` 去改 `app.asar` 的文件哈希或 `Gemini.exe` 的 ELECTRONASAR。LoadLibrary 不查 unpacked 哈希。
- 不要把 cave 写到文件外面，不要改 `.node` 文件大小（7,405,208）。
- 不要用 `*.bak-before-proxy` 覆盖当前文件，除非整体回滚。
- Gemini 正在运行时不要写 `gemini_native.node`。文件会被锁住。
- 更新会替换整个 `app-*` 目录，两处补丁一起丢。

## 重新打补丁

脚本：仓库里的 `patch_gemini_proxy.py`。

Python 3.12，需要 capstone。没有 pefile、keystone、nasm。

先退出 Gemini 和 GeminiAppLauncher，再在仓库目录运行：

```
python patch_gemini_proxy.py
```

- `--check` 只报告，不写。
- `--skip-asar` 只处理 node。窗口补丁已经在时，完整运行也不会改 asar 和 exe。
- `--node 副本路径` 打一份副本。路径以 `.bak-before-proxy` 结尾会拒绝。
- `--test` 会 LoadLibrary 那份文件，把跳回 libcurl 的那条 jmp 改成 `mov rax, r9; ret`，只在内存里改。测三种命令行：快捷方式那种 `http://...` 加 bypass、`socks5://...`、以及没有开关。不要对正在使用的安装文件做 `--test`。

脚本按特征找，不把 `127.0.0.1:7777` 写进二进制。找不到唯一的 `CURLOPT_NOPROXY` 且参数是字面量 `*` 的调用，或包装函数前 0x80 字节里没有 `mov edx, r8d; mov r8, r9`，就停下来。`--test` 会把 `curl_easy_setopt` 的入口改成记录参数并返回 0，只在内存里改。

幂等。已经打过的文件再跑，字节不变。2026-12-17 从原件和从旧的 `CURLOPT_PROXY` 钩子各打一份，SHA256 都是 `BE96E468591B96AD63C535D61B7E448E917C003E8D3A9125BD2A6258703AA864`。

## 环境

- Clash Verge Rev / verge-mihomo。配置目录：`%APPDATA%\io.github.clash-verge-rev.clash-verge-rev\`。
- mixed-port 7777，`mode: global`，`tun.enable: false`。`verge.yaml`：`enable_tun_mode: false`，`enable_system_proxy: false`，`verge_mixed_port: 7777`。
- 本机直连 Google 会超时。这次 `curl.exe --proxy http://127.0.0.1:7777 https://www.google.com/generate_204` 约 0.31 秒返回 204。
- 直连 `http://127.0.0.1:7777` 得到 400 是混合端口的正常现象。

## 程序和快捷方式

- Gemini Desktop 1.27.4，Electron 45.6.1。真 exe：`%LOCALAPPDATA%\Google\Gemini\app-1.27.4\Gemini.exe`。启动器 stub：`%LOCALAPPDATA%\Google\Gemini\Gemini.exe`，没改，会把 argv 转交。父 stub 自己退出码 2 是正常的。
- 原生 addon：`...\app-1.27.4\resources\app.asar.unpacked\src\gemini_native.node`。
- 备份（改前原件）：同目录的 `app.asar.bak-before-proxy`、`Gemini.exe.bak-before-proxy`、`gemini_native.node.bak-before-proxy`。原件 node 的 SHA256 是 `1C7BFE20715FB80D21D98E7006075F4E909208D25949431C1189083F9231428C`。
- 日志：`%LOCALAPPDATA%\Google\Gemini\logs\gemini.log`。
- 开始菜单快捷方式：`%APPDATA%\Microsoft\Windows\Start Menu\Programs\Gemini.lnk`。Target 是 PowerShell 7，参数里 Start-Process 启动器，并带上 `--proxy-server=` 和 `--proxy-bypass-list=localhost;127.0.0.1;<local>`。不要改它。
- 工具的 Shell 跑在一个会在命令结束时杀掉子进程的作业里。`CREATE_BREAKAWAY_FROM_JOB` 返回 5。用 WMI `Win32_Process.Create` 跑快捷方式的命令行，进程可以留下来。不要给 Gemini 重定向 stdout/stderr，否则会打出大量 EPIPE。看版本目录里的 `Gemini.exe`，不要把启动器 stub 的退出当成主进程退出。

## 窗口补丁

`app.asar` 里 `src/main.js` 的黑名单原来拒绝 `--proxy-server`。唯一那处 ASCII 已改成 `proxy-servex`，长度不变。exe 的 ELECTRONASAR 已对上。header hash `8e6d15958d6747347102538ca3b364628ae365909f69a1b394e1675d404bb954`。`--proxy-bypass-list` 本来就不在黑名单里。进程环境变量里的 `HTTP_PROXY` Chromium 不看。

## 为什么 WinHTTP 那版不够

包装层会读 IE 代理，系统代理关着时结果是空。空字符串让 `CURLOPT_PROXY` 的 `r9` 变成 NULL，libcurl 因此也不再用环境变量。进程里已经有 `HTTP_PROXY=http://127.0.0.1:7777` 时，换 token 仍然 curl 28。

上一版把三处 `WinHttpGetIEProxyConfigForCurrentUser` 改成 cave，VirtualSize 提到 `0x4BE800`，cave 已经映射。副本测试能返回 `127.0.0.1:7777`。活进程在 “Exchanging authorization code” 期间仍然向 Google IPv6 `2001:4860::` 发 SYN，浏览器进程没有连 7777。所以填 IE 代理字符串没有进到这次 curl。

这三处调用现在已经改回原来的 `FF 15` IAT。系统代理关着，真实 WinHTTP 返回空代理。

## 现在的原生钩子

`.text` VA 0x1000，VirtualSize 0x4BE800，RawPtr 0x400，RawSize 0x4BE800，属性 0x60000020（可读可执行，不可写）。文件偏移 = RVA - 0xC00。`.rdata` 的差是 0x1400，不要拿 `.text` 的差去找字符串。

`curl_easy_setopt` 包装在 RVA 0x3E2B0。入口后不久是 `44 89 C2 4D 89 C8`（`mov edx, r8d; mov r8, r9`），然后 call 0x65560。调用约定：`rcx` 是 C++ 对象，`rdx` 是 easy handle，`r8d` 是选项，`r9` 是值。

没有系统代理时，`[r13+0x128]` 为空，代码跳到 RVA 0x3C79C。那里 `lea r9` 指向字面量 `*`（RVA 0x4C7D2C），`mov r8d, 0x27C1`（`CURLOPT_NOPROXY`），call 0x3E2B0，然后 jmp 去设 `CURLOPT_URL`。`*` 表示所有主机都不走代理。`CURLOPT_PROXY` 那次调用在 RVA 0x3C5E3，这条路径跳过它。URL 设成功后回到 RVA 0x3B7A9，再 call 0x90250，返回值就是后面被记成 curl 28 的那个码。

钩子打在 `*` 那次调用上。文件偏移 0x3BBD4，RVA 0x3C7D4。`E8` 改去 `.text` 尾部的 cave。原来的 `CURLOPT_PROXY` 调用保持指向 0x3E2B0。

cave：文件 0x4BEA99，RVA 0x4BF699，共 359 字节。stub 357 字节。`r8d` 不是 `0x27C1`、`r9` 为空、或前两个字节不是 `*\0`，就跳回 0x3E2B0。否则按下面的状态处理。命中之后跳到 `malloc_h` 里的一小段，因为这段 cave 放不下再 call 一次 `curl_easy_setopt`。

`malloc_h` VA 0x722000，原来 VirtualSize 0x2C4，RawSize 0x400，属性可执行。文件 0x6F42C4 起原来是 `0xCC`，没有函数覆盖。VirtualSize 提到 0x400 之后这 56 字节才映射进来。它做的事：把 easy handle 交给 0x65560，选项 `0x2714`，字符串是缓存的代理；再把 `r9` 指到已有字面量 `localhost,127.0.0.1`（RVA 0x55C8C8）；然后跳回 cave 里那条去 0x3E2B0 的 jmp。栈进出配平。

缓存不在 cave 里，因为 `.text` 不可写。`.data` VA 0x6A6000，VirtualSize 0x3F32C，结束于 0x6E532C。同一页里 0x6E5340 起的空白可写。第 0 字节是状态（0 未扫描，1 使用后面的字符串，2 不改这次调用），后面最多 95 个 ASCII 加 NUL。

扫描：从 PEB 读命令行（`gs:[0x60]`，ProcessParameters 在 `+0x20`，CommandLine 的 Length 在 `+0x70`，Buffer 在 `+0x78`）。找 UTF-16 `--proxy-server=`。值以引号开头就跳过一个。在空格、引号、Tab 或命令行结尾停下。scheme 保留。非 ASCII、空、或超过 95 个字符，状态设为 2。写完 NUL 之后才把状态设为 1。扫描路径保存并恢复 rsi。

和原件相比，差异是：校验和（文件 0xD0）、`.text` VirtualSize（文件 0x188）、`malloc_h` VirtualSize（文件 0x318）、`*` 那次调用的 rel32（文件 0x3BBD5 起 3 字节）、cave 357 字节、`malloc_h` 里 56 字节。`CURLOPT_PROXY` 的 `E8` 和三处 WinHTTP `FF 15` 保持原样。

副本测试（不执行真的 curl）：

- `--proxy-server=http://127.0.0.1:7777` 后面再跟 bypass：`curl_easy_setopt` 收到这个 URL，`r9` 变成 `localhost,127.0.0.1`。
- `--proxy-server=socks5://10.1.2.3:9050`：setopt 收到 socks5 URL。
- 没有这个开关：不调用 setopt，`r9` 仍是 `*`。
- 选项不是 `0x27C1`，或字符串不是 `*`：不扫描，也不调用 setopt。

## 已知的登录日志

都在 `gemini.log`，时间是 UTC。钩子装上之前：

- 13:46:45 换 token，13:46:51 curl 28。
- 13:48:17 换 token，13:48:23 curl 28。
- 13:49:32 换 token，13:49:38 curl 28。
- 13:51:57 换 token，13:52:03 curl 28。随后是 `startNewOAuth callback 4` 和 `oauth_failed`。
- 13:57、14:31、14:34 的启动只有 `startup_overlay`，没有新的 `StartNewOAuth`。

旧的 `CURLOPT_PROXY` 钩子装上之后：

- 14:34 启动只有欢迎页。
- 15:14:48 `StartNewOAuth`，15:15:18 换 token（授权码 947 字节），15:15:24 curl 28，`oauth_failed`，账号记录被删掉。主进程命令行有 `--proxy-server=`。浏览器子进程连着 7777，换 token 的 curl 没有。
- 15:27:26 又一次同样的 curl 28。

`NOPROXY=*` 钩子装上并重新启动之后：

- 15:43:40 加载 addon，`online=1`。
- 15:43:51 `StartNewOAuth`，15:43:58 换 token，15:43:58.908 HTTP 200，刷新令牌和 access token 都写入。`callback 0`。15:43:59.753 cookie 交换也是 200。

## 不要动

ChatGPT 桌面是 MSIX `OpenAI.Codex`。开始菜单 `ChatGPT（代理）.lnk` 已经能用。用户没有要求改。
