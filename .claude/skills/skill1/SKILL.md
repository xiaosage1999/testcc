---
name: git-up
description: git 上传操作
---

# 本地 Git 操作协议
由于当前环境未关联官方 GitHub App，请严格执行以下逻辑：
1. **禁止使用** `github` 命名空间的任何 MCP 工具。
2. **强制使用** `shell_execute` 工具来运行 `git` 或 `gh` 命令。
3. **流程**：
   - 检查本地仓库状态：`git status`
   - 添加文件：`git add .`
   - 提交改动：`git commit -m "$ARGUMENTS"`
   - 推送代码：`git push origin main`
4. 如果遇到权限错误，请提醒我运行 `gh auth login`。