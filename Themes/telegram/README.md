# Tokyo Night Storm — Telegram

A dark theme for Telegram built on the
[Tokyo Night Storm](https://github.com/folke/tokyonight.nvim) palette:
deep stormy blues, electric blue accents, cyan links, and soft green/yellow/red
state colours.

There are two Telegram desktop-class apps, and they use different theme files:

- **Telegram Desktop** (Windows, Linux, or the Desktop app on macOS) uses a
  ZIP-packaged `.tdesktop-theme`.
- **Telegram for macOS** (the native app with **Settings → Appearance**) uses a
  plain-text `.palette` installed as a cloud theme through
  [themes.telegram.org](https://themes.telegram.org).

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

Telegram for macOS 13.x installs **cloud themes**, not loose palette files. A
`.palette` cannot be applied by double-clicking it: the app registers no
document type for `.palette`, so **Open With → Telegram** does nothing. The
in-app **Update from File…** action only replaces the palette of a cloud theme
you already own, so it appears to do nothing on a fresh install.

### Install through the Telegram Theme Editor

1. Open <https://themes.telegram.org> and log in with your phone number in
   international format. Telegram sends the confirmation to your account.
2. Open or create a **macOS** theme, then use **Import** and select
   `TokyoNightStorm.palette` (the editor converts it to its own format).
3. Press **Save**. The palette becomes one of your cloud themes and the editor
   shows a `t.me/addtheme/…` link.
4. In Telegram for macOS, go to **Settings → Appearance** and pick
   **Tokyo Night Storm**. Cloud themes appear automatically; you can also open
   the `t.me/addtheme/…` link. Changes are reflected immediately.

To update the theme later, open it at themes.telegram.org, **Import** the
revised palette, and **Save** again — every signed-in client updates.

### Alternative: create it from inside the app

**Settings → Appearance → New Theme** → name it and **Create**, then open it
with **Edit** and choose **Create from File…** (or **Update from File…** if it
already has a palette), select `TokyoNightStorm.palette`, and press **Save**.
This creates the same cloud theme; the web editor is simply the more reliable
route when the in-app picker does not pick up the file.

The palette has `wallpaper = #1A1B26`, so it applies the Tokyo Night Storm chat
background as a solid colour.

## Package contents

- `TokyoNightStorm.tdesktop-theme` — installable Telegram Desktop ZIP package.
- `TokyoNightStorm.palette` — Telegram for macOS palette (upload at
  themes.telegram.org to create the cloud theme).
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
