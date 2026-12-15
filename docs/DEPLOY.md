# 架构知图 · 发布与维护

纯 HTML/CSS/JavaScript，无构建依赖，无 CDN。双击 index.html 即可本地使用。

## GitHub Pages

将 docs 目录和 .github/workflows/pages.yml 提交至仓库 main 分支。
进入仓库 Settings → Pages → Build and deployment，Source 选择 GitHub Actions。
在 Actions 中运行 Publish knowledge atlas，或推送 docs 修改触发发布。
成功后的地址：https://louneyzjq-ctrl.github.io/ruankao/

也可以不使用 Actions 工作流：Source 选择 Deploy from a branch，分支 main，目录 /docs，保存即可。
以上两种发布方式选一种。配置方式参考：https://docs.github.com/en/pages/getting-started-with-github-pages/configuring-a-publishing-source-for-your-github-pages-site

## 内容维护

修改 data.js 中的知识域、主题、说明和关键概念。app.js 自动计算节点数量并绘制导图。
内容按本仓库知识地图整理，覆盖系统架构设计师复习主线；并非官方大纲逐项映射或考试频率统计。
掌握状态保存在浏览器 localStorage，不跨设备同步。清理浏览器数据会清除状态。
发布目录仅包含知识导图，避免将其他本地资料一并发布。
