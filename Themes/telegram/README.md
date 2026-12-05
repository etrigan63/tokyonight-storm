# Tokyo Night Storm — Telegram Desktop

A dark theme for **current Telegram Desktop** built on the
[Tokyo Night Storm](https://github.com/folke/tokyonight.nvim) palette:
deep stormy blues, electric blue accents, cyan links, and soft green/yellow/red
state colours.

The previous `TokyoNightStorm.tdesktop-theme` was a flat colour-scheme text file.
Current Telegram Desktop expects a ZIP-packaged `.tdesktop-theme`, so that file
has been replaced with a proper package.

## Package

- `TokyoNightStorm.tdesktop-theme` — installable ZIP package containing
  `colors.tdesktop-theme` (all 467 palette keys used by current Telegram Desktop).
- `src/colors.tdesktop-theme` — editable source palette.

## Install

1. Open **Settings → Chat Settings → Theme**.
2. Open the menu (⋯) and choose **Create new theme → Import existing theme**.
3. Select `TokyoNightStorm.tdesktop-theme`.

Alternatively, double-click the file or drag it onto the Telegram Desktop
window.

The package does not embed a wallpaper, so your current chat background is
preserved.

## Rebuild

After editing `src/colors.tdesktop-theme`:

```sh
cd Themes/telegram/src
zip -9 -j ../TokyoNightStorm.tdesktop-theme colors.tdesktop-theme
```

## Palette

| Role                    | Hex       |
|-------------------------|-----------|
| Backgrounds             | `#1A1B26` / `#1F2335` / `#24283B` / `#292E42` |
| Raised / selected       | `#2F334D` / `#3B4261` |
| Borders                 | `#414868` |
| Strong text             | `#C0CAF5` |
| Body text               | `#A9B1D6` |
| Muted text              | `#737AA2` |
| Accent (blue)           | `#7AA2F7` |
| Links / active text     | `#7DCFFF` |
| Incoming bubble         | `#1F2335` |
| Outgoing bubble         | `#2E4679` |
| Success / warning / error | `#9ECE6A` / `#E0AF68` / `#F7768E` |
| Purple                  | `#BB9AF7` |

## Notes

- Text on the bright blue accent (buttons, unread badges, send icon) uses the
  dark base colour for legibility.
- Format documentation: [Telegram Desktop themes](https://core.telegram.org/themes)
  and the [`telegramdesktop/tdesktop`](https://github.com/telegramdesktop/tdesktop)
  theme loader.
- Palette inspired by [Tokyo Night](https://github.com/folke/tokyonight.nvim) by
  folke.
