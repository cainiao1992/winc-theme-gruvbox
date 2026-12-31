# Winc Gruvbox

Gruvbox color themes for [Winc](https://github.com/DEEIX-AI/Winc) — six themes, dark and light at three contrast levels each:

| Dark | Light |
| --- | --- |
| Gruvbox Dark Hard | Gruvbox Light Hard |
| Gruvbox Dark Medium | Gruvbox Light Medium |
| Gruvbox Dark Soft | Gruvbox Light Soft |

Hard / medium / soft correspond to gruvbox's `bg0_hard` / `bg0_medium` / `bg0_soft` backgrounds.

Simplified Chinese: [README.zh-CN.md](README.zh-CN.md)

## Usage

Install the plugin, then pick a theme in Winc's settings under Themes: the six Gruvbox entries appear in the dark and light groups, sorted by contrast.

## Palette and fidelity

Colors are taken from [gruvbox](https://github.com/morhetz/gruvbox) (Pavel Pertsev) and its [VS Code port](https://github.com/jdinhify/vscode-theme-gruvbox) (jdinhify):

- Syntax uses gruvbox's bright palette on dark themes (`red2`/`yellow2`/`green2`/`blue2`/`purple2`/`aqua2`) and the faded palette on light themes.
- Mappings follow the original Vim scheme where it matters: keywords red, types and attributes yellow, strings and function names green, numbers and constants purple, identifiers and properties blue, preprocessor and builtins aqua.
- Comments are gray and *italic*, matching upstream.
- Editor selection is gruvbox's `aqua1` blended at 25% over each background, as in the VS Code port.
- Terminal ANSI colors are gruvbox's neutral 8 for normal and bright 8 for bright slots.

Theme files live in `themes/`. Dark themes build on the built-in `winc-night` and light themes on `winc-day`, so any color the files don't set falls back to Winc's base palette.

## Compatibility

Requires Winc >= 0.3.978. On Winc >= 0.4.1 the italic comments and the separate variant color apply; older versions ignore those two settings and render everything else identically.

## Development

```sh
winc plugin check plugins/gruvbox
winc plugin pack plugins/gruvbox
```

## License

[MIT](LICENSE). gruvbox and vscode-theme-gruvbox are also MIT-licensed; their copyright notices are included in the LICENSE file.
