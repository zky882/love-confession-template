# 🤝 参与贡献指南（Contributing Guide）

首先，非常感谢你关注并愿意参与 **Love Confession Template** 的共建！我们的目标是把这个项目打造成 GitHub 上审美最出众、最容易定制、开箱即用的开源表白与浪漫纪念网页模板。无论你是开发者、设计师，还是热心用户，都非常欢迎你的加入。

---

## 🌟 你可以贡献哪些方向？

- 🎨 **全新高定视觉主题**：例如月光银蓝、落日琥珀、初雪樱粉、极光翡翠等配色与 3D 光影方案。
- ✨ **互动体验与动画优化**：更丝滑的粒子特效、移动端触控手势优化、帧率与性能调优。
- 📱 **跨设备兼容性修复**：修复 iOS Safari、Android 浏览器、微信内置浏览器或小屏设备上的排版与音视频播放问题。
- 🌍 **多语言与文案模板**：补充英文、日文、韩文等界面文案，或提供不同场景（表白 / 纪念日 / 生日 / 求婚）的示例配置。
- 🛠️ **可视化编辑器增强**：在 `tools.html` 中新增更直观的实时预览或易用配置项。
- 📖 **文档与教程完善**：优化 `README.md`、`使用说明.md`、`手势操作教程.md` 或补充常见部署问题的解决方案。

---

## 🏗️ 项目架构与核心文件说明

本项目坚持 **零依赖、零构建（Zero Build）** 原则，纯静态 HTML / CSS / JavaScript，无需 `npm install` 或打包工具：

| 文件 / 目录 | 职责说明 | 修改注意事项 |
| :--- | :--- | :--- |
| `index.html` | 入口主页面（请柬解锁、花瓣爱心、火漆印情书） | **必须保留** `<script type="application/json" id="template-config">` 结构及核心 DOM ID，确保与 `tools.html` 100% 兼容 |
| `heart.html` | Three.js 3D 粒子爱心星河与手势/快捷控制场景 | 注意保持桌面端与移动端性能平衡，确保无摄像头环境下快捷栏可完整操控 |
| `tools.html` | 零代码本地可视化配置工作室 | 需与 `index.html` 中的 `#template-config` 字段和 `tree.json` 格式保持同步 |
| `tree.json` | 3D 场景标题、默认主题索引及媒体列表配置 | 仅引用仓库内开源/占位演示素材 |
| `assets/` | 封面图、预览图、图标与演示素材 | 新增图片请压缩至合理体积，禁止提交超大二进制文件 |

---

## 🚀 本地开发与提交流程

### 1. Fork 并克隆仓库

```bash
git clone https://github.com/<你的用户名>/love-confession-template.git
cd love-confession-template
```

### 2. 创建功能或修复分支

```bash
git checkout -b feat/your-awesome-feature
# 或修复 Bug
git checkout -b fix/mobile-layout-issue
```

### 3. 本地启动测试

在项目根目录启动静态服务，确保 3D 场景与媒体加载正常：

```bash
python -m http.server 8000
```

访问 `http://localhost:8000/` 测试主流程，访问 `http://localhost:8000/tools.html` 验证配置导出功能。

### 4. 提交规范（Conventional Commits）

请使用清晰、规范的 Commit 信息：

- `feat:` 新增功能或主题（如 `feat: add moonlight silver theme to 3D heart`）
- `fix:` 修复问题（如 `fix: resolve audio autoplay unlock on iOS Safari`）
- `docs:` 文档与注释更新（如 `docs: add Cloudflare Pages deployment guide`）
- `style:` 样式、动画或代码格式调整
- `perf:` 3D 粒子渲染或资源加载性能优化

### 5. 提交 Pull Request

向 `main` 分支发起 PR 时，请在描述中写明：
1. **改动内容与动机**：解决了什么问题，或新增了什么体验。
2. **视觉对比（强烈推荐）**：涉及界面或 3D 效果改动时，请附上修改前后的截图或录屏 GIF。
3. **测试范围**：说明已在哪些浏览器或设备上手动验证过。

---

## ✅ 提交前自检清单（PR Checklist）

- [ ] **保持零构建原则**：未引入必须经过 Webpack / Vite 等构建步骤才能运行的重型依赖。
- [ ] **兼容性无破坏**：使用 `tools.html` 修改内容并导出 `index.html` 后，主流程与 3D 场景运行正常。
- [ ] **隐私与版权合规**：未提交任何个人真实照片、视频、受版权保护的商用音乐或 `custom-tree.json`；新增的演示素材均为原创或明确允许免费再分发的开源素材。
- [ ] **改动聚焦**：单个 PR 专注解决一个明确的问题或新增一项完整功能。

---

## 💬 社区行为准则

请保持友善、尊重与建设性的交流氛围。我们欢迎每一位不同背景的贡献者，无论是提交一个小错别字修正，还是设计一整套全新主题，你的贡献都会被记录在项目贡献者列表中。

再次感谢你让这份浪漫变得更好！💌
