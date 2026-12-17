Notes about Neovim plugins such as known issues, usage, etc.

# Current

## Gutentags

Currently, Gutentags is not configured to automatically generate a tags file. To enable this, create an appropriate `.gutctags` file in the project root (see [example](https://github.com/shyun3/dotfiles/blob/main/examples/_gutctags)). Then, reload the buffer being edited with `:e` (to trigger the `BufReadPost` event, see [code](https://github.com/ludovicchabant/vim-gutentags/blob/aa47c5e29c37c52176c44e61c780032dfacef3dd/plugin/gutentags.vim#L100)). Finally, run `:GutentagsUpdate!`.

## lazy.nvim

* Plugin is only loaded before a build if the command is `:....`, see [comment](https://github.com/folke/lazy.nvim/discussions/1650#discussioncomment-10092388)

## noice.nvim

* Repeatedly printed messages are dropped, see [comment](https://github.com/folke/noice.nvim/issues/556#issuecomment-2212473489). `vim.notify` can repeat messages though.

## projectionist.vim

* To activate projectionist functionality, create an appropriate `.projections.json` file, then run `:filetype detect` on the buffer of interest (to trigger the `FileType` event, see [code](https://github.com/tpope/vim-projectionist/blob/5ff7bf79a6ef741036d2038a226bcb5f8b1cd296/plugin/projectionist.vim#L139-L144)).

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

## trouble.nvim

[Source](https://github.com/folke/trouble.nvim)

Creates new windows with fancy tree views for diagnostics, quickfix, etc. Some issues though:

* No mapping for skip to next file, see [#516](https://github.com/folke/trouble.nvim/issues/516)
* Doesn't integrate well with built-in quickfix functionality. For example, hitting `]q` while a Trouble quickfix window is open may cause the plugin to crash