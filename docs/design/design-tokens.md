# 月青 Yueqing · 设计规范(Design Tokens)

本文件是「月青」主题的**设计依据 / 唯一事实来源**。所有数值以当前实现(两个 `stylesheet.css`)为准。

> **同步规则**:任何视觉改动,必须同时更新本文件与两个 `*.nnwtheme/stylesheet.css`,二者数值不允许不一致。详见 [AGENTS.md](../../AGENTS.md)。

---

## 1. 字体

| 用途 | 字体栈 |
|------|--------|
| 正文 / 标题 / 元信息 | `-apple-system, "PingFang SC", "Hiragino Sans GB", "Microsoft YaHei", system-ui, sans-serif` |
| 代码 / 等宽 | `ui-monospace, "SF Mono", Menlo, Consolas, monospace` |

不加载任何外部字体,全部走系统字体,跨平台一致。

## 2. 排版基准

| Token | 值 | 说明 |
|-------|----|----|
| `--yq-body-size` | `15px` | 正文基准字号 |
| `--yq-leading` | `1.8` | 正文行距;**中英文混排折中值**(中文偏好更大、英文更小) |
| `--yq-measure` | `40em` | 阅读列宽,约 40 个汉字 / 行 |

## 3. 字阶

以正文 15px 为基准(`em` 即相对正文)。

| 元素 | 字号 | 字重 | 行高 | 字距 / 其它 |
|------|------|------|------|------|
| 正文 `p` | 15px | 400 | 1.8 | — |
| 导语(首段) | 1.06em | 400 | 1.8 | — |
| `h1` / `.articleTitle` | 1.72em | **500**(Medium) | 1.26 | -0.015em |
| `h2` | 1.28em | 600 | 1.4 | -0.01em |
| `h3` | 1.08em | 600 | 1.4 | — |
| `h4` | 1em | 600 | 1.4 | — |
| feed 名 `.feedlink` | 12.5px | 600 | — | 0.14em,大写 |
| 日期 `.dateline` | 0.74em | — | — | 0.05em,大写 |
| 行内代码 `code` | 0.85em | — | — | — |
| 代码块 `pre`(内 `code`) | 0.82em | — | 1.66 | — |
| 表格 `table` | 0.92em | — | — | — |
| 图注 `figcaption` | 0.78em | — | 1.5 | — |
| 引用出处 `cite` | 0.8em | — | — | — |
| 外链 `.externalLink` | 0.82em | — | — | — |

### 字号偏好档位(NNW 文本大小)

跟随用户在 NetNewsWire 偏好里选的档位(由模板的 `[[text_size_class]]` 注入)。

| 档位 | 字号 |
|------|------|
| `.smallText` | 13px |
| `.mediumText` | 15px(= `--yq-body-size`) |
| `.largeText` | 17px |
| `.xlargeText` | 19px |
| `.xxlargeText` | 22px |

## 4. 配色

三套调色板均为「非纯白 / 非纯黑」暖调。主包 `Yueqing.nnwtheme` 含亮 + 暗(随系统),`Yueqing Sepia.nnwtheme` 常驻米色。

### 亮色 Light

| Token | 值 |
|-------|----|
| `--yq-bg` | `#FBFAF6` |
| `--yq-surface` | `#FFFDF8` |
| `--yq-text` | `#2C2620` |
| `--yq-heading` | `#211D18` |
| `--yq-muted` | `#8F867C` |
| `--yq-rule` | `#E9E3D7` |
| `--yq-accent` | `#2F6F80` |
| `--yq-code-bg` | `#F2ECDF` |
| `--yq-code-text` | `#4A4136` |
| `--yq-callout-bg` | `rgba(47, 111, 128, 0.06)` |

### 暗色 Dark

| Token | 值 |
|-------|----|
| `--yq-bg` | `#1B1815` |
| `--yq-surface` | `#221F1A` |
| `--yq-text` | `#CEC5B7` |
| `--yq-heading` | `#ECE3D5` |
| `--yq-muted` | `#8A8073` |
| `--yq-rule` | `#332F29` |
| `--yq-accent` | `#74B3C4` |
| `--yq-code-bg` | `#23201B` |
| `--yq-code-text` | `#CEC5B7` |
| `--yq-callout-bg` | `rgba(116, 179, 196, 0.08)` |

