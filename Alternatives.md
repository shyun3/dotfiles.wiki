This page documents alternative tools, plugins, etc. that were considered for use and the reasons why they were not adopted.

# lazyjj

[Source](https://github.com/Cretezy/lazyjj)

Seems dead.

# Ruff

[Ruff](https://docs.astral.sh/ruff/) is an all-in-one Python linter/formatter. It would be nice to replace Black and isort with just one program but there are a few problems:
* Ruff is not a type checker. The [FAQ](https://docs.astral.sh/ruff/faq/#how-does-ruff-compare-to-mypy-or-pyright-or-pyre) recommends using Ruff in conjunction with something like Pyright.
* Currently, the Ruff formatter does not sort imports (see [docs](https://docs.astral.sh/ruff/formatter/#sorting-imports)). In order to sort imports and format, 2 separate `check` and `format` commands are needed.
  * [ruff#8232](https://github.com/astral-sh/ruff/issues/8232) tracks a unified command for this
* The Ruff formatter does not seem to support Black's improved string processing, see [ruff#6936](https://github.com/astral-sh/ruff/issues/6936). There is a [preview style](https://docs.astral.sh/ruff/formatter/#preview-style) that is included, but the [Black feature](https://black.readthedocs.io/en/stable/the_black_code_style/future_style.html#improved-string-processing) is in their unstable style.

# ty

[ty](https://docs.astral.sh/ty/) is a Python type checker. Some blockers before it can replace `basedpyright`:
* Generate type stubs: see [#1597](https://github.com/astral-sh/ty/issues/1597)