# AGENTS.md

Notes for AI agents working on this repository. What the layout looks like and how it behaves is in [RECIPE.md](RECIPE.md); when you change behavior, update RECIPE.md too.

## Publishing

This is a layout for the [herdr.dev gallery](https://herdr.dev/gallery/). The repository root mirrors `~/.config/herdr-app` (`layouts/<name>.json` and `mods/<name>/`), plus `RECIPE.md` and `preview.png`. A public repository with the GitHub topic `herdr-layout` shows up in the gallery within the hour. How to write `RECIPE.md` is described under "Layouts and mods other people made" in the `~/.config/herdr-app/AGENTS.md` that Herdr App generates.

Anyone should be able to install it as is, so keep it self-contained. There is no `keys.json`; the layout works with Herdr's default keys.

## Following Herdr's layout

This layout is Herdr's own layout (the shipped `main`) with one change: the Spaces list is the `chrome-tab-groups` mod, which adds Chrome-like tab groups. When Herdr updates `main`, follow it:

1. Read the new entries in Herdr's [CHANGELOG](https://github.com/herdrdev/herdr-app/blob/master/CHANGELOG.md) and compare `~/.config/herdr-app/layouts/main.json` with `layouts/chrome-tab-groups.json`.
2. Copy the new `main.json` whole. Keep only these differences: `preview` points at `layouts/chrome-tab-groups.png`, `cloned_from` records `main` and the Herdr version (`herdr-app --version`), and the `spaces` block's `content` is `{ "mod": "chrome-tab-groups" }`.
3. Check `~/.config/herdr-app/mods/sheet-side/` (the Spaces part in `spaces.js` and `main.js`) for changes to what the Spaces list draws, such as marks, the heading, the search field or the rail, and for options the layout reads with `layoutOptions()`. Mirror them in `mods/chrome-tab-groups/main.js`.
4. Update RECIPE.md, and retake `preview.png` if the look changed.

## Running it while developing

Link the repository into `~/.config/herdr-app/` file by file, so edits show up in the app:

```bash
R=/path/to/herdr-chrome-tab-groups  # where you cloned this repository
ln -sf $R/layouts/chrome-tab-groups.json ~/.config/herdr-app/layouts/chrome-tab-groups.json
ln -sf $R/layouts/chrome-tab-groups.png ~/.config/herdr-app/layouts/chrome-tab-groups.png
M=~/.config/herdr-app/mods/chrome-tab-groups
mkdir -p $M/icons
ln -sf $R/mods/chrome-tab-groups/main.js $M/main.js
ln -sf $R/mods/chrome-tab-groups/mod.json $M/mod.json
cp $R/mods/chrome-tab-groups/icons/*.svg $M/icons/
```

- Don't link `mods/chrome-tab-groups/` or `~/.config/herdr-app/layouts/` as whole directories: a linked mod directory doesn't load its SVGs, and Herdr writes click state (`.state/`) and its shipped layouts into `layouts/`.
- The icons are copies. After adding or renaming an SVG, copy it again and delete the stale one.
- If an edit doesn't show up, `touch -h` the link or restart the app.
- Layout errors go to `~/.config/herdr-app/layout.error`. Switch layouts with `layout.switch` (Cmd+Shift+L) or in Settings.

## Files

### `layouts/chrome-tab-groups.json`

A copy of the shipped `main` (see "Following Herdr's layout"). Shipped layouts (`main`, `terminals`, `win98`) are read-only and overwritten on every start, so edit this one. Only its `spaces` block uses the `chrome-tab-groups` mod; the rest is Herdr's `sheet-side`, `sheet-tabs` and `sheet-pane`.

### `mods/chrome-tab-groups/`

The layout's only mod. Its gotchas are under "Watch out" in RECIPE.md.

- **Views**: `props().view` picks what a copy draws. The layout uses the default `list` (the Spaces list). The mod opens its own popups (`space-menu`, `group-menu`) as more views through `openOverlay`.
- **Marks**: `spaceMark` draws a space's mark the way `sheet-side` does, following `layoutOptions().space_marks` (`color` or `letter`).
- **Groups**: `list` in the saved data holds the groups (id, name, color, folded) and `of` maps spaces to groups. Change them with `changeGroups` (shares the change and writes the file) or `shareGroups` (shares it only; the list writes the file later).
- **Tab tree**: `tabRows` draws one row per tab; a tab with two or more panes gets side-by-side `pill`s. A pill's `×` shows only on the focused pane and on `hoverPane`.
- **Icons**: SVGs live in `icons/`; `ICON(name)` gives `mods/chrome-tab-groups/icons/<name>.svg`.
