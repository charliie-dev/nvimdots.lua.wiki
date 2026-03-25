The `<leader>` key is set to `,` (comma), defined in `lua/core/init.lua`.

Keymaps are organized by category in `lua/keymap/`. Plugin keymaps use native `vim.keymap.set`. Press `<leader>` and wait for [which-key.nvim](https://github.com/folke/which-key.nvim) to show available bindings.

## General

| Shortcut | Mode | Description |
|----------|------|-------------|
| `<C-s>` | Normal/Insert | Save file |
| `<C-q>` | Normal/Insert | Save and quit |
| `<A-S-q>` | Normal | Force quit |
| `<Esc>` | Normal | Clear search highlight |
| `<C-a>` | Normal/Visual | Select all |
| `<S-Tab>` | Normal | Toggle code fold |
| `<leader>o` | Normal | Toggle spell check |
| `Y` | Normal | Yank text to EOL |
| `D` | Normal | Delete text to EOL |
| `J` | Normal | Join next line (cursor stays) |
| `n` / `N` | Normal | Next / Prev search result (centered) |
| `+` / `-` | Normal | Increment / Decrement |
| `J` | Visual | Move selected lines down |
| `K` | Visual | Move selected lines up |
| `<` / `>` | Visual | Decrease/Increase indent (stays in visual) |

### Insert Mode

| Shortcut | Mode | Description |
|----------|------|-------------|
| `<C-b>` | Insert | Move cursor left |
| `<C-a>` | Insert | Move cursor to line start |
| `<C-u>` | Insert | Delete previous block |

### Command Mode

| Shortcut | Mode | Description |
|----------|------|-------------|
| `<C-b>` / `<C-f>` | Command | Left / Right |
| `<C-a>` / `<C-e>` | Command | Home / End |
| `<C-d>` / `<C-h>` | Command | Delete / Backspace |
| `<C-t>` | Command | Complete current file path |

## Window & Buffer Navigation

| Shortcut | Mode | Description |
|----------|------|-------------|
| `<C-h/j/k/l>` | Normal | Focus split (smart-splits) |
| `<A-h/j/k/l>` | Normal | Resize split (smart-splits) |
| `<leader>Wh/j/k/l` | Normal | Swap window position |
| `<A-i>` / `<A-o>` | Normal | Next / Prev buffer |
| `<A-S-i>` / `<A-S-o>` | Normal | Move buffer right / left |
| `<A-1>` to `<A-9>` | Normal | Go to buffer 1-9 |
| `<A-q>` | Normal | Close current buffer |
| `<leader>bn` | Normal | New buffer |
| `<leader>be` | Normal | Sort buffers by extension |
| `<leader>bd` | Normal | Sort buffers by directory |
| `tn` / `tk` / `tj` / `to` | Normal | Tab: new / next / prev / only |

## Picker (snacks.picker)

| Shortcut | Mode | Description |
|----------|------|-------------|
| `<C-p>` | Normal | Command panel |
| `<leader>ff` | Normal | Find files (smart) |
| `<leader>fb` | Normal | Find buffers |
| `<leader>fp` | Normal | Live grep |
| `<leader>fs` | Visual | Grep visual selection |
| `<leader>fr` | Normal | Resume last search |
| `<leader>fgb` | Normal | Git branches |
| `<leader>fgc` | Normal | Git commits |
| `<leader>fgs` | Normal | Git status |
| `<leader>fgS` | Normal | Git search log content |
| `<leader>fgd` | Normal | Git diff current file |
| `<leader>fds` | Normal | Find sessions |
| `<leader>fdp` | Normal | Find projects |
| `<leader>fmc` | Normal | Colorschemes |
| `<leader>fmu` | Normal | Undo history |

## LSP

These keymaps are only active in buffers with LSP attached. Defined in `lua/keymap/completion.lua`.

| Shortcut | Mode | Description |
|----------|------|-------------|
| `K` | Normal | Hover doc (Lspsaga) |
| `gd` | Normal | Peek definition (Lspsaga) |
| `gD` | Normal | Go to definition (Lspsaga) |
| `gDC` | Normal | Go to declaration |
| `gT` | Normal | Go to type definition |
| `gh` | Normal | Show references (snacks.picker) |
| `gm` | Normal | Show implementations (snacks.picker) |
| `gs` | Normal | Signature help |
| `gra` | Normal/Visual | Code action (Lspsaga) |
| `grn` | Normal | Rename in file (Lspsaga) |
| `grN` | Normal | Rename in project (Lspsaga) |
| `g[` / `g]` | Normal | Prev / Next diagnostic |
| `go` | Normal | Toggle symbol outline (Trouble) |
| `gto` | Normal | Document symbols (snacks.picker) |
| `gci` / `gco` | Normal | Incoming / Outgoing calls |
| `<leader>li` | Normal | LSP info |
| `<leader>lr` | Normal | LSP restart |
| `<leader>lx` | Normal | Line diagnostics |
| `<leader>lv` | Normal | Toggle virtual lines |
| `<leader>lh` | Normal | Toggle inlay hints |
| `<A-f>` | Normal | Toggle format on save |
| `<A-S-f>` | Normal | Format buffer manually |

## Diagnostics (Trouble)

| Shortcut | Mode | Description |
|----------|------|-------------|
| `gt` | Normal | Toggle trouble list |
| `<leader>lw` | Normal | Workspace diagnostics |
| `<leader>lp` | Normal | Project diagnostics |
| `<leader>ld` | Normal | Document diagnostics |

## Git

| Shortcut | Mode | Description |
|----------|------|-------------|
| `<leader>gG` | Normal | Open git-fugitive |
| `gps` / `gpl` | Normal | Git push / pull |
| `<leader>gd` / `<leader>gD` | Normal | Open / Close diffview |
| `lg` | Normal | Toggle lazygit |
| `]g` / `[g` | Normal | Next / Prev git hunk |
| `<leader>gs` | Normal/Visual | Stage hunk |
| `<leader>gr` | Normal/Visual | Reset hunk |
| `<leader>gR` | Normal | Reset buffer |
| `<leader>gp` | Normal | Preview hunk |
| `<leader>gb` | Normal | Blame line |
| `ih` | Visual/Operator | Select git hunk (text object) |

## Terminal

| Shortcut | Mode | Description |
|----------|------|-------------|
| `<C-\>` | Normal/Insert/Terminal | Toggle horizontal terminal |
| `<A-d>` | Normal/Insert/Terminal | Toggle floating terminal |
| `<Esc><Esc>` | Terminal | Exit terminal mode |
| `<C-w>h/j/k/l` | Terminal | Focus split from terminal |
| `bt` | Normal | Toggle btop |
| `lzd` | Normal | Toggle lazydocker |
| `nvsmi` | Normal | Toggle nvidia-smi |
| `yz` | Normal | Toggle yazi |

## Session

| Shortcut | Mode | Description |
|----------|------|-------------|
| `<leader>ss` | Normal | Save session |
| `<leader>sl` | Normal | Load session |
| `<leader>sd` | Normal | Delete session |

## Search & Replace

| Shortcut | Mode | Description |
|----------|------|-------------|
| `<leader>Ss` | Normal | Open search & replace panel |
| `<leader>Sp` | Normal/Visual | Search & replace current word (project) |
| `<leader>Sf` | Normal | Search & replace current word (file) |

## Flash (Motion)

| Shortcut | Mode | Description |
|----------|------|-------------|
| `s` | Normal/Visual/Operator | Flash jump |
| `S` | Normal/Visual/Operator | Flash treesitter |
| `r` | Operator | Flash remote |
| `R` | Operator/Visual | Flash treesitter search |
| `<C-s>` | Command | Toggle Flash in search |

## Treesitter Text Objects

| Shortcut | Mode | Description |
|----------|------|-------------|
| `af` / `if` | Visual/Operator | Select function outer/inner |
| `ac` / `ic` | Visual/Operator | Select class outer/inner |
| `<leader>a` / `<leader>A` | Normal | Swap next parameter inner/outer |
| `][` / `]]` | Normal/Visual/Operator | Next function start/end |
| `[[` / `[]` | Normal/Visual/Operator | Prev function start/end |
| `]m` / `]M` | Normal/Visual/Operator | Next class start/end |
| `[m` / `[M` | Normal/Visual/Operator | Prev class start/end |
| `;` | Normal/Visual/Operator | Repeat last move |

## Debug (DAP)

| Shortcut | Mode | Description |
|----------|------|-------------|
| `<F6>` | Normal | Run / Continue |
| `<F7>` | Normal | Terminate |
| `<F8>` | Normal | Toggle breakpoint |
| `<F9>` | Normal | Step into |
| `<F10>` | Normal | Step out |
| `<F11>` | Normal | Step over |
| `<leader>db` | Normal | Set conditional breakpoint |
| `<leader>dc` | Normal | Run to cursor |
| `<leader>dl` | Normal | Run last |
| `<leader>do` | Normal | Open REPL |

## Tool Runner (Overseer)

| Shortcut | Mode | Description |
|----------|------|-------------|
| `<leader>or` | Normal | Run task |
| `<leader>ot` | Normal | Toggle task list |
| `<leader>oa` | Normal | Quick action |
| `<leader>oi` | Normal | Info |

## Code Runner (SnipRun)

| Shortcut | Mode | Description |
|----------|------|-------------|
| `<leader>r` | Normal | Run code by file |
| `<leader>r` | Visual | Run code by range |

## Dial (Increment/Decrement)

| Shortcut | Mode | Description |
|----------|------|-------------|
| `<leader>=` | Normal/Visual | Increment |
| `<leader>-` | Normal/Visual | Decrement |

## Misc

| Shortcut | Mode | Description |
|----------|------|-------------|
| `<leader><leader>x` | Normal | chmod +x current file |
| `<C-n>` | Normal | Toggle sidebar (edgy) |
| `<F1>` | Normal | Toggle markview (in-buffer markdown) |
| `<F12>` | Normal | Toggle markdown preview (browser) |
| `<A-s>` | Normal | Save file using sudo |

## Package Manager (lazy.nvim)

| Shortcut | Mode | Description |
|----------|------|-------------|
| `<leader>ph` | Normal | Show lazy.nvim |
| `<leader>ps` | Normal | Sync |
| `<leader>pu` | Normal | Update |
| `<leader>pi` | Normal | Install |
| `<leader>pl` | Normal | Log |
| `<leader>pc` | Normal | Check |
| `<leader>pd` | Normal | Debug |
| `<leader>pp` | Normal | Profile |
| `<leader>pr` | Normal | Restore |
| `<leader>px` | Normal | Clean |
