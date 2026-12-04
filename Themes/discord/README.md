# Tokyo Night Storm — Discord

A dark [BetterDiscord](https://betterdiscord.app/) theme built on the Tokyo Night
Storm palette: deep stormy grays and blues, cyan glows, purple midtones,
electric blue accents, and subtle red pops.

## Palette

| Role                        | Hex       |
|-----------------------------|-----------|
| Deepest background           | `#16161e` |
| Base background              | `#1a1b26` |
| Panel / secondary surface    | `#1f2335` |
| Surface                      | `#24283b` |
| Surface highlight            | `#292e42` |
| Borders / separators         | `#414868` |
| Comments / muted text        | `#565f89` |
| Foreground text              | `#c0caf5` |
| Secondary text               | `#a9b1d6` |
| Accent — blue                | `#7aa2f7` |
| Accent — cyan                | `#7dcfff` |
| Accent — purple              | `#bb9af7` |
| Accent — red                 | `#f7768e` |
| Accent — green               | `#9ece6a` |
| Accent — orange              | `#ff9e64` |
| Accent — yellow              | `#e0af68` |

## Contents

- `tokyo-night-storm.theme.css` — the theme (BetterDiscord `.theme.css` format)

## Install

### BetterDiscord

1. Install [BetterDiscord](https://betterdiscord.app/) if you haven't already.
2. Open Discord → **User Settings** → **BetterDiscord** → **Themes**.
3. Click **Open Themes Folder**.
4. Copy `tokyo-night-storm.theme.css` into that folder (you can drop it in a
   subfolder — BetterDiscord scans one level down too).
5. Back in Discord, toggle **Tokyo Night Storm** on.

### Vencord / Replugged

Both load BetterDiscord-style `.theme.css` files. Point their *Themes* /
*Local Themes* setting at this folder, or paste the file's contents into a
local theme.

## Editing

All colors are defined once as `--tns-*` custom properties at the top of the
file, then mapped onto Discord's own design tokens. To retune the theme, change
the palette block — the rest of the file follows automatically.

The theme sets both the legacy Discord variables (`--background-primary`,
`--text-normal`, `--brand-experiment`, …) and the newer
`--bg-*` / `--text-*` / `--border-*` / `--interactive-*` tokens, so it degrades
gracefully as Discord renames things. A small number of `[class*="…"]`
attribute selectors handle spots that are hard-coded in the client; those may
need refreshing after large Discord redesigns.
