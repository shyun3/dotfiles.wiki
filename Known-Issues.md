# Jujutsu

[delta](https://dandavison.github.io/delta/) cannot properly render merge conflicts through `jj diff` because the `:git` diff formatter does not produce combined diffs in such cases. See issue [#8133](https://github.com/jj-vcs/jj/issues/8133).

# Jujutsu UI

[Homepage](https://idursun.github.io/jjui/)

As of 0.9.10:
* No key binding for locate previous match, see [#497](https://github.com/idursun/jjui/issues/497)
* Preview window doesn't update when searching, see [#498](https://github.com/idursun/jjui/issues/498)

# Pyright

## Unused function arguments

There is no satisfying way to mark a function argument as being intentionally unused, see the whole saga [here](https://github.com/microsoft/pyright/issues/1118). This case most commonly arises for arguments of a derived class method that is overriding a base class method.

To be more specific, there is no elegant way to suppress the unused variable hint diagnostic that is emitted by Pyright and ultimately displayed by Neovim. Note that this is not the `reportUnusedVariable` diagnostic, which is never applied to function arguments.

Prepending an unused function argument with `_` does not suppress the hint. Workarounds such as setting `pyright.disableTaggedHints` operates on entire files, not on a case-by-case basis.

Current preference is to use `del`:
```py
class Derived(Base):
  def override(self, x, y):
    del x, y
    # ...
```
But this can't be used with lambdas.

See also this related [Neovim issue](https://github.com/neovim/neovim/issues/30444).