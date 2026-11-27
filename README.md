# Neovim config

Personal Neovim configuration. Plugins are managed with the built-in
`vim.pack` plugin manager: each `plugin/*.lua` file declares its plugins
with `vim.pack.add()`, and versions are pinned in `nvim-pack-lock.json`.

Requires Neovim 0.12+ (for `vim.pack`).

## Install

```bash
git clone <this-repo> ~/.config/nvim
nvim   # vim.pack installs the plugins on first start
```

## Icons: Nerd Font setup

The file tree (nvim-tree) shows file and folder icons via
`nvim-web-devicons`. These icons are glyphs in the Unicode Private Use
Area (e.g. `U+E5FF` for a folder), which only **Nerd Fonts** contain.
The **terminal** draws every character, so the font must be installed
on the system and set as the terminal font. Neovim itself has no font
setting. Without it, icons show up as boxes or `?`.

These steps are outside this repo and must be repeated on every new
machine.

### 1. Download and install the font (per user, no root)

```bash
mkdir -p ~/.local/share/fonts
cd /tmp
curl -LO https://github.com/ryanoasis/nerd-fonts/releases/latest/download/JetBrainsMono.zip
unzip -o JetBrainsMono.zip -d ~/.local/share/fonts '*.ttf'
rm JetBrainsMono.zip
```

### 2. Refresh the font cache and verify

```bash
fc-cache -fv
fc-list | grep -i "JetBrainsMono Nerd Font"
fc-match "JetBrainsMono Nerd Font"   # → JetBrainsMonoNerdFont-Regular.ttf
```

### 3. Set the terminal font

Alacritty (`~/.config/alacritty/alacritty.toml`):

```toml
[font]
size = 11.0

[font.normal]
family = "JetBrainsMono Nerd Font"
style = "Regular"
```

Restart the terminal afterwards.

- The family name must match exactly what `fc-list` prints.
- `JetBrainsMono Nerd Font Mono` is the strictly single-width variant.
  Use it if icons overlap the next character.

### 4. Check the terminal renders the glyphs

```bash
echo -e "  "   # should show folder, folder, Rust icons
```

- The locale must be UTF-8 (`locale` → `LANG=en_US.UTF-8` or similar).
- Check inside tmux too: if icons show in the terminal but not in tmux,
  start it with `tmux -u`.

### 5. Neovim side (already in this repo)

- `plugin/nvim-tree.nvim.lua` loads `nvim-web-devicons` together with
  `nvim-tree.lua`. nvim-tree finds it automatically, so no icon settings
  are needed.
- `lua/options.lua` sets `vim.opt.termguicolors = true`, which gives
  the icons their colours.

Verify inside Neovim:

```vim
:checkhealth nvim-web-devicons
:NvimTreeOpen
```
