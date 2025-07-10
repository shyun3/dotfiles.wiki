This page documents alternative tools, plugins, etc. that were considered for use and the reasons why they were not adopted.

# Neovim Plugins

## inc-rename.nvim

[Source](https://github.com/smjonas/inc-rename.nvim)

Supports a callback to run after renaming, which can be useful to save all changed files. But operation aborts if no LSP references to the symbol are found, see [#86](https://github.com/smjonas/inc-rename.nvim/issues/86). This is inconvenient since some language servers still allow renaming even if no references are found.

## vim-asterisk

[Source](https://github.com/haya14busa/vim-asterisk)

Provides mappings that behave like `*`, but do not move the cursor. Unfortunately, this kept echoing search count messages on each use. For some reason, noice does not pick up these messages and presents them as full notifications regardless of the configured view for search counts.

# Ruff

[Ruff](https://docs.astral.sh/ruff/) is an all-in-one Python linter/formatter. It would be nice to replace Pyright, Black, and isort with just one program but there are a few problems:
* Ruff is not a type checker. The [FAQ](https://docs.astral.sh/ruff/faq/#how-does-ruff-compare-to-mypy-or-pyright-or-pyre) recommends using Ruff in conjunction with something like Pyright.
  * Note that Astral is developing [ty](https://github.com/astral-sh/ty), a separate type checker/language server
* Currently, the Ruff formatter does not sort imports (see [docs](https://docs.astral.sh/ruff/formatter/#sorting-imports)). In order to sort imports and format, 2 separate `check` and `format` commands are needed.
  * [ruff#8232](https://github.com/astral-sh/ruff/issues/8232) tracks a unified command for this
* The Ruff formatter does not seem to support Black's improved string processing, see [ruff#6936](https://github.com/astral-sh/ruff/issues/6936). There is a [preview style](https://docs.astral.sh/ruff/formatter/#preview-style) that is included, but the [Black feature](https://black.readthedocs.io/en/stable/the_black_code_style/future_style.html#improved-string-processing) is in their unstable style.