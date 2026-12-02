# firefox.css

A Firefox `userChrome.css` / `userContent.css` for a quiet, keyboard-first window:
the toolbox hides until you reach for it, the sidebar collapses to a sliver and opens on hover,
the window buttons follow a gruvbox palette, and page scrollbars are hidden.

<p align="center">
<img src="./2023-01-29 09-08-48.gif" alt="the theme in use" />
</p>

## Install
1. In `about:config`, set `toolkit.legacyUserProfileCustomizations.stylesheets` to `true`.
2. Open `about:support`, then *Profile Folder → Open Folder*.
3. Make a `chrome` folder there and copy `userChrome.css` and `userContent.css` into it.
4. Restart Firefox.

## Needs
- a vertical tabs extension, on the right side;
- [Adaptive Tab Bar Color](https://github.com/YS-Wong/Adaptive-Tab-Bar-Color), so the bar takes the page's colour.

## Credits and license
Much of `userChrome.css` (the auto-hiding toolbox and sidebar, the window drag spaces) is adapted
from [MrOtherGuy/firefox-csshacks](https://github.com/MrOtherGuy/firefox-csshacks), which is under the
Mozilla Public License 2.0. This repository is therefore under the same license: [MPL-2.0](LICENSE).
