# ChatGPT
## 安装方法
微软商店搜索ChatGPT直接下载即可


## 重要目录（本体、用户目录、设置指定目录、创建目录）
`C:\Program Files\WindowsApps\OpenAI.Codex_26.1218.6710.0_x64__2p2nqsd0c76g0`
**ChatGPT软件本体**

`C:\Program Files\WindowsApps\OpenAI.CodexPrimaryRuntime.v26-1221-1159-0_26.1221.1159.0_x64__3k8sg7r9htsxt`
**Python、Node.js 等运行环境**

`C:\Users\Kazusa\.codex`
**配置、会话、插件、命令行工具**

`C:\Users\Kazusa\.cache\codex-runtimes`
**运行环境缓存**

`C:\Users\Kazusa\Documents\Codex`
**codex工作文件及生成成果**


## 环境变量（PATH、手动创建）
\


## 重要变更
1.在 PowerShell 中执行 `Set-ExecutionPolicy RemoteSigned -Scope CurrentUser`，随后执行 `if (!(Test-Path $PROFILE)) { New-Item -ItemType File -Path $PROFILE -Force }` 创建启动配置文件，执行 `notepad $PROFILE` 打开文件，在末尾添加 `function codex { $app = Get-AppxPackage OpenAI.Codex; & "$($app.InstallLocation)\app\resources\codex.exe" --no-daemon @args }`，保存后执行 `. $PROFILE` 重新加载配置，并通过 `codex --version` 验证，使 PowerShell 能够直接使用 `codex` 命令调用 ChatGPT 内置 CLI，动态适配软件更新后的安装路径，跳过共享后台服务，无需额外安装独立版 Codex CLI 或修改 PATH 环境变量。

2.在 PowerShell 中执行 `notepad "$env:USERPROFILE\.codex\config.toml"`，在文件顶部添加 `model_provider = "openai_http"`，在文件末尾依次分行添加 `[model_providers.openai_http]`、`name = "OpenAI HTTP"`、`wire_api = "responses"`、`requires_openai_auth = true`、`supports_websockets = false`，保存后完全退出并重新启动 ChatGPT 客户端，使 Codex 模型请求直接使用 HTTPS/SSE，跳过 WebSocket 连接及其失败后的五次重试，同时沿用原有 ChatGPT 账号认证。

















