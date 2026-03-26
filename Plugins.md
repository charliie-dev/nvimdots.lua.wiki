## Plugin List

All plugins are managed by [lazy.nvim](https://github.com/folke/lazy.nvim) with aggressive lazy loading. Plugin specs are organized in `lua/modules/plugins/` by category.

### UI (`lua/modules/plugins/ui.lua`)

| Plugin | Description | Lazy Loading |
|--------|-------------|--------------|
| [snacks.nvim](https://github.com/folke/snacks.nvim) | Unified UI layer: notifier, bufdelete, scroll, bigfile, dashboard, indent, terminal, lazygit, quickfile, picker | `lazy = false` |
| [bufferline.nvim](https://github.com/akinsho/bufferline.nvim) | Buffer tabs | `BufReadPre`, `BufAdd`, `BufNewFile` |
| [catppuccin](https://github.com/catppuccin/nvim) | Colorscheme (custom fork) | `lazy = false` |
| [gitsigns.nvim](https://github.com/lewis6991/gitsigns.nvim) | Git signs in gutter | `CursorHold`, `CursorHoldI` |
| [lualine.nvim](https://github.com/nvim-lualine/lualine.nvim) | Statusline | `BufReadPost`, `BufAdd`, `BufNewFile` |
| [smart-splits.nvim](https://github.com/mrjones2014/smart-splits.nvim) | Split navigation & resizing | `CursorHold`, `CursorHoldI` |
| [edgy.nvim](https://github.com/folke/edgy.nvim) | Window layout manager (sidebar) | `CursorHold`, `CursorHoldI` |
| [todo-comments.nvim](https://github.com/folke/todo-comments.nvim) | Highlight TODO/FIXME/etc. | `CursorHold`, `CursorHoldI` |
| [nvim-scrollview](https://github.com/dstein64/nvim-scrollview) | Scrollbar | `BufReadPost`, `BufAdd`, `BufNewFile` |

### Completion (`lua/modules/plugins/completion.lua`)

| Plugin | Description | Lazy Loading |
|--------|-------------|--------------|
| [nvim-lspconfig](https://github.com/neovim/nvim-lspconfig) | LSP client configs | `CursorHold`, `CursorHoldI` |
| [mason.nvim](https://github.com/mason-org/mason.nvim) | LSP/DAP/Linter/Formatter installer | dependency |
| [mason-lspconfig.nvim](https://github.com/mason-org/mason-lspconfig.nvim) | Bridge Mason ↔ lspconfig | dependency |
| [lspsaga.nvim](https://github.com/nvimdev/lspsaga.nvim) | LSP UI (hover, rename, code action, diagnostics, peek/goto definition) | `LspAttach` |
| [tiny-inline-diagnostic.nvim](https://github.com/rachartier/tiny-inline-diagnostic.nvim) | Inline diagnostics display | `lazy = false` |
| [conform.nvim](https://github.com/stevearc/conform.nvim) | Formatter framework | `BufWritePre` |
| [nvim-lint](https://github.com/mfussenegger/nvim-lint) | Linter framework | `BufWritePost`, `BufReadPost` |
| [blink.cmp](https://github.com/Saghen/blink.cmp) | Completion engine | `InsertEnter` |
| [LuaSnip](https://github.com/L3MON4D3/LuaSnip) | Snippet engine | dependency of blink.cmp |
| [friendly-snippets](https://github.com/rafamadriz/friendly-snippets) | Snippet collection | dependency of LuaSnip |
| [blink-ripgrep.nvim](https://github.com/mikavilpas/blink-ripgrep.nvim) | Ripgrep completion source | dependency of blink.cmp |
| [blink-cmp-env](https://github.com/bydlw98/blink-cmp-env) | Environment variable completion source | dependency of blink.cmp |
| [blink-cmp-conventional-commits](https://github.com/disrupted/blink-cmp-conventional-commits) | Conventional commits completion source | dependency of blink.cmp |
| [colorful-menu.nvim](https://github.com/xzbdmw/colorful-menu.nvim) | Colorized completion menu | dependency of blink.cmp |
| [schemastore.nvim](https://github.com/b0o/schemastore.nvim) | JSON/YAML schema catalog | dependency |
| [lazydev.nvim](https://github.com/folke/lazydev.nvim) | Lua dev environment for Neovim | `ft = "lua"` |
| [wezterm-types](https://github.com/gonstoll/wezterm-types) | WezTerm type definitions | dependency of lazydev |
| [luvit-meta](https://github.com/Bilal2453/luvit-meta) | Luvit type definitions | dependency of lazydev |

### Editor (`lua/modules/plugins/editor.lua`)

| Plugin | Description | Lazy Loading |
|--------|-------------|--------------|
| [diffview.nvim](https://github.com/sindrets/diffview.nvim) | Git diff viewer | `cmd` |
| [mini.align](https://github.com/echasnovski/mini.align) | Align text | `CursorHold`, `CursorHoldI` |
| [mini.cursorword](https://github.com/echasnovski/mini.cursorword) | Highlight word under cursor | `BufReadPost`, `BufAdd`, `BufNewFile` |
| [mini.surround](https://github.com/echasnovski/mini.surround) | Surround operations | `CursorHold`, `CursorHoldI` |
| [flash.nvim](https://github.com/folke/flash.nvim) | Motion/jump plugin | `CursorHold`, `CursorHoldI` |
| [neogen](https://github.com/danymat/neogen) | Docstring generator | `cmd` |
| [persisted.nvim](https://github.com/olimorris/persisted.nvim) | Session management | `cmd` |
| [suda.vim](https://github.com/lambdalisue/suda.vim) | Sudo read/write | `cmd` |
| [nvim-highlight-colors](https://github.com/brenoprata10/nvim-highlight-colors) | Color highlighter | `CursorHold`, `CursorHoldI` |
| [grug-far.nvim](https://github.com/MagicDuck/grug-far.nvim) | Search & replace | `cmd` |
| [otter.nvim](https://github.com/jmbuhr/otter.nvim) | Embedded language support | `autocmd` (`toml`) |
| [smart-paste.nvim](https://github.com/nemanjamalesija/smart-paste.nvim) | Smart paste with indentation | `CursorHold`, `CursorHoldI` |
| [nvim-treesitter](https://github.com/nvim-treesitter/nvim-treesitter) | Syntax parsing | `lazy = false` |
| [nvim-treesitter-textobjects](https://github.com/nvim-treesitter/nvim-treesitter-textobjects) | Treesitter text objects | dependency |
| [nvim-ts-autotag](https://github.com/windwp/nvim-ts-autotag) | Auto close/rename HTML tags | dependency |
| [rainbow-delimiters.nvim](https://github.com/hiphish/rainbow-delimiters.nvim) | Rainbow brackets | dependency |
| [nvim-treesitter-context](https://github.com/nvim-treesitter/nvim-treesitter-context) | Sticky function context | dependency |
| [hmts.nvim](https://github.com/calops/hmts.nvim) | Home Manager nix embedded language highlighting | `ft = "nix"` (dependency) |
| [gh-actions.nvim](https://github.com/Hdoc1509/gh-actions.nvim) | GitHub Actions expression highlighting | dependency |
| [mini.ai](https://github.com/echasnovski/mini.ai) | Extended text objects | dependency |

### Tool (`lua/modules/plugins/tool.lua`)

| Plugin | Description | Lazy Loading |
|--------|-------------|--------------|
| [dial.nvim](https://github.com/monaqa/dial.nvim) | Enhanced increment/decrement | `CursorHold`, `CursorHoldI` |
| [vim-fugitive](https://github.com/tpope/vim-fugitive) | Git commands | `cmd` |
| [dropbar.nvim](https://github.com/Bekaboo/dropbar.nvim) | Winbar breadcrumbs | `lazy = false` |
| [oil.nvim](https://github.com/stevearc/oil.nvim) | File explorer as buffer | `cmd` |
| [sniprun](https://github.com/michaelb/sniprun) | Run code snippets | `cmd` |
| [overseer.nvim](https://github.com/stevearc/overseer.nvim) | Task runner | `cmd` |
| [trouble.nvim](https://github.com/folke/trouble.nvim) | Diagnostics list | `cmd` |
| [which-key.nvim](https://github.com/folke/which-key.nvim) | Keymap hints | `CursorHold`, `CursorHoldI` |
| [yazi.nvim](https://github.com/mikavilpas/yazi.nvim) | Yazi file manager integration | `cmd` |
| [advanced-git-search.nvim](https://github.com/aaronhallaert/advanced-git-search.nvim) | Git log/diff search (snacks backend) | `cmd` |
| [nvim-dap](https://github.com/mfussenegger/nvim-dap) | Debug Adapter Protocol | `cmd` |
| [mason-nvim-dap.nvim](https://github.com/jay-babu/mason-nvim-dap.nvim) | Bridge Mason ↔ DAP | dependency |
| [nvim-dap-ui](https://github.com/rcarriga/nvim-dap-ui) | DAP UI | dependency |
| [nvim-nio](https://github.com/nvim-neotest/nvim-nio) | Async IO library | dependency of nvim-dap-ui |
| [sops.nvim](https://github.com/trixnz/sops.nvim) | Transparent SOPS file encrypt/decrypt | `lazy = false` |

### Lang (`lua/modules/plugins/lang.lua`)

| Plugin | Description | Lazy Loading |
|--------|-------------|--------------|
| [nvim-bqf](https://github.com/kevinhwang91/nvim-bqf) | Better quickfix (requires fzf + quicker.nvim) | `ft = "qf"` |
| [quicker.nvim](https://github.com/stevearc/quicker.nvim) | Quickfix toggle & context expand/collapse | dependency of nvim-bqf |
| [go.nvim](https://github.com/ray-x/go.nvim) | Go development (+ guihua.lua) | `ft = {"go", "gomod", "gosum"}` |
| [bullets.vim](https://github.com/bullets-vim/bullets.vim) | Auto bullets in markdown | `ft = {"markdown", "text", "gitcommit"}` |
| [markview.nvim](https://github.com/OXY2DEV/markview.nvim) | Markdown rendering in buffer | `ft = {"markdown", "Avante", "codecompanion"}` |
| [markdown-preview.nvim](https://github.com/iamcco/markdown-preview.nvim) | Markdown preview in browser | `ft = "markdown"` |
| [vimtex](https://github.com/lervag/vimtex) | LaTeX support | `ft = "tex"` |
| [python-copy-reference.vim](https://github.com/ranelpadon/python-copy-reference.vim) | Copy Python references | `ft = "python"` |
| [log-highlight.nvim](https://github.com/fei6409/log-highlight.nvim) | Log file highlighting | `ft = "log"` |
