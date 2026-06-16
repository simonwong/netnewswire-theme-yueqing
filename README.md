# 月青 Yueqing

一套为 [NetNewsWire](https://netnewswire.com) 文章阅读视图设计的排版主题。目标只有一个:**看久了也不累** —— 宽松的行距、加大的留白、暖调纸感底色,以及为中英文混排优化的字体与配色。强调色取 **黛青 Teal**,名字里的「青」即由此而来。

![月青 配色](screenshots/teal.png)

> 上图为强调色方案探索(最终选定黛青 `#2F6F80`)。真机阅读截图待补。

## 包含两个主题

| 主题包 | 配色 | 说明 |
|--------|------|------|
| `Yueqing.nnwtheme` | 亮 / 暗 | **自动跟随系统外观**(`@media (prefers-color-scheme: dark)`) |
| `Yueqing Sepia.nnwtheme` | 护眼米色 | 常驻暖褐纸色,适合长时间日间阅读 |

三种配色都是「非纯白 / 非纯黑」的暖调;暗色下链接自动提亮以保证对比。

## 设计要点

- **字体**:系统无衬线 `PingFang SC`(不加载外部字体,跨平台一致)
- **正文**:15px / 行距 1.78,阅读宽度约 40 个汉字 / 行
- **标题**:Medium(500)字重,比 Semibold 轻盈
- **强调色**:黛青 Teal `#2F6F80`(暗色下提亮为 `#74B3C4`,米色下为 `#2C6675`)
- **留白**:两侧大留白,每屏只承载刚好的信息量

## 安装

1. 打开 NetNewsWire → 设置(macOS:Preferences;iOS:Settings)
2. 点 **Open Themes Folder**(macOS)/ 用「文件」导入(iOS)
3. 把 `Yueqing.nnwtheme`(和 / 或 `Yueqing Sepia.nnwtheme`)文件夹拖进去
4. 回到 General / Articles,在 Theme 里选「月青 Yueqing」或「月青 · 米 Yueqing Sepia」

## 预览

`preview/主题完整示例.dc.html` 是一篇完整示例文章的**实时演示**(含亮 / 米 / 暗一键切换),用浏览器打开即可在安装前预览整体阅读效果。

## 主题结构

每个 `.nnwtheme` 都是 NetNewsWire 要求的三件套:

- `Info.plist` —— 主题元信息
- `template.html` —— 文章结构骨架(照搬 NNW 默认模板)
- `stylesheet.css` —— 全部视觉(拼接在 NNW 的 `core.css` 之后,覆盖其文档化的 CSS 变量 + 语义标签)

> 若装好后文章里出现字面的 `[[token]]`,说明你的 NNW 版本对该字段用了不同的变量名 —— 删掉 `template.html` 即可,主题会回退到内置模板,`stylesheet.css` 照样生效。

## 设计规范

配色、字阶、间距、强调色等全部 token 记录在 [`docs/design/design-tokens.md`](docs/design/design-tokens.md),它是本主题的**设计依据**;改动主题样式时请同步更新该文档。

## 许可

[MIT](LICENSE) © 2026 Simon
