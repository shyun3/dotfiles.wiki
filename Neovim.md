Useful Neovim stuff I keep forgetting about.

# Commands

* `:log lsp`: Opens the [lsp-log](https://neovim.io/doc/user/lsp/#lsp-log)

# Docs
* [lsp-config](https://neovim.io/doc/user/lsp.html#lsp-config): How LSP configurations are specified and loaded
* [startup](https://neovim.io/doc/user/starting.html#_initialization): Neovim initialization steps

# Environment

* See `$VIMRUNTIME` to access Neovim source files

# Events

For autocommands.

## At startup
Listed in order of occurrence.
* `BufNewFile`: only triggered if file given as argument doesn't exist
* `BufReadPre`: only triggered if file was specified as argument
* `FileType`: only triggered if the opened file has a type
* `BufWinEnter`
* `BufEnter`
* `VimEnter`
* `UIEnter`
* `VeryLazy`
* `LspAttach`

Unless otherwise pointed out above, it does not seem worth lazily loading plugins based on events that occur earlier than `UIEnter` since those will be always be triggered.

## User controlled
* `CmdlineEnter`: also triggered with searches or `input()` calls
* `ModeChanged`: useful for lazily loading text object plugins

# Highlights

* To start/stop treesitter highlighting, `vim.treesitter.start()` and `vim.treesitter.stop()` can be used
  * Only applies to current (or specified) buffer
* To start/stop LSP semantic highlighting, `vim.lsp.semantic_tokens.enable()` can also be used
* To disable semantic highlighting for a particular LSP server, update the client configuration:
  ```lua
  vim.lsp.config('server', {
    on_attach = function(client)
      client.server_capabilities.semanticTokensProvider = nil
    end,
  })
  ```

# Mappings

## Normal mode

### Miscellaneous
* `g<C-g>`: Display word count (among other info)

### Tabs
* `g<Tab>`: Go to last accessed tab

### Windows
* `<C-w><C-v>`: Split current window vertically

## Terminal mode
* `<C-\><C-n>`: Return to normal mode

## Visual mode
* `g<C-a>`: Add to numbers in highlighted text, creating an incrementing sequence if several lines are highlighted

# Search

## Patterns
* `\C`: Force match case
