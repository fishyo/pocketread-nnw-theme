# PocketRead

干净、紧凑的 NetNewsWire 中英文阅读主题（A clean, compact CJK & English reading theme for NetNewsWire）。提供**纯白原生版**与**暖纸经典版**双版本，拥有独立主题标识，可同时安装、随时切换。

![PocketRead Preview](screenshots/theme-preview.png)

- **在线预览**：[中文](https://fishyo.github.io/pocketread-nnw-theme/) / [English](https://fishyo.github.io/pocketread-nnw-theme/en.html)

## 双版本安装

| 版本 | 配色方案 | 一键安装 | 直接下载 |
| --- | --- | --- | --- |
| **PocketRead**（纯白原生版） | 浅色 `#FFFFFF` / 深色 `#000000`（与 iOS 原生导航栏零色差） | [在 NetNewsWire 中打开](https://fishyo.github.io/pocketread-nnw-theme/install.html) | [PocketRead.nnwtheme.zip](https://github.com/fishyo/pocketread-nnw-theme/releases/latest/download/PocketRead.nnwtheme.zip) |
| **PocketRead Paper**（暖纸经典版） | 浅色暖纸 `#FAF8F4` / 深色 `#0B0B0D`（柔和纸张质感） | [在 NetNewsWire 中打开](https://fishyo.github.io/pocketread-nnw-theme/install.html?variant=paper) | [PocketReadPaper.nnwtheme.zip](https://github.com/fishyo/pocketread-nnw-theme/releases/latest/download/PocketReadPaper.nnwtheme.zip) |

> 支持 iPhone、iPad 与 Mac。若已装过旧版 PocketRead，在导入弹窗中选择 **Overwrite** 即可更新；`PocketRead Paper` 不会覆盖纯白版。

## 做了哪些调整

| 维度 | 调整内容 |
| --- | --- |
| **双版本配色** | **PocketRead** 用纯白 `#FFFFFF` + OLED 纯黑 `#000000` 齐平 iOS 原生导航栏；**PocketRead Paper** 保留暖纸 `#FAF8F4` + 深黑 `#0B0B0D`。 |
| **顶格紧凑段距** | 去掉中文首行两字缩进，统一顶格左对齐；中文段距 `0.35em`、英文 `0.48em`，行高 `1.64`。 |
| **动态字号 1.07x** | 在 `[[font-size]]` 基础上微调至 `1.07x`（默认约 `18.2px`），左右留白 `22px`，随系统动态字体缩放。 |
| **Semibold 600 粗体** | 将 `<b>` / `<strong>` 从默认 700 调为 600 半粗体，区分重点而不厚重。 |
| **源站样式清理** | 折叠常见中文 RSS 源的空段落、连续 `<br>` 与空容器，兼容 `.article-paragraph`；深色模式覆盖 `#333` / `#666` 等写死的暗色内联样式。 |
| **英文标题折行** | 标题左对齐并启用 `text-wrap: pretty`，减少末行孤词。 |

## 手动安装

1. 从上方表格下载所需版本的 `.zip` 压缩包并解压得到 `.nnwtheme` 文件夹。
2. 在 iOS / iPadOS 上通过「共享」选择 **NetNewsWire** 导入，或在 macOS 上直接双击打开。
3. 打开 NetNewsWire 设置 → **Article Theme** → 选择 **PocketRead** 或 **PocketRead Paper**。

## License

[MIT](./LICENSE)
