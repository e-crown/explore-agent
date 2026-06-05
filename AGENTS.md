# AGENTS.md

## 项目概览

`explore-agent` 当前是一个占位仓库，仅包含 `README.md`（标题为 `# explore-agent`）。没有应用源码、依赖清单、Docker 配置、测试或 lint 脚本。

远程 `cursor/*` 分支仅含探针/标记文件（如 `M0.txt`、`bc_probe.txt`、`artifacts/red-circle.png`），没有可运行的服务。

## Cursor Cloud specific instructions

### 服务

| 服务 | 是否必需 | 说明 |
|------|----------|------|
| （无） | — | 本仓库未定义任何应用服务 |

### 常用命令

本仓库没有 `package.json`、`Makefile`、`docker-compose.yml` 等标准项目文件，因此没有 `npm run dev`、`make test` 或 `docker compose up` 等命令。

在需要验证 Cloud Agent 环境本身时，可使用：

```bash
git status
cat README.md
node -v
python3 --version
```

### 注意事项

- **无依赖安装步骤**：VM 启动更新脚本为空操作（`true`），因为仓库没有依赖清单。
- **无 lint / test / build**：没有可执行的自动化检查；向仓库添加真实应用代码后，应在此节补充对应命令。
- **GitHub MCP**：若需通过 MCP 操作 GitHub API，请在 Cursor IDE 中完成 Github MCP 认证。
