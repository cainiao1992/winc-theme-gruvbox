# Winc Gruvbox

## 中文

此 Winc 插件提供 gruvbox 配色主题的移植版本，包含深色与浅色各三档对比度，共六个主题：

- Gruvbox Dark Hard / Medium / Soft
- Gruvbox Light Hard / Medium / Soft

配色取自 [gruvbox](https://github.com/morhetz/gruvbox) 与 [vscode-theme-gruvbox](https://github.com/jdinhify/vscode-theme-gruvbox)，主题文件位于 `themes/`。深色主题以 `winc-night` 为基底，浅色主题以 `winc-day` 为基底；没写的颜色沿用基底。

注释为斜体，与 gruvbox 上游一致。

### 检查与打包

```sh
winc plugin check plugins/gruvbox
winc plugin pack plugins/gruvbox
```

## English

This Winc plugin ports the gruvbox color scheme, with six themes covering dark and light at three contrast levels:

- Gruvbox Dark Hard / Medium / Soft
- Gruvbox Light Hard / Medium / Soft

Colors come from [gruvbox](https://github.com/morhetz/gruvbox) and [vscode-theme-gruvbox](https://github.com/jdinhify/vscode-theme-gruvbox); theme files are in `themes/`. Dark themes base on `winc-night` and light themes on `winc-day`; colors not defined here fall back to the base.

Comments are italic, matching upstream gruvbox.

### Check and package

```sh
winc plugin check plugins/gruvbox
winc plugin pack plugins/gruvbox
```
