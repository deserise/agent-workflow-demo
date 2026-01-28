---
description: 部署演示项目到 Cloudflare Pages
---

这个 Workflow 演示如何将当前项目部署到 Cloudflare Pages。

1. **检查当前目录内容**
   确认我们要部署的文件都在这里。
   运行命令: `ls`

2. **安装 Wrangler (如果需要)**
   // turbo
   确保我们有最新的 Cloudflare 部署工具。
   运行命令: `npm install -D wrangler`

3. **执行部署**
   这将把当前文件夹的内容推送到 Cloudflare。
   注意：首次运行可能需要你通过浏览器登录 Cloudflare。
   运行命令: `npx wrangler pages deploy . --project-name agent-workflow-demo`
