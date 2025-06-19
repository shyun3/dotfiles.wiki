Useful Neovim stuff I keep forgetting about.

# LSP

LSP client configurations can be specified in dedicated Lua files, see [docs](https://neovim.io/doc/user/lsp.html#lsp-config).

An example is available [here](https://github.com/williamboman/nvim-config/tree/mason-v2-example).

# Mappings

## Normal mode

### Miscellaneous
* `g<C-g>`: Display word count (among other info)

### Registers
* `Q`: Repeats the last recorded register (not necessarily the last executed register)

### Windows
* `<C-w><C-v>`: Split current window vertically

## Terminal mode
* `<C-\><C-n>`: Return to normal mode

## Visual mode
* `g<C-a>`: Add to numbers in highlighted text, creating an incrementing sequence if several lines are highlighted

# Search

## Patterns
* `\C`: Force match case
