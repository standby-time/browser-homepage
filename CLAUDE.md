# browser-homepage

极简浏览器主页，单文件 `index.html`（HTML+CSS+JS 内联），部署到 GitHub Pages 供 Edge 主页使用。

## 约定

- 零框架、零 CDN、零构建，图标用 emoji
- 链接数据在 `index.html` 的 `LINKS` 数组中增删
- 深色模式由 `prefers-color-scheme` 自动切换，不提供手动开关
- 搜索在新标签页打开，搜索引擎选择记在 localStorage
- 目录非 git 仓库：上传 GitHub 使用网页版操作，不用命令行
