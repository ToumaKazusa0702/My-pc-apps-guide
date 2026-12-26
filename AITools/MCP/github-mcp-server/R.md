# Github-mcp-server
## Directories
[Install] `D:\AITools\MCP\github-mcp-server`

## Environment Variables
[User] `PATH`：`D:\AITools\MCP\github-mcp-server\`

## 变动
1.PowerShell 中依次执行 `agy mcp add github "D:\AITools\MCP\github-mcp-server\github-mcp-server.exe" stdio` 和 `codex mcp add github -- "D:\AITools\MCP\github-mcp-server\github-mcp-server.exe" stdio`，分别将本地 `github-mcp-server.exe` 以 `github` 名称和 `stdio` 启动参数自动写入反重力全局配置 `%USERPROFILE%\.gemini\config\mcp_config.json` 与 Codex 配置 `%USERPROFILE%\.codex\config.toml`，完成后重启反重力客户端，使它使用单文件程序直接接入 GitHub MCP 服务，首次调用时通过浏览器 OAuth 授权即可操作仓库、代码、Issue 与 PR，无需额外部署 Docker 或手动配置 Token。随后借助ccswitch配置到codex。
