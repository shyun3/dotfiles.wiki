This page documents alternative tools, plugins, etc. that were considered for use and the reasons why they were not adopted.

# lazyjj

[Source](https://github.com/Cretezy/lazyjj)

Much less functionality than `jjui`.

Development team does not seem disciplined with respect to releasing pre-built binaries (see [#170](https://github.com/Cretezy/lazyjj/issues/170)).

# Ruff

[Ruff](https://docs.astral.sh/ruff/) is an all-in-one Python linter/formatter. It would be nice to replace Pyright, Black, and isort with just one program but there are a few problems:
* Ruff is not a type checker. The [FAQ](https://docs.astral.sh/ruff/faq/#how-does-ruff-compare-to-mypy-or-pyright-or-pyre) recommends using Ruff in conjunction with something like Pyright.
  * Note that Astral is developing [ty](https://github.com/astral-sh/ty), a separate type checker/language server
* Currently, the Ruff formatter does not sort imports (see [docs](https://docs.astral.sh/ruff/formatter/#sorting-imports)). In order to sort imports and format, 2 separate `check` and `format` commands are needed.
  * [ruff#8232](https://github.com/astral-sh/ruff/issues/8232) tracks a unified command for this
* The Ruff formatter does not seem to support Black's improved string processing, see [ruff#6936](https://github.com/astral-sh/ruff/issues/6936). There is a [preview style](https://docs.astral.sh/ruff/formatter/#preview-style) that is included, but the [Black feature](https://black.readthedocs.io/en/stable/the_black_code_style/future_style.html#improved-string-processing) is in their unstable style.