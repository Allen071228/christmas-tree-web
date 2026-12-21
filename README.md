# Christmas Tree · 粒子圣诞树惊喜网页

一个纯前端单文件页面：礼物盒开场 → 光线螺旋拉升 → 粒子自下而上聚拢成粉色圣诞树 → 螺旋灯带 → 树顶爱心 → 手写体英文与中文寄语淡入。

## 本地预览

直接用浏览器打开 `index.html` 即可，无需安装依赖、无需联网构建。

## 部署到 GitHub Pages

1. 新建一个公开仓库，把本目录文件推送上去；
2. 仓库 **Settings → Pages**，Source 选择 `main` 分支 / 根目录；
3. 等待几分钟后通过 Pages 地址访问。

## 自定义

- 文案：修改 `index.html` 中 `#enTitle` 与 `#msg` 的文字；
- 配色：调整脚本内 `CONFIG.baseHue`（粉紫色相）；
- 粒子密度：调整 `CONFIG.particleCount`。
