# 先哲 RAG · 微信内 H5


单文件即可部署的搜索页，支持在微信中直接打开并搜索；可粘贴 YAML 扩展数据。


## 在线地址（GitHub Pages）
启用 Pages 后：`https://cml3366.github.io/wechat/`


## 快速部署
1. 把 `index.html` 与 `logo.svg` 放到仓库根目录，Commit。
2. 打开仓库 **Settings → Pages**：
- Source 选 **Deploy from a branch**
- Branch 选 **main**，Folder 选 **/(root)**
3. 数十秒后，用上方地址访问。


## 使用说明
- 直接搜索，或点击“导入数据”粘贴多段 `---` 分隔的 YAML。
- 点“保存到本地”会把索引保存在浏览器 LocalStorage。
- 右上角“GitHub”链接回到本仓库。


> 如果微信里显示“源代码”，说明打开的是文件预览页而不是 Pages 站点。请分享 `https://cml3366.github.io/wechat/`。