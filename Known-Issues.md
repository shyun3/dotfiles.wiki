# Pyright

## reportUnusedVariable

There is no satisfying way to mark a function argument as being intentionally unused. See the whole saga [here](https://github.com/microsoft/pyright/issues/1118).

Prepending an unused function argument with `_` does not suppress the diagnostic.

My current preference is to use asserts:
```py
class Derived(Base):
  def override(self, x, y):
    assert x and y
    # ...
```

See also this related [Neovim issue](https://github.com/neovim/neovim/issues/30444).