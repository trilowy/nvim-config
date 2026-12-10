# Neovim configuration

## Installation

Requires neovim >= 0.12

To migrate from 0.11, delete `~/.local/share/nvim/lazy/` directory.

Requires dependencies:
- make
- git
- fd
- ripgrep

To clone with:
```sh
git clone git@github.com:trilowy/nvim-config.git ~/.config/nvim/
```


## Keymaps

Note: `<leader>` is `space` in this configuration.

### General

- `<leader>w` - [w]rite buffer
- `<leader>c` - [c]lose buffer
- `<leader>d` - close all buffers except current one
- `]q` - next [q]uickfix
- `[q` - previous [q]uickfix
- `gd` - LSP: [g]oto [d]efinition
- `gr` - LSP: [g]oto [r]eferences
- `gI` - LSP: [g]oto [I]mplementation
- `gD` - LSP: [g]oto [D]eclaration
- `gy` - LSP: [g]oto t[y]pe definition
- `<leader>la` - [L]SP: code [a]ctions
- `<leader>lh` - [L]SP: toggle inlay [h]ints
- `<leader>lr` - [L]SP: [r]ename
- `<leader>ls` - [L]SP: document [s]ymbols
- `<leader>lS` - [L]SP: workspace [S]ymbols

### LSP

- `:checkhealth lsp`

### Plugin with vim.pack

- `:checkhealth vim.pack`
- `:lua vim.pack.update()` - update all plugins
- `:lua vim.pack.update({ 'mini.nvim' })`
- `:lua vim.pack.update(nil, { offline = true })` - show the current state of plugins without downloading new changes from sources
- `:lua vim.pack.update(nil, { target = 'lockfile' })` - make sure that plugin state on disk is the same as recorded in the lockfile
- `:lua vim.pack.del({ 'nvim-lspconfig', 'nvim-treesitter' })` - delete plugin(s) from disk. This will also remove the plugin from the lockfile
- After an update a confirmation buffer is shown with update details for the user to read, confirm (execute `:write` for that) or deny (close the window for that, like with `:quit`) the update

### oil.nvim plugin

- `-` - open parent directory

### auto-session plugin

- `<leader>se`- [s]earch s[e]ssion

### blink.cmp plugin

- `<c-b>` and `<c-f>` - scroll the documentation window [b]ack/[f]orward
- `<c-n>` and `<c-p>` - select the [n]ext/[p]revious item
- `<c-i>` - accept ([i]nsert) the completion
- `<c-space>` - manually trigger a completion / toggle documentation
- `<c-l>` and `<c-h>` - move to the right/left of each of the expansion locations (function arguments)
- `<c-s>` - show signature

### coerce.nvim plugin

- `<leader>k` - change case

### crates.nvim plugin

- `<leader>rt` - [r]ust crates: [t]oggle
- `<leader>rr` - [r]ust crates: [r]eload
- `<leader>rv` - [r]ust crates: show [v]ersions
- `<leader>rf` - [r]ust crates: show [f]eatures
- `<leader>rd` - [r]ust crates: show [d]ependencies
- `<leader>ru` - [r]ust crates: [u]pdate
- `<leader>rU` - [r]ust crates: [U]pgrade
- `<leader>rA` - [r]ust crates: upgrade [A]ll crates
- `<leader>rx` - [r]ust crates: e[x]pand to inline table
- `<leader>rX` - [r]ust crates: e[X]tract into table
- `<leader>rH` - [r]ust crates: [H]omepage
- `<leader>rR` - [r]ust crates: [R]epository
- `<leader>rD` - [r]ust crates: [D]ocumentation
- `<leader>rC` - [r]ust crates: open [C]rates.io

### nvim-dap-ui, nvim-dap plugins

- `<F7>` - de[b]ug: step into
- `<F8>` - de[b]ug: step over
- `<F9>` - de[b]ug: step out
- `<F10>` - de[b]ug: toggle [b]reakpoint, also start remote debug session
- `<leader>bb` - de[b]ug: toggle [b]reakpoint
- `<leader>bB` - de[b]ug: set [B]reakpoint condition
- `<leader>br` - de[b]ug: open [R]EPL
- `<leader>bu` - de[b]ug: toggle [U]I
- `<leader>bt` - de[b]ug: [t]erminate

### telescope.nvim, gitsigns.nvim and vim-flog plugins

