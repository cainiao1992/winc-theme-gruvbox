# Winc Gruvbox

[Winc](https://github.com/DEEIX-AI/Winc) 的 gruvbox 配色主题，共六个主题，深色与浅色各有三档对比度：

| 深色 | 浅色 |
| --- | --- |
| Gruvbox Dark Hard | Gruvbox Light Hard |
| Gruvbox Dark Medium | Gruvbox Light Medium |
| Gruvbox Dark Soft | Gruvbox Light Soft |

Hard / Medium / Soft 对应 gruvbox 的 `bg0_hard` / `bg0_medium` / `bg0_soft` 三种底色。

English: [README.md](README.md)

## 使用

安装插件后，在 Winc 设置的主题页选择：六个 Gruvbox 主题按对比度排列在深色和浅色分组中。

## 配色与还原度

配色取自 [gruvbox](https://github.com/morhetz/gruvbox)（Pavel Pertsev）及其 [VS Code 移植版](https://github.com/jdinhify/vscode-theme-gruvbox)（jdinhify）：

- 深色主题的语法色用 gruvbox 亮色系（`red2`/`yellow2`/`green2`/`blue2`/`purple2`/`aqua2`），浅色主题用暗色系（faded）。
- 关键槽位对照 Vim 原版：关键字红、类型与属性黄、字符串与函数名绿、数字与常量紫、标识符与属性名蓝、预处理与内建青。
- 注释为灰色 *斜体*，与上游一致。
- 选区色是 gruvbox 的 `aqua1` 按 25% 叠在各档底色上，与 VS Code 移植版相同。
- 终端 ANSI 16 色取 gruvbox 的中性色（normal）与亮色（bright）。

主题文件在 `themes/`。深色主题以内置的 `winc-night` 为基底，浅色主题以 `winc-day` 为基底；没写的颜色沿用 Winc 基底配色。

## 兼容性

需要 Winc >= 0.3.978。在 0.4.1 及以上版本，注释斜体和独立的 variant 颜色生效；更旧的版本忽略这两项，其余渲染完全相同。

## 开发

```sh
winc plugin check plugins/gruvbox
winc plugin pack plugins/gruvbox
```

## 许可证

[MIT](LICENSE)。gruvbox 与 vscode-theme-gruvbox 同样采用 MIT，两者的版权声明已包含在 LICENSE 文件中。
