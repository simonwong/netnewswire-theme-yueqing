# 月青 Yueqing · 协作规则(AGENTS)

本仓库是一套 **NetNewsWire 文章阅读主题**。本文件是给 AI / 协作者的规则。人看的介绍见 [README.md](README.md),设计依据见 [docs/design/design-tokens.md](docs/design/design-tokens.md)。

## 项目结构

- `Yueqing.nnwtheme/` —— 主主题包,**亮 / 暗随系统**(`@media (prefers-color-scheme: dark)`)
- `Yueqing Sepia.nnwtheme/` —— **常驻护眼米色**主题包
- 每个 `.nnwtheme` 含三件套:`Info.plist`(元信息)+ `template.html`(结构)+ `stylesheet.css`(全部视觉)
- `docs/design/design-tokens.md` —— **设计规范 / 唯一事实来源**
- `preview/` —— 可在浏览器打开的实时演示(DesignCraft 文件,依赖 `support.js`)
- `screenshots/` —— 截图

名称是 **月青 / Yueqing**。旧名「慢读 / SlowRead」已废弃,任何文件里都不要再出现。

## 核心规则

### 1. 设计规范是事实来源,改动必须同步
`docs/design/design-tokens.md` 记录了配色、字阶、间距、强调色的全部数值。
**任何视觉改动,必须同时更新:① 两个 `stylesheet.css` ② `design-tokens.md`(③ 若影响示例,再更新 `preview/`)。三者数值不允许不一致。** 改之前先读规范,改之后回头核对。

### 2. 两个主题包保持同步
两个包共享**同一套排版 / 结构 / 字阶**,唯一区别是调色板:主包亮 / 暗自动,Sepia 常驻米色。改排版、字阶、间距、模板结构时**两个包一起改**;只有调色板各自不同。

### 3. template.html 只能用 NetNewsWire 真实 token
- token **大小写敏感、snake_case**;完整可用清单见各 `template.html` 头部注释,或 NetNewsWire 源码 `Shared/Article Rendering/ArticleRenderer.swift`。
- **严禁臆造 token。** 已知陷阱(以下都不存在):`baseURL`、`feed_title`、`avatars`、`datePublished`。正确对应:`feed_link_title`、`avatar_src`、`date_long`。
- **base URL 由 App 在加载页面时设定,不要写 `<base>`**(留着会变字面文本,破坏文章里的相对链接与图片)。
- 注释里写 token 名**一律不加方括号**,否则会被 MacroProcessor 替换进注释。
- 两个包的 `template.html` 结构保持一致(仅注释里的主题名不同)。
- 改完核对:模板内所有 `[[token]]` 都在 NNW 合法键集合内。

### 4. CSS 架构
- `stylesheet.css` 拼接在 NNW 的 `core.css` 之后,通过**覆盖 NNW 文档化变量**(`--accent-color` 等,映射见规范)+ **语义标签选择器**实现,不依赖特定模板。
- 内部变量统一用 `--yq-` 前缀。
- 目标 WebKit 较新(已使用 `color-mix()` / `:has()` / `aspect-ratio` 等)。

### 5. 中英文混排
主题须**同时照顾中文(为主)与英文**。正文 `15px` / 行距 `1.8` 是中英折中值(中文偏好更大行距、英文更小,而整行行距无法按语言区分)。调字号 / 行距时记住这条权衡。

## 改完自检清单

- [ ] 两个 `stylesheet.css` 的共享值(排版 / 字阶 / 间距)一致
- [ ] `design-tokens.md` 与 `stylesheet.css` 数值一致
- [ ] 两个 `template.html` 结构一致,token 全部合法
- [ ] 无「慢读 / SlowRead」残留
- [ ] 若改了视觉,`preview/` 演示是否也需同步
