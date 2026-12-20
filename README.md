# dotfiles

My personal macOS dotfiles, managed with GNU Stow.

## Setup

```bash
brew install stow
git clone <this-repo> ~/dotfiles
cd ~/dotfiles
stow aliases ghostty karabiner marimo nvim opencode tmux vorssaint
```

Stow symlinks config files into `~/.config` (or `~` where needed). If a file already exists, move it out of the way first.

To remove a package: `stow -D nvim`

## macOS / Linux

Most configs work on both (`aliases`, `ghostty`, `marimo`, `nvim`, `opencode`, `tmux`). `karabiner` and `vorssaint` are macOS-only, so on Linux just skip them when stowing.

## Packages

- `aliases` - small shell aliases (`fcd`, `loc`, `nv`).
- `ghostty` - Ghostty terminal config (FiraCode Nerd Font, padding/opacity tweaks).
- `karabiner` - Karabiner-Elements config (left Command + `hjkl` as arrow keys).
- `marimo` - global marimo config, vim mode, custom shortcuts, ruff formatting on save.
- `nvim` - LazyVim-based Neovim setup (Python/SQL/YAML/Docker extras, pyrefly + ruff).
- `opencode` - OpenCode config.
- `tmux` - tmux config with mouse support, vi copy mode, system clipboard, true color, and TPM plugins.
- `vorssaint` - Vorssaint app settings.

## Aliases

After stowing `aliases`, add this to `~/.zshrc` or `~/.bashrc`:

```bash
if [ -f "$HOME/.aliases" ]; then
  source "$HOME/.aliases"
fi
```

## marimo

Global marimo config with vim mode, my own shortcuts and ruff formatting on save.

Install marimo:

```bash
uv tool install "marimo[lsp,recommended]" --with pyrefly
```

Open a notebook:

```bash
marimo edit --watch --sandbox notebook.py
```

With `--watch`, changes made to the file in nvim show up in the browser. With `--sandbox`, each notebook gets its own environment.

To start a new notebook, copy a template from `~/.config/marimo/templates/`:

- `marimo_notebook.py` is an empty notebook
- `eda_notebook.py` comes with polars, numpy and plotly
- `databricks_notebook.py` sets up `spark` and `dbutils`. It needs a profile in `~/.databrickscfg`.

Optionally, to make `ruff.toml` the default ruff config for all projects:

```bash
mkdir -p ~/.config/ruff
ln -sfn ~/.config/marimo/ruff.toml ~/.config/ruff/ruff.toml
```

## Notes

- `Brewfile` contains my Homebrew packages/casks.
- `vimium-options.json` is a saved Vimium config (import manually in the browser extension).
- Marimo UI changes write directly to `marimo.toml`, so check `git diff` after tweaking settings there.
- Marimo outputs, logs, and caches are ignored; tmux plugins are managed by TPM and not tracked.
