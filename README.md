# dotfiles

Personal macOS dotfiles designed for Apple Silicon and managed with [`chezmoi`](https://www.chezmoi.io/).

- XDG-first layout
- Reproducible setup via Brewfile and mise
- Minimal and composable CLI tooling
- Fast interactive zsh environment
- Single-command bootstrap on a fresh machine

## Stack

| Category          | Tools                                                           |
| ----------------- | --------------------------------------------------------------- |
| System & Security | brew, mas, chezmoi, rbw, mole, bumblebee                        |
| Shell             | zsh, sheldon, starship, atuin, fzf, gum, delta                  |
| Terminal          | Ghostty, Zellij                                                 |
| Files & Search    | yazi, zoxide, eza, fd, ripgrep, moor                            |
| Text & Data       | bat, jaq, jnv, glow                                             |
| Monitors          | procs, bottom, dust                                             |
| Network           | ttl                                                             |
| Media & Archives  | ffmpeg, ouch, freeze                                            |
| Editors           | Helix, Zed                                                      |
| VCS & Forge       | git, lazygit, gh, ghgrab                                        |
| Dev Workflow      | just, adb                                                       |
| Runtimes          | mise, Bun, Python, Go, Rust, Swift                              |
| Infrastructure    | sqlit-tui, lazydocker, OrbStack, OpenTofu                       |
| AI                | code2prompt, Crush, Codex                                       |
| Apps              | Zen, Telegram, Figma, IINA, AmneziaVPN, Better Resource Monitor |

## Configuration

The shell, dev tooling, and editor are documented separately:

- **[zsh](dot_config/zsh/README.md)** — shell entry point, aliases and functions
- **[mise](dot_config/mise/README.md)** — runtimes, development utilities, and language tooling
- **[helix](dot_config/helix/README.md)** — helix settings and language support

## SSH keys

Private keys live only in Bitwarden, never on disk. Run `ssh-load`
to load them into `ssh-agent` via `rbw`. `~/.ssh` holds only public keys,
client config, and `allowed_signers`. Git identity (auth + commit signing)
switches automatically between remote hosts via git config.

## Structure

```zsh
~/.config/
├── atuin         # shell history sync
├── bat           # bat theme
├── bottom        # system monitor
├── freeze        # code screenshot tool
├── gh            # GitHub CLI settings
├── ghostty       # terminal emulator settings
├── git           # git ignore and configs
├── glow          # markdown reader
├── helix         # editor
├── homebrew      # brew bundle and env
├── jnv           # interactive json viewer
├── lazydocker    # TUI for docker
├── lazygit       # TUI for git
├── mise          # dev tools manager
├── mole          # cleaner whitelist
├── sheldon       # plugin definitions
├── starship      # shell prompt
├── yazi          # file manager
├── zellij        # terminal multiplexer
└── zsh           # zsh configs
~/.ssh/           # SSH client and signing configs
~/.zshenv         # ZDOTDIR
```

## Install

On a clean machine, run a single command:

```bash
curl -fsSL https://raw.githubusercontent.com/kir-sth/dotfiles/main/install.sh | bash
```

> **Note:** If Xcode CLI Tools are not installed, the script will prompt you to install them and exit. Re-run the command after installation completes.

`install.sh` sequentially:

1. Ensures Xcode CLI Tools are installed
2. Installs Homebrew
3. Installs chezmoi
4. Initializes and applies dotfiles via chezmoi
5. Creates runtime directories
6. Installs packages and applications from Brewfile
7. Installs mise tools
8. Installs yazi packages and themes
9. Builds bat theme cache
10. Locks sheldon plugins

## Usage

```bash
# config shortcuts
brewfile     # cat Brewfile
misefiles    # cat mise configs
configs      # open chezmoi source in editor, then apply

# system maintenance
system       # interactive CLI for all system maintenance tasks
status       # diff local drift (Brewfile, chezmoi, git)
check        # audit security vulnerabilities and outdated packages
doctor       # run health diagnostics (brew, mise, mole)
up           # upgrade Homebrew packages and casks, mas apps, and mise tools
lock         # snapshot current state to Brewfile and chezmoi
gc           # clean caches, orphaned packages and builds

# ssh
ssh-load     # unlock Bitwarden and load SSH keys into ssh-agent
```

## Updating dotfiles

```bash
chezmoi edit file     # edit and auto-apply
chezmoi add file      # track a new file
chezmoi diff          # preview pending changes
chezmoi apply         # apply all changes
chezmoi update        # pull from GitHub + apply
```
