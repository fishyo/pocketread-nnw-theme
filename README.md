# PocketRead

无缝融入 iOS 原生界面的 NetNewsWire 中英文阅读主题（A clean, compact CJK & English reading theme for NetNewsWire）。

![PocketRead Preview](screenshots/theme-preview.png)

- **在线预览**：[中文](https://fishyo.github.io/pocketread-nnw-theme/) / [English](https://fishyo.github.io/pocketread-nnw-theme/en.html)
- **一键安装**：[在 NetNewsWire 中打开](https://fishyo.github.io/pocketread-nnw-theme/install.html)（始终指向最新版）
- **直接下载**：[PocketRead.nnwtheme.zip (Latest)](https://github.com/fishyo/pocketread-nnw-theme/releases/latest/download/PocketRead.nnwtheme.zip)

> 支持 iPhone、iPad 与 Mac。已装旧版在导入弹窗中选择 **Overwrite** 即可覆盖升级。

## 做了哪些调整

| 维度 | 调整内容 |
| --- | --- |
| **原生配色衔接** | 浅色用纯白 `#FFFFFF` 配炭灰 `#5A5957`，深色用 OLED 纯黑 `#000000` 配柔白 `#DFDDD7`，消除 iOS 顶部导航栏接缝色差；代码块 `#F5F5F7`、脚注 `#EBEBED`。 |
| **顶格紧凑段距** | 去掉中文首行两字缩进，统一顶格左对齐；中文段距 `0.35em`、英文 `0.48em`，行高 `1.64`。 |
| **动态字号 1.07x** | 在 `[[font-size]]` 基础上微调至 `1.07x`（默认约 `18.2px`），左右留白 `22px`，随系统动态字体缩放。 |
| **Semibold 600 粗体** | 将 `<b>` / `<strong>` 从默认 700 调为 600 半粗体，区分重点而不厚重。 |
| **源站样式清理** | 折叠常见中文 RSS 源的空段落、连续 `<br>` 与空容器，兼容 `.article-paragraph`；深色模式覆盖 `#333` / `#666` 等写死的暗色内联样式。 |
| **英文标题折行** | 标题左对齐并启用 `text-wrap: pretty`，减少末行孤词。 |

## 手动安装

1. 下载最新 [PocketRead.nnwtheme.zip](https://github.com/fishyo/pocketread-nnw-theme/releases/latest/download/PocketRead.nnwtheme.zip) 并解压得到 `PocketRead.nnwtheme`。
2. 在 iOS / iPadOS 上通过「共享」选择 **NetNewsWire** 导入，或在 macOS 上直接双击打开。
3. 打开 NetNewsWire 设置 → **Article Theme** → 选择 **PocketRead**。

## License

[MIT](./LICENSE)
