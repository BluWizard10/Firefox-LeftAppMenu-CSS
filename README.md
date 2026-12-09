# Firefox Left App Menu

A `userChrome.css` theme for Firefox on Windows that moves the application menu button (the ☰ at the far right of the toolbar) to the far left of the window, as a full-height **Firefox ▾** button in the spirit of the Firefox 4–28 app button, restyled to fit Firefox's current (Nova) design.

- **Horizontal tabs:** the button sits to the left of the first tab.
- **Vertical tabs:** the button sits at the start of the navigation toolbar, to the left of the sidebar toggle.
- No fill at rest. On hover, the highlight has the same shape, spacing and color as a tab, while the whole full-height area stays clickable.
- The label and arrow are spaced like a tab's contents, and the button's width follows its label, so it stays balanced with Windows fonts.
- Follows Firefox's light/dark theme, compact density, and the menu bar (when shown, the button moves down with the tab strip).

![Preview](docs/assets/LeftAppMenu-Default.png)

## Requirements

- **Windows.** This theme is not intended for macOS, which has its own system
  menu bar.
- **Firefox 147 or newer.** The theme uses CSS anchor positioning, which
  Firefox enabled by default in version 147. On older versions the whole theme
  is skipped and the normal ☰ button stays where it is.

## Installation

1. Open `about:config`, search for `toolkit.legacyUserProfileCustomizations.stylesheets` and set it to `true` (Firefox ignores `userChrome.css` until this is turned on.)
2. Open `about:support` and, next to **Profile Folder**, click **Open Folder**.
3. In the profile folder, create a folder named `chrome` if there isn't one.
4. Copy `userChrome.css` into that `chrome` folder. If you already have a `userChrome.css`, paste this file's contents at the end of yours instead.
5. Restart Firefox.

To uninstall, delete the file (or remove the pasted section) and restart Firefox.

## Customization

Change these variables at the top of `userChrome.css`:

| Variable | Default | What it does |
|---|---|---|
| `--appbutton-label` | `"Firefox"` | Text on the button. |
| `--appbutton-gap` | `7px` | Space between the label and the arrow. |
| `--appbutton-icon-size` | `12px` | Size of the arrow icon. |
| `--appbutton-padding-inline` | tab inset + `--tab-padding-inline` | Space between the button's edge and its contents. |
| `--appbutton-bg` | `transparent` | Background at rest. |
| `--appbutton-bg-hover` | `--tab-background-color-hover` | Hover highlight color. |
| `--appbutton-bg-active` | `--toolbarbutton-background-color-active` | Pressed / menu-open highlight color. |
| `--appbutton-font-weight` | `600` | Label weight. |

The highlight's shape (`--appbutton-shape-*`) and text colors (`--appbutton-fg*`) are also variables, but their defaults come from Firefox's own tab and toolbar values, so it's usually best to leave them alone.

## How it works

- CSS can't move an element to a different parent, so with horizontal tabs the real menu button stays in the navigation toolbar and is drawn over the start of the tab strip with `position: fixed`. CSS anchor positioning ties its edges to the tab strip (top and bottom) and to an empty spacer at the start of the tab strip (left and right), so the tabs make room and the button follows the tab strip if it moves.
- That spacer's width comes from an invisible copy of the button's label and padding, so it always matches the button.
- With vertical tabs, Firefox hides the tab strip, and the button is simply reordered to the front of the navigation toolbar.
- Firefox anchors the app menu to the button's inner badge stack and lines the menu up with its right edge. Giving that element `direction: rtl` makes Firefox line the menu up with the left edge instead.

## Notes

- Built against Firefox 162 (the Nova design). Firefox updates can change the toolbar's structure, which can break `userChrome.css` themes.
- With vertical tabs, the sidebar toggle no longer lines up with the sidebar icons below it, because the button now comes before it.
- In a restored (not maximized) window, the button takes the place of the small window-drag area to the left of the tabs.
