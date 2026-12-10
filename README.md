# Firefox Left App Menu

A `userChrome.css` theme for Firefox on Windows that moves the application menu button (the ☰ at the far right of the toolbar) to the far left of the window, as a red-orange **Firefox ▾** button in the spirit of the Firefox 4–28 app button, restyled to fit Firefox's current (Nova) design.

- **Horizontal tabs:** the button sits to the left of the first tab, with a small gap, as a solid block with square corners that fills the tab strip's full height and reaches the window's top and left edges.
- **Vertical tabs:** the button sits at the start of the navigation toolbar, to the left of the sidebar toggle, as a pill shaped like the toolbar's other buttons. It's set in from the window edge so it lines up with the sidebar's buttons below, while the whole full-height corner around it, up to the window edge, stays clickable.
- Red-orange (`#e63f1b`) with a bold white label and arrow, in both light and dark themes (each theme's color can be changed separately). It turns a little lighter on hover and a little darker while pressed or while the menu is open.
- The button's width follows its label, so it stays balanced with Windows fonts.
- Follows Firefox's compact density and the menu bar (when shown, the button moves down with the tab strip).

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
| `--appbutton-font-size` | `1.15em` | Label size (`1em` is Firefox's normal UI text size). |
| `--appbutton-font-weight` | `700` | Label weight (bold). |
| `--appbutton-label-shift` | `-0.05em` | Moves the label up (negative) or down so it looks centered. Segoe UI leaves more room above its letters than below, so an exactly centered label looks a little low. |
| `--appbutton-gap` | `7px` | Space between the label and the arrow. |
| `--appbutton-icon-size` | `14px` | Size of the arrow icon. |
| `--appbutton-padding-inline` | `12px` | Space between the edge of the colored shape and the label / arrow. |
| `--appbutton-space-after` | `6px` | Extra gap between the button and the first tab (horizontal tabs). |
| `--appbutton-bg-light` | `#e63f1b` | Background color with a light Firefox theme. |
| `--appbutton-bg-dark` | `#e63f1b` | Background color with a dark Firefox theme. The brighter `#ff622d` also suits the dark theme (it looks washed out with the light one). |
| `--appbutton-bg` | the light or dark color above | Background color actually used. Set it to a single color to use that with every theme. |
| `--appbutton-bg-hover` | `--appbutton-bg` mixed with 12% white | Hover color. |
| `--appbutton-bg-active` | `--appbutton-bg` mixed with 15% black | Pressed / menu-open color. |
| `--appbutton-fg` | `white` | Label and arrow color. |

With vertical tabs, the pill's gap from the window edge comes from Firefox's own toolbar spacing (`--toolbar-start-edge-padding`); to change it, edit `--appbutton-shape-inset-start` in section 2b of the file.

The light or dark color follows Firefox's active theme (Extensions and Themes → Themes): with the default System theme it follows Windows' light/dark setting, and with the Light or Dark theme it follows that theme. The hover and pressed colors are worked out from `--appbutton-bg`, so they follow the theme too.

## How it works

- CSS can't move an element to a different parent, so with horizontal tabs the real menu button stays in the navigation toolbar and is drawn over the start of the tab strip with `position: fixed`. CSS anchor positioning ties its edges to the tab strip (top and bottom) and to an empty spacer at the start of the tab strip (left and right), so the tabs make room and the button follows the tab strip if it moves.
- That spacer's width comes from an invisible copy of the button's label and padding, so it always matches the button.
- With vertical tabs, Firefox hides the tab strip, and the button is simply reordered to the front of the navigation toolbar.
- The button always fills its full-height area, so all of it is clickable and the menu opens from the bar's bottom edge. The colored shape is a layer drawn behind the label: edge to edge with horizontal tabs, and inset to a pill with vertical tabs. Moving the pill away from the window edge only moves that layer, not the clickable area.
- Firefox anchors the app menu to the button's inner badge stack and lines the menu up with its right edge. Giving that element `direction: rtl` makes Firefox line the menu up with the left edge instead.

## Notes

- Built against Firefox 162 (the Nova design). Firefox updates can change the toolbar's structure, which can break `userChrome.css` themes.
- With vertical tabs, the sidebar toggle no longer lines up with the sidebar icons below it, because the button now comes before it.
- In a restored (not maximized) window, the button takes the place of the small window-drag area to the left of the tabs.
