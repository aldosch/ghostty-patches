# ghostty: aldo's patches

patched build of [ghostty-org/ghostty](https://github.com/ghostty-org/ghostty).

the [`aldo/patches`](https://github.com/aldosch/ghostty-patches/tree/aldo/patches) branch merges upstream stable tags daily via `ghostty-sync` and builds locally. config lives separately at [aldosch/ghostty](https://github.com/aldosch/ghostty).

## what's changed

- macos 26 tab bar ui hidden: tabs still work, `gt` (fzf) is the switcher
- `zoom-shared` config option: font size changes apply to all windows, tabs, and splits
- configured `title` is pinned, so osc title changes from fish / opencode are ignored

everything else is upstream.

## settings that pair with the patches

from the nix-generated config (full config + themes at [aldosch/ghostty](https://github.com/aldosch/ghostty)):

- `zoom-shared = true`: app-wide zoom needs this patch; upstream ignores unknown keys
- `title = " "`: pins a blank title; only the pin patch honors it, upstream lets apps override
- `macos-titlebar-style = tabs`: routes macos 26 through the window class the tab-bar-hide patch modifies
- `ctrl+tab` / `ctrl+shift+tab`: tab cycling, for when you don't need the (hidden) bar
- the look: `theme = dark:aldo-dracula,light:aldo-dracula-light` (follows system appearance), geist mono, generous padding, `background-blur = macos-glass-regular`, window buttons and proxy icon hidden
