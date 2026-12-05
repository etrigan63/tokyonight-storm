# Tokyo Night Storm — Telegram

A dark theme for Telegram built on the
[Tokyo Night Storm](https://github.com/folke/tokyonight.nvim) palette:
deep stormy blues, electric blue accents, cyan links, and soft green/yellow/red
state colours.

There are two Telegram desktop-class apps, and they use different theme files:

- **Telegram Desktop** (Windows, Linux, or the Desktop app on macOS) uses a
  ZIP-packaged `.tdesktop-theme`.
- **Telegram for macOS** (the native app with **Settings → Appearance**) uses a
  plain-text `.palette`.

If your settings show **Chat Settings**, you have Telegram Desktop. If they show
**Appearance**, you have Telegram for macOS.

## Telegram Desktop (Windows / Linux / Desktop app)

File: `TokyoNightStorm.tdesktop-theme`

1. Send the file to **Saved Messages**, click it, and choose
   **Apply this theme**.
2. Or drag the file onto the Telegram Desktop window / open it with Telegram
   Desktop from your file manager.
3. Or use **Settings → Chat Settings → ⋯ → Create new theme → Import existing
   theme** if that menu is available in your build.

The package contains `colors.tdesktop-theme` with all 467 palette keys used by
current Telegram Desktop. It does not embed a wallpaper, so your current chat
background is preserved.

## Telegram for macOS (native app)

File: `TokyoNightStorm.palette`

1. Open `TokyoNightStorm.palette` (double-click it, or right-click →
   **Open With → Telegram**).
2. Telegram shows a theme preview — choose **Apply**.

If the file opens in another app instead:

1. Go to **Settings → Appearance**.
2. Click **⋯** in the upper-right corner and choose **New theme**, then create
   and save a placeholder theme.
3. Right-click the created theme and choose **Edit → Update from file**, then
   select `TokyoNightStorm.palette`.

The palette has `wallpaper = #1A1B26`, so it applies the Tokyo Night Storm chat
background as a solid colour.

## Package contents

- `TokyoNightStorm.tdesktop-theme` — installable Telegram Desktop ZIP package.
- `TokyoNightStorm.palette` — installable Telegram for macOS palette.
- `src/colors.tdesktop-theme` — editable Telegram Desktop source palette.

## Rebuild Telegram Desktop package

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
- The Telegram Desktop package is a ZIP with `colors.tdesktop-theme` at its
  root; the old flat text file is not used by current clients.
- The macOS palette uses `#RRGGBB` colours and `#RRGGBB:opacity` for alpha.
- Format documentation: [Telegram themes](https://core.telegram.org/themes) and
  the [`telegramdesktop/tdesktop`](https://github.com/telegramdesktop/tdesktop)
  theme loader.
- Palette inspired by [Tokyo Night](https://github.com/folke/tokyonight.nvim) by
  folke.
