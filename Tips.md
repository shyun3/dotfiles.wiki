# Libraries

## Typer

[Homepage](https://typer.tiangolo.com/)

A short option name for help can be added as follows:
```py
app = typer.Typer(context_settings={"help_option_names": ["-h", "--help"]})
```

See also [#201](https://github.com/fastapi/typer/issues/201).

# Tools

## ClangFormat

Attempting to format a C header (extension *.h*) may result in an error such as `Formatter 'clang-format' error: Configuration file(s) do(es) not support C++` if the `Language` option was set to `C`. This is likely because `clang-format` detects C headers as C++ files.

A simple way to force the header to be detected as C is to use a special comment before the first non-comment line (as noted in the documentation for the `Language` option):
```c
// clang-format Language: C
```

## mise

Place machine-specific `PATH` entries in a local configuration, e.g. *~/.config/mise/config.local.toml*. See [env._.path](https://mise.jdx.dev/environments/) for more details.

## Tombi

Tombi can automatically apply a JSON schema from the [Schema Store](https://www.schemastore.org/), see [docs](https://tombi-toml.github.io/tombi/main/docs/json-schema/#schema-priority). For file patterns found in the [catalog](https://www.schemastore.org/api/json/catalog.json), a schema will be applied without an explicit directive.

# Windows Terminal

* To regenerate dynamic profiles that have been deleted, remove `$Env:LocalAppData\Packages\Microsoft.WindowsTerminal_8wekyb3d8bbwe\LocalState\state.json`

# WSL

By default, the WSL 2 kernel does not enable the driver for the PL2303 USB to serial converter. A new kernel will have to be built with that support. See this [issue](https://github.com/dorssel/usbipd-win/issues/618) for more details.

# Zsh

* Place machine-specific settings in `~/.zshenv`
* Use `run-help <command>` to get help for Zsh commands. See also `man zshbuiltins`.
* To check the completion handler for a command, examine `$_comps` e.g. `echo $_comps[fd]`
  * To locate the directory of the command's completion file, use `whence -v $_comps[cmd-name]`
  * To reveal the definition of the completion function, use `functions $_comps[cmd-name]`
* Oh My Zsh defines functions `clipcopy` and `clippaste` for cross-platform clipboard operations, see [code](https://github.com/ohmyzsh/ohmyzsh/blob/master/lib/clipboard.zsh)

## Colors

Modern terminals support 24-bit colors in addition to the ANSI colors.

ANSI color codes are numbered from 0 to 255, for a total of 256 colors. The first 16 colors (0 to 15) are dependent on the terminal settings, while the rest (16 to 255) are standard. In addition, the first 8 colors have set names in Zsh: `black` `red` `green` `yellow` `blue` `magenta` `cyan` `white`

To display a sample of all the ANSI colors, try running the following:
```sh
for i in {0..255}; do print -Pn "%K{$i}  %k%F{$i}${(l:3::0:)i}%f " ${${(M)$((i%6)):#3}:+$'\n'}; done
```

### References

* [Powerlevel10k: How do I change prompt colors?](https://github.com/romkatv/powerlevel10k#how-do-i-change-prompt-colors)
* [Wikipedia: ANSI escape codes for colors](https://en.wikipedia.org/wiki/ANSI_escape_code#Colors)
* [Zsh docs: Character highlighting, foreground color](https://zsh.sourceforge.io/Doc/Release/Zsh-Line-Editor.html#Character-Highlighting:~:text=override%20a%20default.-,fg%3Dcolour,-The%20foreground%20colour)

## SSH

The [ssh-agent](https://github.com/ohmyzsh/ohmyzsh/tree/master/plugins/ssh-agent) Oh My Zsh plugin is being used to manage credentials. Simply update the [identities](https://github.com/ohmyzsh/ohmyzsh/tree/master/plugins/ssh-agent#identities) style with the desired keys, for example:
```zsh
zstyle :omz:plugins:ssh-agent identities id_ed25519 id_ed25519_work
```
This can be specified in `~/.zshenv` to keep it machine specific. Note that this is only needed if multiple identities are being used.

Make sure to add non-default identities to the SSH config, see [example](https://github.com/shyun3/dotfiles/blob/main/examples/ssh-config). To use the identity with Git, specify the desired host. For example:
> git clone git@**github-work**:user/repo.git