### 护眼米色 Sepia

| Token | 值 |
|-------|----|
| `--yq-bg` | `#F4EAD2` |
| `--yq-surface` | `#F8F0DD` |
| `--yq-text` | `#574734` |
| `--yq-heading` | `#43331F` |
| `--yq-muted` | `#9C8A6D` |
| `--yq-rule` | `#E3D6B9` |
| `--yq-accent` | `#2C6675` |
| `--yq-code-bg` | `#ECE0C4` |
| `--yq-code-text` | `#574734` |
| `--yq-callout-bg` | `rgba(44, 102, 117, 0.09)` |

## 5. 强调色 · 黛青 Teal

招牌色,主题名「月青」的「青」即由此而来。

| 模式 | 值 | 说明 |
|------|----|----|
| 亮色 | `#2F6F80` | 基准黛青 |
| 暗色 | `#74B3C4` | 提亮以保证对比 |
| 米色 | `#2C6675` | 为更暖的底色微调 |

从 8 个备选中选定黛青 —— 它冷静又能与正文 / 纸底拉开,链接可点性清晰:

赤陶 `#B8502B` · 绛红 `#A23B4E` · 赭黄 `#9A6B1C` · 松绿 `#3F7A52` · **黛青 `#2F6F80` ✓** · 钢蓝 `#2A6AA8` · 黛紫 `#7A4A86` · 石墨 `#5A5550`

## 6. 间距与节奏

| 位置 | 值 |
|------|----|
| 页面留白 `body` padding | `26px 24px 96px` |
| 段落 `p` 下边距 | `1.3em` |
| `h2` 外边距 | `1.9em 0 0.6em` |
| `h3` 外边距 | `1.6em 0 0.5em` |
| `h4` 外边距 | `1.4em 0 0.45em` |
| 列表 `ul/ol` | 下边距 `1.3em`,缩进 `1.4em`;`li` 下边距 `0.5em` |
| 引用 `blockquote` | 外边距 `1.7em 0`,左缩进 `1.4em`,左竖线 `3px` 强调色 |
| 代码块 `pre` | 外边距 `1.6em 0`,内边距 `16px 18px` |
| 表格 `table` | 外边距 `1.6em 0`;`th/td` 内边距 `11px 15px` |
| 图 `figure` | 外边距 `2em 0` |
| 分隔线 `hr` | `1px` 细线,外边距 `2.4em 0` |
| 正文起始分隔 `.articleBody` | 上边框 `1px`,`padding-top 1.6em`,`margin-top 1.4em` |

### 圆角

| 元素 | 半径 |
|------|------|
| 头像 `.avatar img` | `6px`(高 `1.3em`) |
| 行内代码 | `5px` |
| 图片 | `8px` |
| 代码块 / 表格 | `10px` |

## 7. 链接与交互

| 状态 | 样式 |
|------|------|
| 默认 | 强调色,下划线;`underline-offset 3px`,`thickness 1px`,下划线色为强调色 45% |
| 悬停 | 下划线 `2px` + 实强调色,背景 `--yq-callout-bg` |

## 8. NetNewsWire 变量映射

`stylesheet.css` 通过覆盖 NNW 文档化的 CSS 变量来接管视觉:

| NNW 变量 | 映射到 |
|----------|--------|
| `--accent-color` | `--yq-accent` |
| `--article-title-color` | `--yq-heading` |
| `--article-date-color` | `--yq-muted` |
| `--code-background-color` | `--yq-code-bg` |
| `--block-quote-border-color` | `--yq-accent` |

## 9. 实现位置

- `Yueqing.nnwtheme/stylesheet.css` —— 亮 / 暗(`:root` + `@media (prefers-color-scheme: dark)`)
- `Yueqing Sepia.nnwtheme/stylesheet.css` —— 常驻米色(`:root`)
- 两个文件共享字体、字阶、间距、链接、NNW 变量映射;只有调色板不同。
