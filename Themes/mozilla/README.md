# Tokyo Night Storm — Firefox & Thunderbird

A dark theme ported from the [Tokyo Night Storm Chrome theme](https://chromewebstore.google.com/detail/tokyo-night-storm-theme/aakhaadhgkiaeogdahlegpmnmnhllbhm):
deep stormy grays and blues, cyan glows, purple midtones, electric blue accents,
and subtle red pops.

## Palette

| Role                     | Hex       |
|---------------------------|-----------|
| Frame / darkest background | `#1a1b26` |
| Frame (active)              | `#1f2335` |
| Toolbar / selected tab       | `#292e42` |
| Panel background              | `#24283b` |
| Borders / separators           | `#414868` |
| Foreground text                 | `#c0caf5` |
| Secondary text                   | `#a9b1d6` |
| Accent — blue                     | `#7aa2f7` |
| Accent — cyan                      | `#7dcfff` |
| Accent — purple                     | `#bb9af7` |
| Accent — red                         | `#f7768e` |

## Contents

- `firefox-tokyo-night-storm/` — source theme (manifest.json + icons)
- `thunderbird-tokyo-night-storm/` — source theme (manifest.json + icons)
- `tokyo-night-storm-firefox.xpi` — packaged, installable Firefox theme
- `tokyo-night-storm-thunderbird.xpi` — packaged, installable Thunderbird theme

## Install

**Firefox**
1. Open `about:addons`.
2. Drag `tokyo-night-storm-firefox.xpi` onto the page (or use the gear icon →
   "Install Add-on From File…" and pick the file).
3. Confirm the install prompt.

**Thunderbird**
1. Open the menu → Add-ons and Themes (or `about:addons`).
2. Gear icon → "Install Add-on From File…" → select
   `tokyo-night-storm-thunderbird.xpi`.
3. Confirm the install prompt.

Both are unsigned local themes, so Firefox/Thunderbird will install them as
temporary-trusted add-ons without needing AMO signing — no special developer
flags required for drag-and-drop / "install from file".

## Editing

Colors live under `theme.colors` in each `manifest.json`, using the standard
[WebExtension theme color keys](https://developer.mozilla.org/en-US/docs/Mozilla/Add-ons/WebExtensions/manifest.json/theme#colors).
After editing, rebuild the `.xpi` by re-zipping the folder contents
(`manifest.json` + `icons/`) — or just point Firefox/Thunderbird's "Install
Add-on From File" at the folder's `manifest.json` during development via
`about:debugging` → "Load Temporary Add-on".
