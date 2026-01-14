This page documents alternative tools, plugins, etc. that were considered for use and the reasons why they were not adopted.

# lazyjj

[Source](https://github.com/Cretezy/lazyjj)

Development team does not seem disciplined with respect to releasing pre-built binaries (see [#170](https://github.com/Cretezy/lazyjj/issues/170)).

# Neovim Plugins

## inc-rename.nvim

[Source](https://github.com/smjonas/inc-rename.nvim)

Supports a callback to run after renaming, which can be useful to save all changed files. But operation aborts if no LSP references to the symbol are found, see [#86](https://github.com/smjonas/inc-rename.nvim/issues/86). This is inconvenient since some language servers still allow renaming even if no references are found.

# Ruff

[Ruff](https://docs.astral.sh/ruff/) is an all-in-one Python linter/formatter. It would be nice to replace Pyright, Black, and isort with just one program but there are a few problems:
* Ruff is not a type checker. The [FAQ](https://docs.astral.sh/ruff/faq/#how-does-ruff-compare-to-mypy-or-pyright-or-pyre) recommends using Ruff in conjunction with something like Pyright.
  * Note that Astral is developing [ty](https://github.com/astral-sh/ty), a separate type checker/language server
* Currently, the Ruff formatter does not sort imports (see [docs](https://docs.astral.sh/ruff/formatter/#sorting-imports)). In order to sort imports and format, 2 separate `check` and `format` commands are needed.
  * [ruff#8232](https://github.com/astral-sh/ruff/issues/8232) tracks a unified command for this
* The Ruff formatter does not seem to support Black's improved string processing, see [ruff#6936](https://github.com/astral-sh/ruff/issues/6936). There is a [preview style](https://docs.astral.sh/ruff/formatter/#preview-style) that is included, but the [Black feature](https://black.readthedocs.io/en/stable/the_black_code_style/future_style.html#improved-string-processing) is in their unstable style.

# Tombi

[Tombi](https://tombi-toml.github.io/tombi) is an LSP and formatter for TOML files. At time of writing, it is under active development unlike [Taplo](https://taplo.tamasfe.dev/) which seems to be deprecated (see [taplo#715](https://github.com/tamasfe/taplo/issues/715)). However, the Tombi formatter is a bit too opinionated/aggressive with regards to collapsing comments and whitespace. See [page](https://tombi-toml.github.io/tombi/docs/formatter/treatment-of-comments) for more details.