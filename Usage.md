## Installation

```bash
git clone https://github.com/charliie-dev/nvimdots.lua.git ~/.config/nvim
nvim
```

On first launch, [lazy.nvim](https://github.com/folke/lazy.nvim) will bootstrap itself and install all plugins. Mason will then install configured LSP servers, formatters, linters, and DAP adapters.

## Configuration

### Settings (`lua/core/settings.lua`)

All user-configurable settings are centralized here. Key settings:

| Setting | Default | Description |
|---------|---------|-------------|
| `use_ssh` | `false` | Use SSH for plugin/parser downloads |
| `format_on_save` | `true` | Auto-format on save |
| `format_timeout` | `500` | Format timeout in ms |
| `format_notify` | `true` | Show format notification |
| `format_modifications_only` | `false` | Only format changed lines (git hunks) |
| `formatter_block_list` | `{ lua = false }` | Filetypes to skip LSP formatting (set value to `true` to block) |
| `format_disabled_dirs` | `{}` | Directories where format-on-save is disabled |
| `diagnostics_virtual_lines` | `true` | Show virtual lines for diagnostics |
| `diagnostics_level` | `"HINT"` | Minimum diagnostic severity level (`"ERROR"`, `"WARN"`, `"INFO"`, `"HINT"`) |
| `disabled_plugins` | `{}` | Plugins to disable (e.g., `"Some-User/A-Repo"`) |
| `colorscheme` | `"catppuccin"` | Colorscheme variant |
| `transparent_background` | `true` | Transparent background |
| `background` | `"dark"` | Background mode (`"dark"` or `"light"`) |
| `external_browser` | `"chrome-cli open"` | Command for opening external URLs (Linux only) |
| `lsp_inlayhints` | `false` | Enable LSP inlay hints |
| `palette_overwrite` | `{}` | Override color palette |
| `lsp_deps` | `[...]` | LSP servers to install via Mason |
| `external_lsp_deps` | `{nixd, nil_ls}` | LSPs installed outside Mason |
| `formatter_deps` | `[...]` | Formatters to install via Mason |
| `linter_deps` | `[...]` | Linters to install via Mason |
| `dap_deps` | `[...]` | DAP adapters to install via Mason |
| `treesitter_deps` | `[...]` | Treesitter parsers to install |
| `dashboard_image` | ASCII art | Dashboard startup image |

### User Overrides (`lua/user/`)

Create an optional `lua/user/` directory for personal customizations that won't conflict with upstream updates:

```
lua/user/
├── settings.lua              # Override any settings from core/settings.lua
├── plugins/
│   └── *.lua                 # Additional plugin specs (auto-merged)
├── configs/
│   └── *.lua                 # Override plugin configurations
└── keymap/
    ├── init.lua              # Override keymaps (returns list of {mode, lhs, rhs, opts})
    └── lsp.lua               # Override LSP keymaps (exports M.lsp(buf))
```

#### Example: Override Settings

```lua
-- lua/user/settings.lua
local settings = {}
settings["colorscheme"] = "catppuccin-mocha"
settings["format_on_save"] = false
settings["lsp_deps"] = { "lua_ls", "pyright", "ts_ls" }
return settings
```

#### Example: Add Plugins

```lua
-- lua/user/plugins/my-plugins.lua
local plugins = {}
plugins["github/copilot.vim"] = {
    lazy = true,
    cmd = "Copilot",
}
return plugins
```

#### Example: Override Keymaps

```lua
-- lua/user/keymap/init.lua
return {
    { "n", "<leader>ff", "<Cmd>SomeOtherCommand<CR>", { desc = "My custom find" } },
}
```

## Architecture

### Initialization Flow

1. `init.lua` → checks `vim.g.vscode`, loads `home-manager.lua` (NixOS), requires `core`
2. `lua/core/init.lua` → creates directories, sets leader (`,`), configures clipboard/shell, loads options → events → plugins → keymaps
3. `lua/core/pack.lua` → bootstraps lazy.nvim, loads plugin specs from `modules/plugins/*.lua`

### Directory Structure

```txt
lua/
├── core/                 # Core config (init, options, events, settings, pack)
├── keymap/               # Keymaps organized by category (native vim.keymap.set)
│   ├── init.lua          # Package manager keymaps + requires all categories
│   ├── viewport.lua      # Buffer, window, tab keymaps
│   ├── edit.lua           # Editing, motion, text objects, session
│   ├── lsp.lua            # LSP, trouble, formatter keymaps
│   ├── git.lua            # Gitsigns, diffview, git picker
│   ├── fuzzy.lua          # Snacks.nvim picker keymaps
│   ├── debug.lua          # DAP keymaps
│   ├── terminal.lua       # Terminal, TUI tools (lazygit, btop, yazi)
│   ├── tool.lua           # Overseer, sniprun, sidebar, markview
│   └── helpers.lua        # Keymap utility functions
└── modules/
    ├── plugins/          # lazy.nvim plugin specs by category
    │   ├── completion.lua
    │   ├── editor.lua
    │   ├── tool.lua
    │   ├── ui.lua
    │   └── lang.lua
    ├── configs/          # Plugin configuration functions
    │   ├── completion/
    │   │   └── servers/  # Per-LSP server configurations
    │   ├── editor/
    │   ├── tool/
    │   ├── ui/
    │   └── lang/
    └── utils/            # Utilities (icons, palette, config extension, keymap helpers)
```

### Adding a New Plugin

1. Add spec to `lua/modules/plugins/{category}.lua`
2. Create config at `lua/modules/configs/{category}/{plugin}.lua`
3. Add keymaps to `lua/keymap/{category}.lua`
4. For LSP servers: add to `settings.lsp_deps` and create server config in `configs/completion/servers/`

### Adding a New LSP Server

1. Add server name to `settings.lsp_deps` in `lua/core/settings.lua`
2. Create server config at `lua/modules/configs/completion/servers/{server_name}.lua`
3. The server will be auto-installed by Mason and configured by lspconfig on next launch

## VSCode Integration

When `vim.g.vscode` is set (running inside VSCode with the Neovim extension), the full configuration is skipped. Only basic settings are loaded.
