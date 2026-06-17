# 月青 Yueqing — NetNewsWire 阅读主题

## 项目结构

- `Yueqing.nnwtheme/` — 主包,亮/暗随系统
- `Yueqing Sepia.nnwtheme/` — 常驻护眼米色
- 每个 `.nnwtheme` = `Info.plist` + `template.html` + `stylesheet.css`
- `docs/design/design-tokens.md` — 设计规范,唯一事实来源
- `preview/` — 浏览器实时演示

名称是**月青 / Yueqing**。旧名「慢读 / SlowRead」已废弃,禁止出现。

## 核心规则

1. **设计规范是事实来源** — 任何视觉改动必须同时更新:① 两个 `stylesheet.css` ② `design-tokens.md` ③ 若影响示例则更新 `preview/`。三者数值不允许不一致。
2. **两个主题包保持同步** — 共享排版/结构/字阶,唯一区别是调色板。改排版、字阶、间距、模板结构时两个包一起改。
3. **正文 15px / 行距 1.8** — 中英文混排折中值,调字号/行距时记住这条权衡。
4. **CSS 用 `--yq-` 前缀** — `stylesheet.css` 覆盖 NNW `core.css` 的文档化变量,内部变量统一 `--yq-` 前缀,目标 WebKit 较新(支持 `color-mix()` / `:has()`)。

## template.html 规则

- token 大小写敏感、snake_case,`[[token]]` 双方括号包裹
- 严禁臆造 token。已知陷阱(不存在):`baseURL` `feed_title` `avatars` `datePublished`
- 不要写 `<base>` 标签 — base URL 由 App 设定
- 注释里写 token 名不加方括号(否则被 MacroProcessor 替换)
- 两个包的 `template.html` 结构一致(仅注释里主题名不同)

### 合法 token 完整清单

| token | 说明 |
|-------|------|
| `title` | 文章标题 |
| `body` | 文章正文 HTML |
| `byline` | 作者署名,无作者时为空 |
| `preferred_link` | 文章规范链接 |
| `feed_link` | 订阅源主页 URL |
| `feed_link_title` | 订阅源名称 |
| `external_link` | 外链 URL(linkblog 用) |
| `external_link_stripped` | 外链 URL 去掉协议头 |
| `external_link_label` | 外链标签文字,非 linkblog 时为空 |
| `avatar_src` | 订阅源图标 URL |
| `date_long` / `date_medium` / `date_short` | 日期(长/中/短格式) |
| `time_long` / `time_medium` / `time_short` | 时间(长/中/短格式) |
| `datetime_long` / `datetime_medium` / `datetime_short` | 日期+时间(长/中/短格式) |
| `text_size_class` | 用户选的字号档位 CSS class(macOS) |
| `dateline_style` | 日期行样式 class |
| `font-size` | 字号值(iOS) |

## 自检清单

- [ ] 两个 `stylesheet.css` 的共享值一致
- [ ] `design-tokens.md` 与 `stylesheet.css` 数值一致
- [ ] 两个 `template.html` 结构一致,token 全部合法
- [ ] 无「慢读 / SlowRead」残留
