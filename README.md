# ghostty — aldo's patches

patched build of [ghostty-org/ghostty](https://github.com/ghostty-org/ghostty).

the [`aldo/patches`](https://github.com/aldosch/ghostty-patches/tree/aldo/patches) branch merges upstream stable tags daily via `ghostty-sync` and builds locally. config lives separately at [aldosch/ghostty](https://github.com/aldosch/ghostty).

**what's changed**

- macos 26 tab bar ui hidden — tabs still work, `gt` (fzf) is the switcher
- `zoom-shared` config option: font size changes apply to all windows, tabs, and splits
- configured `title` is pinned, so osc title changes from fish / opencode are ignored

everything else is upstream.
