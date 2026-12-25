# 💌 爱心表白 · 可个性化互动网页模板

<p align="center">
  <img src="assets/social-preview.png" alt="爱心表白互动网页模板封面：可视化编辑、3D 照片爱心和无需构建" width="100%">
</p>

<p align="center">
  <strong>把一段心意，做成可以亲手定制的互动体验。</strong><br>
  纪念日问答、气泡爱心、情书、照片与视频组成的 3D 粒子爱心。
</p>

<p align="center">
  <a href="使用说明.md">使用说明</a> ·
  <a href="手势操作教程.md">手势教程</a> ·
  <a href="tools.html">可视化编辑器文件</a> ·
  <a href="README_EN.md">English</a>
</p>

> 喜欢这个点子的话，点一下 **Star** 支持；想做自己的版本，可以 Fork 或使用模板仓库功能。

## ✨ 你可以做什么

- **不写代码改内容**：在编辑器里更换称呼、问题答案、回忆卡片、按钮、表白文字、情书和音乐。
- **做专属照片墙**：选照片和短视频，生成自己的 3D 爱心场景。
- **多种互动方式**：鼠标、触屏和可选的摄像头手势。
- **直接发布网页**：纯静态 HTML、CSS、JavaScript，可用 GitHub Pages 发布，无需 npm 或构建步骤。
- **本地编辑**：编辑器在浏览器本地读取你选择的媒体，不会把文件上传给本项目。

示例素材是提示如何替换的占位卡片和短视频，不包含真实情侣照片。个性化后可以换成自己的故事。

## 🚀 3 分钟开始

### 先体验

推荐 Chrome 或 Edge。在项目目录启动本地服务器：

<pre><code>python -m http.server 8000</code></pre>

然后打开 <a href="http://localhost:8000/">http://localhost:8000/</a>。本地服务器也能满足摄像头权限要求。直接双击 HTML 可以看部分入口动画，但浏览器可能限制文件读取、3D 资源和摄像头。

### 换成自己的内容

1. 打开 <strong>tools.html</strong>，选择项目里的 <strong>index.html</strong>。
2. 修改称呼、问答、回忆卡片、短句、表白、按钮回应、情书和入口音乐，生成新的 <strong>index.html</strong>，再替换原文件。
3. 选择照片、视频和 3D 音乐，编辑标题、主题与书信，生成 <strong>custom-tree.json</strong>。
4. 在 <strong>heart.html</strong> 右上角点 <strong>tree.json</strong> 导入预览。确定素材允许公开后，才把生成文件改名为 <strong>tree.json</strong> 并替换示例配置。

### 发布到 GitHub Pages

1. 把项目上传到 GitHub 仓库，默认分支使用 <strong>main</strong>。
2. 打开仓库的 <strong>Settings → Pages</strong>。
3. 在 <strong>Build and deployment</strong> 里选 <strong>Deploy from a branch</strong>，分支选 <strong>main</strong>，目录选 <strong>/(root)</strong>。
4. 发布完成后，从 Pages 设置页打开站点，并把预览链接补到仓库 About 和本 README。

更完整的仓库名称、描述、Topics、封面和发布清单见 <a href="GITHUB_RELEASE.md">GitHub 发布清单</a>。

## 🧩 项目文件

| 文件 | 用途 |
| --- | --- |
| <strong>index.html</strong> | 问答、气泡爱心、表白与入口情书 |
| <strong>heart.html</strong> | 3D 粒子爱心、照片视频与手势互动 |
| <strong>tools.html</strong> | 本地可视化个性化编辑器 |
| <strong>tree.json</strong> | 示例照片、视频、主题与 3D 书信配置 |
| <strong>assets/demo/</strong> | 可替换的占位卡片和短视频 |
| <strong>assets/social-preview.png</strong> | README 与仓库分享封面 |
| <strong>使用说明.md</strong> | 个性化、运行与部署说明 |
| <strong>手势操作教程.md</strong> | 手势、鼠标操作和故障排查 |

## 🔐 隐私与使用边界

- 编辑器只在当前浏览器处理你选的文件，没有后端，也不会把素材发送到项目服务器。
- 3D 页从 jsDelivr 加载 Three.js 和 MediaPipe，首次使用需要联网。
- 摄像头手势在浏览器本地运行，需在 HTTPS 或 localhost 下授权摄像头；也可以完全不启用摄像头，用鼠标或触屏操作。
- 入场答案会写在公开网页源码里，只是互动环节，不能保护隐私内容。
- 替换示例素材时，只公开自己拥有使用权、并且愿意公开的照片、视频和音乐。公开后的 Pages 网站任何人都能访问。

## 🤝 参与改进

发现问题或有新点子？可以开 Issue；也欢迎 Fork 后提交 Pull Request。提交前请看 <a href="CONTRIBUTING.md">贡献指南</a>，不要提交私人素材或大体积文件。

## 📄 许可证

本项目使用 MIT 许可证，允许复制、修改和再发布；详情见 <a href="LICENSE">LICENSE</a>。

