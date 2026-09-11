# ClangFormat

## C headers

Attempting to format a C header (extension *.h*) may result in an error such as `Formatter 'clang-format' error: Configuration file(s) do(es) not support C++` if the `Language` option was set to `C`. This is likely because `clang-format` detects C headers as C++ files.

A simple way to force the header to be detected as C is to use a special comment before the first non-comment line (as noted in the documentation for the `Language` option):
```c
// clang-format Language: C
```

# dotdrop

To ensure install actions are run (such as installation of binaries) even if no dotfile would be installed (due to lack of modifications), add the `--force-actions` flag e.g.
```sh
dotdrop -p windows -a
```

# mise

Place machine-specific `PATH` entries in a local configuration, e.g. *~/.config/mise/config.local.toml*. See [env._.path](https://mise.jdx.dev/environments/) for more details.

# SSH

The [ssh-agent](https://github.com/ohmyzsh/ohmyzsh/tree/master/plugins/ssh-agent) Oh My Zsh plugin is being used to manage credentials. Simply update the [identities](https://github.com/ohmyzsh/ohmyzsh/tree/master/plugins/ssh-agent#identities) style with the desired keys, for example:
```zsh
zstyle :omz:plugins:ssh-agent identities id_ed25519 id_ed25519_work
```
This can be specified in `~/.zshenv` to keep it machine specific. Note that this is only needed if multiple identities are being used.

Make sure to add non-default identities to the SSH config, see [example](https://github.com/shyun3/dotfiles/blob/main/examples/ssh-config). To use the identity with Git, specify the desired host. For example:
> git clone git@**github-work**:user/repo.git

# Typer

[Homepage](https://typer.tiangolo.com/)

A short option name for help can be added as follows:
```py
app = typer.Typer(context_settings={"help_option_names": ["-h", "--help"]})
```

See also [#201](https://github.com/fastapi/typer/issues/201).

# Windows Terminal

* To regenerate dynamic profiles that have been deleted, remove `$Env:LocalAppData\Packages\Microsoft.WindowsTerminal_8wekyb3d8bbwe\LocalState\state.json`

# WSL

* If Windows applications cannot be called from WSL, try entering the following:
  ```sh
  sudo systemctl mask systemd-binfmt.service
  ```
  Taken from this [comment](https://github.com/microsoft/WSL/issues/8843#issuecomment-1624028222). More details can be found in issue [#8843](https://github.com/microsoft/WSL/issues/8843).

## Prolific PL2303 serial port support

By default, the WSL 2 kernel does not enable the driver for the PL2303 USB to serial converter. A new kernel will have to be built with that support. See this [issue](https://github.com/dorssel/usbipd-win/issues/618) for more details.

# Zsh

* Place machine-specific settings in `~/.zshenv`, such as [ssh-agent identities](https://github.com/ohmyzsh/ohmyzsh/tree/master/plugins/ssh-agent#identities)
* To check the completion handler for a command, examine `$_comps` e.g. `echo $_comps[fd]`
* Oh My Zsh defines functions `clipcopy` and `clippaste` for cross-platform clipboard operations, see [code](https://github.com/ohmyzsh/ohmyzsh/blob/master/lib/clipboard.zsh)