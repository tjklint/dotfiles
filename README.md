# Dotfiles

Personal dotfiles for macOS and Linux (Arch/Ubuntu/Fedora). Configuration is
organized by concern into top-level folders and symlinked into place by
`setup.sh`, so edits in the repo apply instantly.

## Quick start

```sh
curl -fsSL https://raw.githubusercontent.com/tjklint/dotfiles/master/install.sh | bash
```

Or clone and run manually:

```sh
git clone https://github.com/tjklint/dotfiles.git ~/dotfiles
~/dotfiles/setup.sh
```

`setup.sh` installs packages, then symlinks the configs below. It only needs to
run once per fresh machine; afterwards edits apply live through the symlinks.

## What's configured

| File                          | Installed by setup.sh as                          |
| ----------------------------- | ------------------------------------------------- |
| `shell/.zshrc`                | `~/.zshrc`                                        |
| `git/.gitconfig`              | `~/.gitconfig`                                    |
| `ai/opencode.jsonc`           | `~/.config/opencode/opencode.jsonc`               |
| `ai/claude/skills/*`          | `~/.claude/skills/*`                              |
| `system/fastfetch.jsonc`      | `~/.config/fastfetch/config.jsonc`                |
| `terminal/config.ghostty`     | `~/.config/ghostty/config.ghostty`                |
| `terminal/tabs.css`           | `~/.config/ghostty/tabs.css`                      |
| `shell/*.zsh` modules         | sourced from `~/.zshrc`                           |

To override the clone location, set `DOTFILES_DIR` before running:

```sh
DOTFILES_DIR=/opt/dotfiles curl -fsSL .../install.sh | bash
```

## Per-machine overrides

`config.ghostty` ends with a `config-file = ?local.conf` line, so drop a
`~/.config/ghostty/local.conf` on any machine to override theme, fonts, or
keybinds without forking the repo.

On apt/dnf systems `setup.sh` skips `code` and `ghostty` (not in default repos)
and prints pointers for installing them manually.
