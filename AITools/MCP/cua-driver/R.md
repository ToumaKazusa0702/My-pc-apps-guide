# Cua-driver
## Directories
[Install] `D:\AITools\MCP\cua-driver`

[UserData] `C:\Users\Kazusa\.cua-driver`

## Environment Variables
[User] `PATH`： `D:\AITools\MCP\cua-driver`

## 变动
1.运行 `agy mcp add cua-driver "D:\AITools\MCP\cua-driver\cua-driver.exe" mcp`，将 `cua-driver.exe`（来自 `trycua/cua`）注册为反重力全局 MCP 服务，自动写入 `%USERPROFILE%\.gemini\config\mcp_config.json`。

2.在 PowerShell 中执行 `codex mcp add cua-driver -- "D:\AITools\MCP\cua-driver\cua-driver.exe" mcp`，将本地 CUA Driver 注册为 Codex 的 MCP 服务，随后重启 Codex 桌面端使配置生效，使 Codex 能够通过 MCP 协议调用 CUA Driver 提供的屏幕识别、鼠标控制、键盘输入及桌面自动化操作能力，无需手动编辑 `config.toml` 配置文件或修改 PATH 环境变量。
