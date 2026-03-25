## Locale does not support UTF-8

Add to your shell config (`.bashrc` / `.zshrc`):

```bash
export LC_ALL=en_US.UTF-8
export LANG=en_US.UTF-8
```

[Reference](https://github.com/neovim/neovim/issues/1858#issuecomment-70811623)

## Set Neovim as default editor

In `.bashrc` / `.zshrc`:

```bash
alias vim='nvim'
export EDITOR='nvim'
```

Or on Debian/Ubuntu:

```bash
sudo update-alternatives --install /usr/bin/editor editor /usr/bin/nvim 60
sudo update-alternatives --config editor
```

## Terminal special character support

Check `$TERM` via `echo $TERM`. It should be something like `xterm-256color`, `alacritty`, `xterm-kitty`, or `tmux-256color`.

Test support:

```bash
# Strikethrough
printf "\e[9mstrikethrough\e[0m"

# Undercurl
printf '\e[4:3mUndercurl\n'

# All underline styles
printf "\x1b[58:2::255:0:0m\x1b[4:1msingle\n\x1b[4:2mdouble\n\x1b[4:3mcurly\n\x1b[4:4mdotted\n\x1b[4:5mdashed\n\x1b[0m\n"
```

## Tmux configuration for special characters

Add to `tmux.conf`:

```bash
set -g default-terminal "tmux-256color"
set -sa terminal-overrides ",*-256col*:RGB"

# Strikethrough & Undercurl
set -as terminal-overrides ',xterm*:smxx=\E[9m'
set -as terminal-overrides ',*:Smulx=\E[4::%p1%dm'
set -as terminal-overrides ',*:Setulc=\E[58::2::%p1%{65536}%/%d::%p1%{256}%/%{255}%&%d::%p1%{255}%&%d%;m'
```

## SnipRun error about missing executable

If you see an error about a missing SnipRun executable, run:

```bash
cd ~/.local/share/nvim/lazy/sniprun
bash ./install.sh
```

## How to disable a plugin?

Add the plugin's full name to `settings.disabled_plugins` in `lua/core/settings.lua`:

```lua
settings["disabled_plugins"] = { "Some-User/A-Repo" }
```

Or override in `lua/user/settings.lua`.

## How to change the colorscheme?

Set `settings.colorscheme` in `lua/core/settings.lua`:

```lua
settings["colorscheme"] = "catppuccin-mocha"
```

Valid options: `catppuccin`, `catppuccin-latte`, `catppuccin-mocha`, `catppuccin-frappe`, `catppuccin-macchiato`.

## How to add a new LSP server?

1. Add the server name to `settings.lsp_deps`
2. Create a config file at `lua/modules/configs/completion/servers/{server_name}.lua`
3. Restart Neovim — Mason will install it automatically

## How to disable format on save?

```lua
settings["format_on_save"] = false
```

Or toggle it at runtime with `<A-f>`.
