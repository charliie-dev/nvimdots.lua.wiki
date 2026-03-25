The `<leader>` key is set to `,` (comma), defined in `lua/core/init.lua`.

Keymaps are organized by **semantic category** in `lua/keymap/`, each file owning a distinct domain. Press `<leader>` and wait for [which-key.nvim](https://github.com/folke/which-key.nvim) to show available bindings.

| File | Category | Scope |
|------|----------|-------|
| `init.lua` | package | lazy.nvim keymaps + requires all other files |
| `viewport.lua` | buffer, window, tab | Viewport management |
| `edit.lua` | edit, session | Editing, motion, text objects, search & replace, session |
| `lsp.lua` | lsp, formatter | LSP keymaps (buffer-attached), trouble diagnostics, formatter |
| `git.lua` | git | Gitsigns (buffer-attached), diffview, git picker |
| `fuzzy.lua` | find | snacks.nvim picker |
| `debug.lua` | debug | DAP |
| `terminal.lua` | terminal | Terminals, TUI tools (lazygit, btop, yazi) |
| `tool.lua` | tool | Overseer, sniprun, sidebar, markview |
| `helpers.lua` | -- | Shared utility functions |

---

## Package (`init.lua`)

| Shortcut | Mode | Description |
|----------|------|-------------|
| `<leader>ph` | n | Show lazy.nvim |
| `<leader>ps` | n | Sync |
| `<leader>pu` | n | Update |
| `<leader>pi` | n | Install |
| `<leader>pl` | n | Log |
| `<leader>pc` | n | Check |
| `<leader>pd` | n | Debug |
| `<leader>pp` | n | Profile |
| `<leader>pr` | n | Restore |
| `<leader>px` | n | Clean |

---

## Viewport (`viewport.lua`)

Buffer, window, and tab management.

### Buffer

| Shortcut | Mode | Description |
|----------|------|-------------|
| `<leader>bn` | n | New buffer |
| `<A-q>` | n | Close current buffer |
| `<A-i>` / `<A-o>` | n | Next / Prev buffer |
| `<A-S-i>` / `<A-S-o>` | n | Move buffer right / left |
| `<A-1>` to `<A-9>` | n | Go to buffer 1-9 |
| `<leader>be` | n | Sort buffers by extension |
| `<leader>bd` | n | Sort buffers by directory |

### Tab

| Shortcut | Mode | Description |
|----------|------|-------------|
| `tn` | n | New tab |
| `tk` / `tj` | n | Next / Prev tab |
| `to` | n | Only keep current tab |

### Window

| Shortcut | Mode | Description |
|----------|------|-------------|
| `<C-h/j/k/l>` | n | Focus split (smart-splits) |
| `<A-h/j/k/l>` | n | Resize split (smart-splits) |
| `<leader>Wh/j/k/l` | n | Swap window position |
| `<C-w>h/j/k/l` | t | Focus split from terminal |

---

## Edit (`edit.lua`)

Editing, motion, text objects, search & replace, and session management.

### Save & Quit

| Shortcut | Mode | Description |
|----------|------|-------------|
| `<C-s>` | n/i | Save file |
| `<C-q>` | n/i | Save and quit |
| `<A-S-q>` | n | Force quit |
| `<A-s>` | n | Save file using sudo (suda.vim) |

### General Editing

| Shortcut | Mode | Description |
|----------|------|-------------|
| `Y` | n | Yank text to EOL |
| `D` | n | Delete text to EOL |
| `J` | n | Join next line (cursor stays) |
| `n` / `N` | n | Next / Prev search result (centered) |
| `<Esc>` | n | Clear search highlight |
| `<S-Tab>` | n | Toggle code fold |
| `+` / `-` | n | Increment / Decrement |
| `<leader>=` / `<leader>-` | n/v | Increment / Decrement (dial.nvim) |
| `<C-a>` | n/x | Select all |
| `<leader><leader>x` | n | chmod +x current file |

### Insert Mode

| Shortcut | Mode | Description |
|----------|------|-------------|
| `<C-u>` | i | Delete previous block |
| `<C-b>` | i | Move cursor left |
| `<C-a>` | i | Move cursor to line start |

### Command Mode

| Shortcut | Mode | Description |
|----------|------|-------------|
| `<C-b>` / `<C-f>` | c | Left / Right |
| `<C-a>` / `<C-e>` | c | Home / End |
| `<C-d>` / `<C-h>` | c | Delete / Backspace |
| `<C-t>` | c | Complete current file path |

### Visual Mode

| Shortcut | Mode | Description |
|----------|------|-------------|
| `J` / `K` | v | Move selected lines down / up |
| `<` / `>` | v | Decrease / Increase indent (stays in visual) |

### Flash (Motion)

| Shortcut | Mode | Description |
|----------|------|-------------|
| `s` | n/x/o | Flash jump |
| `S` | n/x/o | Flash treesitter |
| `r` | o | Flash remote |
| `R` | o/x | Flash treesitter search |
| `<C-s>` | c | Toggle Flash in command-line search |

### Search & Replace (grug-far)

| Shortcut | Mode | Description |
|----------|------|-------------|
| `<leader>Ss` | n | Open search & replace panel |
| `<leader>Sp` | n/v | Search & replace current word (project) |
| `<leader>Sf` | n | Search & replace current word (file) |

### Treesitter Text Objects

| Shortcut | Mode | Description |
|----------|------|-------------|
| `af` / `if` | x/o | Select function outer / inner |
| `ac` / `ic` | x/o | Select class outer / inner |
| `<leader>a` / `<leader>A` | n | Swap parameter forward / backward |
| `][` / `]]` | n/x/o | Next function start / end |
| `[[` / `[]` | n/x/o | Prev function start / end |
| `]m` / `]M` | n/x/o | Next class start / end |
| `[m` / `[M` | n/x/o | Prev class start / end |
| `;` | n/x/o | Repeat last move |

### Session (persisted.nvim)

| Shortcut | Mode | Description |
|----------|------|-------------|
| `<leader>ss` | n | Save session |
| `<leader>sl` | n | Load session |
| `<leader>sd` | n | Delete session |

---

## LSP (`lsp.lua`)

LSP keymaps inside `M.lsp(buf)` are **only active in buffers with LSP attached**. Trouble and formatter keymaps are always available.

### Diagnostics (trouble.nvim)

| Shortcut | Mode | Description |
|----------|------|-------------|
| `gt` | n | Toggle trouble list |
| `<leader>lw` | n | Workspace diagnostics |
| `<leader>lp` | n | Project diagnostics |
| `<leader>ld` | n | Document diagnostics |

### Formatter (conform.nvim)

| Shortcut | Mode | Description |
|----------|------|-------------|
| `<A-f>` | n | Toggle format on save |
| `<A-S-f>` | n | Format buffer manually |

### LSP Navigation (buffer-attached)

| Shortcut | Mode | Description |
|----------|------|-------------|
| `K` | n | Hover doc (Lspsaga) |
| `gd` | n | Peek definition (Lspsaga) |
| `gD` | n | Goto definition (Lspsaga) |
| `gC` | n | Goto declaration |
| `gT` | n | Goto type definition |
| `gh` | n | Show references (snacks.picker) |
| `gm` | n | Show implementations (snacks.picker) |
| `gs` | n | Signature help |
| `go` | n | Toggle symbol outline (Trouble) |
| `g[` / `g]` | n | Prev / Next diagnostic (Lspsaga) |

### LSP Actions (buffer-attached)

| Shortcut | Mode | Description |
|----------|------|-------------|
| `gra` | n/v | Code action (Lspsaga) |
| `grn` | n | Rename in file (Lspsaga) |
| `grN` | n | Rename in project (Lspsaga) |
| `gci` / `gco` | n | Incoming / Outgoing calls (Lspsaga) |

### LSP Settings (buffer-attached)

| Shortcut | Mode | Description |
|----------|------|-------------|
| `<leader>li` | n | LSP info |
| `<leader>lr` | n | LSP restart |
| `<leader>lx` | n | Line diagnostic |
| `<leader>lv` | n | Toggle virtual lines |
| `<leader>lh` | n | Toggle inlay hints |

---

## Git (`git.lua`)

Global git keymaps and buffer-attached gitsigns keymaps (`M.gitsigns(bufnr)`).

### Global

| Shortcut | Mode | Description |
|----------|------|-------------|
| `<leader>gd` / `<leader>gD` | n | Open / Close diffview |
| `<leader>gB` | n | Git branches (snacks.picker) |
| `<leader>gc` | n | Git commits (snacks.picker) |
| `<leader>gS` | n | Git status (snacks.picker) |
| `<leader>gl` | n | Search log content (advanced-git-search) |
| `<leader>gf` | n | Diff current file (advanced-git-search) |

### Gitsigns (buffer-attached)

| Shortcut | Mode | Description |
|----------|------|-------------|
| `]g` / `[g` | n | Next / Prev git hunk |
| `<leader>gs` | n/v | Stage hunk |
| `<leader>gr` | n/v | Reset hunk |
| `<leader>gR` | n | Reset buffer |
| `<leader>gp` | n | Preview hunk |
| `<leader>gb` | n | Blame line |
| `ih` | o/x | Select git hunk (text object) |

---

## Fuzzy Finder (`fuzzy.lua`)

All powered by snacks.nvim picker.

| Shortcut | Mode | Description |
|----------|------|-------------|
| `<leader>ff` | n | Find files (smart) |
| `<leader>fb` | n | Find buffers |
| `<leader>fp` | n | Live grep |
| `<leader>fs` | v | Grep visual selection |
| `<leader>fu` | n | Undo history |
| `<leader>fr` | n | Resume last search |

---

## Terminal (`terminal.lua`)

Terminal management and TUI tool launchers.

| Shortcut | Mode | Description |
|----------|------|-------------|
| `<C-\>` | n/i/t | Toggle horizontal terminal |
| `<A-d>` | n/i/t | Toggle floating terminal |
| `<Esc><Esc>` | t | Exit terminal mode |
| `lg` | n | Toggle lazygit |
| `bt` | n | Toggle btop |
| `lzd` | n | Toggle lazydocker |
| `nvsmi` | n | Toggle nvidia-smi |
| `yz` | n | Toggle yazi |

---

## Tool (`tool.lua`)

Miscellaneous tools: command panel, sidebar, code runner, task runner, markdown.

| Shortcut | Mode | Description |
|----------|------|-------------|
| `<C-p>` | n | Command panel |
| `<C-n>` | n | Toggle sidebar (edgy) |
| `<leader>r` | n | Run code by file (sniprun) |
| `<leader>r` | v | Run code by range (sniprun) |
| `<leader>or` | n | Overseer: run task |
| `<leader>ot` | n | Overseer: toggle task list |
| `<leader>oa` | n | Overseer: quick action |
| `<leader>oi` | n | Overseer: info |
| `<leader>q` | n | Toggle quickfix (quicker.nvim) |
| `<leader>Q` | n | Toggle loclist (quicker.nvim) |
| `<leader>qe` | n | Expand quickfix context |
| `<leader>qc` | n | Collapse quickfix context |
| `<F1>` | n | Toggle markview (in-buffer markdown) |
| `<F12>` | n | Toggle markdown preview (browser) |

---

## Debug (`debug.lua`)

All powered by nvim-dap.

| Shortcut | Mode | Description |
|----------|------|-------------|
| `<F6>` | n | Run / Continue |
| `<F7>` | n | Terminate |
| `<F8>` | n | Toggle breakpoint |
| `<F9>` | n | Step into |
| `<F10>` | n | Step out |
| `<F11>` | n | Step over |
| `<leader>db` | n | Set conditional breakpoint |
| `<leader>dc` | n | Run to cursor |
| `<leader>dl` | n | Run last |
| `<leader>do` | n | Open REPL |
