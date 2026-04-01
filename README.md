# 吃饭选择网页

这是一个纯静态网页项目，用来根据日期、天气和想吃的餐类，快速给出今日吃饭推荐。

## 在线部署说明

仓库已经按 GitHub Pages 部署方式整理完成：

- 实际部署首页来自 `meal-picker.html`
- GitHub Actions 会在发布时把它映射为站点根目录的 `index.html`
- 这样不会影响仓库里现有的其他原型文件

## 本地文件

- `meal-picker.html`：吃饭选择主页面
- `吃饭选择需求文档.md`：当前项目需求文档
- `index.html`、`result.html`：仓库里保留的其他静态页面原型，默认不作为 GitHub Pages 首页发布

## GitHub Pages

推送到 GitHub 后，启用仓库的 Pages 即可自动发布。工作流文件在 `.github/workflows/deploy-pages.yml`。