- `<leader>gb` - [g]it: [b]ranches
  - `<cr>` - checks out the currently selected branch
  - `<c-t>` - tracks currently selected branch
  - `<c-r>` - rebases currently selected branch
  - `<c-a>` - creates a new branch, with confirmation prompt before creation
  - `<c-d>` - deletes the currently selected branch, with confirmation prompt before deletion
  - `<c-y>` - merges the currently selected branch, with confirmation prompt before deletion
- `<leader>gB` - [g]it: [B]lame
- `<leader>gc` - [g]it: [c]lose diff view
- `<leader>gf` - [g]it: [f]ile commit history
- `<leader>gg` - [g]it: status or conflict resolution
  - `<tab>` - Open the diff for the next file
  - `<s-tab>` - Open the diff for the previous file
  - `[F` - Open the diff for the first file
  - `]F` - Open the diff for the last file
  - `gf` - Open the file in the previous tabpage
  - `<C-w><C-f>` - Open the file in a new split
  - `<C-w>gf` - Open the file in a new tabpage
  - `<leader>e` - Bring focus to the file panel
  - `<leader>b` - Toggle the file panel.
  - `g<C-x>` - Cycle through available layouts.
  - `[x` - In the merge-tool: jump to the previous conflict
  - `]x` - In the merge-tool: jump to the next conflict
  - `<leader>Co` - Choose the OURS version of a conflict
  - `<leader>Ct` - Choose the THEIRS version of a conflict
  - `<leader>Cb` - Choose the BASE version of a conflict
  - `<leader>Ca` - Choose all the versions of a conflict
  - `dx` - Delete the conflict re<leader>Cion
  - `<leader>CO` - Choose the OURS version of a conflict for the whole file
  - `<leader>CT` - Choose the THEIRS version of a conflict for the whole file
  - `<leader>CB` - Choose the BASE version of a conflict for the whole file
  - `<leader>CA` - Choose all the versions of a conflict for the whole file
  - `dX` - Delete the conflict re<leader>Cion for the whole file
- `<leader>gh` - [g]it: project commit [h]istory
- `<leader>gl` - [g]it: [l]og

### nvim-jdtls plugin

- `<leader>jo` - [j]ava: [o]rganize imports
- `<leader>jv` - [j]ava: extract [v]ariable
- `<leader>jc` - [j]ava: extract [c]onstant
- `<leader>jm` - [j]ava: extract [m]ethod

### telescope.nvim plugin

- `<leader><leader>` - find existing buffers
  - `<c-d>` - close buffer
- `<leader>/` - fuzzily search in current buffer
- `<leader>s.` - [s]earch recent files (`.` for repeat)
- `<leader>sc` - [s]earch [c]olor scheme
- `<leader>sd` - [s]earch [d]iagnostics
- `<leader>sf` - [s]earch [f]iles
- `<leader>sg` - [s]earch by [g]rep
- `<leader>sh` - [s]earch [h]elp
- `<leader>sp` - [s]earch in `~/workspace` [p]rojects
- `<leader>sr` - [s]earch [r]esume
- `<leader>sR` - [s]earch [R]egisters
- `<leader>ss` - [s]earch [s]elect Telescope
- `<leader>st` - [s]earch [t]odo
- `<leader>sw` - [s]earch current [w]ord

### telescope-fzf-native.nvim plugin

| Token     | Match type                 | Description                          |
| --------- | -------------------------- | ------------------------------------ |
| `sbtrkt`  | fuzzy-match                | Items that match `sbtrkt`            |
| `'wild`   | exact-match (quoted)       | Items that include `wild`            |
| `^music`  | prefix-exact-match         | Items that start with `music`        |
| `.mp3$`   | suffix-exact-match         | Items that end with `.mp3`           |
| `!fire`   | inverse-exact-match        | Items that do not include `fire`     |
| `!^music` | inverse-prefix-exact-match | Items that do not start with `music` |
| `!.mp3$`  | inverse-suffix-exact-match | Items that do not end with `.mp3`    |

### todo-comments plugin

- `]t` and `[t` - next/previous [t]odo in the buffer


## Migration

To migrate from an older version of neovim:
- Manually download the next version at https://github.com/neovim/neovim/releases
- Move it to `~/software/`
- Clone the existing configuration into `~/.config/nvim2/`
- Create a new Git branch
- Launch to test with:
  ```sh
  NVIM_APPNAME=nvim2 ~/software/nvim-linux-x86_64/bin/nvim
  ```
- All vim.pack plugins are in `~/.local/share/nvim2/site/pack/core/opt`
