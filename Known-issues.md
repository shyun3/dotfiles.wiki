Known issues that either have no workaround or do not currently have one applied.

# Libraries

## Treesitter

### Meson parser

* `#` parsed as error unless character comes afterward: [#71](https://github.com/tree-sitter-grammars/tree-sitter-meson/issues/71)

# Neovim plugins

## conform
* `:ConformInfo` may list LSP servers that have been filtered out: [#877](https://redirect.github.com/stevearc/conform.nvim/issues/877)

## noice
* Command redirection not working: [#1096](https://redirect.github.com/folke/noice.nvim/issues/1096)

## tree-sitter-jjdescription
* Last line of `jjdescription` buffer is not shown as comment: [#8](https://redirect.github.com/ribru17/tree-sitter-jjdescription/issues/8)

## types.yazi
* Definitions are incomplete: [#172](https://redirect.github.com/yazi-rs/plugins/issues/172)

## vim-doge
* Doesn't support Python 3.12 generic type parameter syntax: [#675](https://redirect.github.com/kkoomen/vim-doge/issues/675)
  * Docstring generation doesn't work on any classes/functions that come after a generic function defined this way

## vimade
* Tabline is not faded when focus is lost: [#100](https://redirect.github.com/TaDaa/vimade/issues/100)

# Tools

## clangd
* Inserts C++ headers in C files: [#2246](https://redirect.github.com/clangd/clangd/issues/2246)

## eza
* `tree` is much faster than using `eza --tree`: [#830](https://redirect.github.com/eza-community/eza/issues/830)

## jj
* `delta` cannot properly render merge conflicts through `jj diff` because the `:git` diff formatter does not produce combined diffs in such cases: [#8133](https://redirect.github.com/jj-vcs/jj/issues/8133)

## LuaLS
* Autocompletion of parameter may overwrite entire previous contents: [#3273](https://redirect.github.com/LuaLS/lua-language-server/issues/3273)

## ruff
* Black's improved string processing not supported: [#6936](https://redirect.github.com/astral-sh/ruff/issues/6936)

## ty
* Enum member semantic tokens not implemented: [#3357](https://redirect.github.com/astral-sh/ty/issues/3357)
* LSP emits hint diagnostics for unused method parameters, even with `@override`: [#3341](https://redirect.github.com/astral-sh/ty/issues/3341)