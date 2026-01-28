---
description: 上传项目到 GitHub
---

此 Workflow 将项目初始化并上传到 GitHub。

1. **初始化 Git 本地仓库**
   如果尚未初始化，这将创建一个新的 Git 仓库。
   运行命令: `git init -b main`

2. **添加文件并提交**
   将所有文件添加到版本控制并创建初始提交。
   运行命令: `git add . && git commit -m "Initial commit"`

3. **创建 GitHub 仓库并推送**
   使用 GitHub CLI 创建新仓库并将代码推送到云端。
   我们将创建一个公开仓库 (public)。如果不希望公开，可改为 `--private`。
   运行命令: `gh repo create agent-workflow-demo --public --source=. --remote=origin --push`
