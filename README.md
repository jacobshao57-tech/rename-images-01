# 图片批量重命名工具

这是一个可直接部署到 Netlify 的纯前端网页工具。用户可以在桌面版 Chrome 或 Edge 中选择本地图片文件夹，并按统一前缀和顺序批量重命名图片。

## 技术说明

- 单文件 HTML、CSS 和原生 JavaScript
- 使用浏览器 File System Access API 读取和重命名本地文件
- 使用 Netlify 提供 HTTPS 静态托管
- 不上传、保存或传输用户选择的图片

## 本地运行

由于文件夹访问功能需要安全上下文，不建议直接双击打开 `index.html`。可在项目目录运行：

```bash
netlify dev --port 8889
```

然后使用桌面版 Chrome 或 Edge 打开终端显示的本地地址。

## 发布到 Netlify

### 使用 Git 持续部署

1. 将本目录提交并推送到 GitHub、GitLab 或 Bitbucket 仓库。
2. 在 Netlify 控制台选择 **Add new project**，然后选择 **Import an existing project**。
3. 授权并选择代码仓库。
4. 保持构建命令为空，发布目录填写 `.`。
5. 点击部署，完成后把 Netlify 生成的 HTTPS 地址发给测试人员。

以后每次推送代码，Netlify 都会自动生成新的部署版本。

### 手动拖放部署

如果只是临时测试，可将 `index.html` 和 `netlify.toml` 放在同一个文件夹中，然后把该文件夹拖到 Netlify 的手动部署页面。代码更新后需要重新拖放。

## 浏览器要求

批量重命名依赖 `showDirectoryPicker()` 和文件移动能力，建议使用最新版桌面 Chrome 或 Edge。移动端浏览器、Firefox 和 Safari 可能无法完成文件夹重命名操作。
