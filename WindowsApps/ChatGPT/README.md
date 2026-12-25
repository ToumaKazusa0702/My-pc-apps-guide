# ChatGPT
## 安装方法
微软商店搜索ChatGPT直接下载即可


## 重要目录（本体、用户目录、设置指定目录、创建目录）
C:\Program Files\WindowsApps\OpenAI.Codex_26.1218.6710.0_x64__2p2nqsd0c76g0
**ChatGPT软件本体**

C:\Program Files\WindowsApps\OpenAI.CodexPrimaryRuntime.v26-1221-1159-0_26.1221.1159.0_x64__3k8sg7r9htsxt
**Python、Node.js 等运行环境**

C:\Users\Kazusa\.codex
**配置、会话、插件、命令行工具**

C:\Users\Kazusa\.cache\codex-runtimes
**运行环境缓存**


## 环境变量（PATH、手动创建）
\


## 重要变更
1.在 PowerShell 中执行 `notepad $PROFILE`，在启动配置文件中添加 `function codex { $app = Get-AppxPackage OpenAI.Codex; & "$($app.InstallLocation)\app\resources\codex.exe" --no-daemon @args }`，保存后执行 `. $PROFILE` 使配置生效。此后可直接输入 `codex` 调用 ChatGPT 内置 CLI，动态获取安装路径，通过 `--no-daemon` 跳过共享后台服务，并使用 `@args` 传递命令参数，无需独立安装 Codex CLI 或修改 PATH。

















