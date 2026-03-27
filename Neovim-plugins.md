Notes about Neovim plugins such as known issues, usage, etc.

# Current

## Gutentags

Currently, Gutentags is not configured to automatically generate a tags file. To enable this, create an appropriate `.gutctags` file in the project root (see [example](https://github.com/shyun3/dotfiles/blob/main/examples/_gutctags)). Then, reload the buffer being edited with `:e` (to trigger the `BufReadPost` event, see [code](https://github.com/ludovicchabant/vim-gutentags/blob/aa47c5e29c37c52176c44e61c780032dfacef3dd/plugin/gutentags.vim#L100)). Finally, run `:GutentagsUpdate!`.

## noice.nvim

* As of `7bfd942` (2026-01-12), [command redirection](https://github.com/folke/noice.nvim#%EF%B8%8F-command-redirection) no longer seems to work. See also [#1096](https://github.com/folke/noice.nvim/issues/1096).
* Repeatedly printed messages are dropped, see [comment](https://github.com/folke/noice.nvim/issues/556#issuecomment-2212473489). `vim.notify` can repeat messages though.

# Rejected

## deadcolumn.nvim

[Source](https://github.com/Bekaboo/deadcolumn.nvim)

May require some legwork to get working with [vimade](https://github.com/TaDaa/vimade) (as of 2026-02-12). See vimade discussion [#98](https://github.com/TaDaa/vimade/discussions/98).

## inc-rename.nvim

[Source](https://github.com/smjonas/inc-rename.nvim)

Supports a callback to run after renaming, which can be useful to save all changed files. But operation aborts if no LSP references to the symbol are found, see [#86](https://github.com/smjonas/inc-rename.nvim/issues/86). This is inconvenient since some language servers still allow renaming even if no references are found.

## smartcolumn.nvim

[Source](https://github.com/m4xshen/smartcolumn.nvim)

This only shows the colorcolumn when the current line (or visible line in the window, etc.) exceeds the colorcolumn setting. It would be ideal to only show the colorcolumn in insert mode, but this plugin doesn't seem to support a straightforward way to do this.