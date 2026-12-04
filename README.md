# My Personal Dotfiles

A cross-platform dotfiles configuration managed by [chezmoi](https://chezmoi.io), supporting macOS, Linux, and Windows environments.

## ✨ Features

- **Cross-platform support**: macOS, Linux, Windows (WSL)
- **Modern terminal setup**: WezTerm with custom configuration
- **Enhanced shell**: Zsh with Oh My Zsh and Powerlevel10k theme
- **Beautiful fonts**: JetBrains Mono Nerd Font with icon support
- **Modern CLI tools**: eza, bat, fd, fzf, zoxide, ripgrep, and more
- **Development environments**: NVM, uv (Python), Google Cloud SDK (macOS)
- **Automated installation**: One-command setup with intelligent dependency handling

## 🚀 Quick Start

### Fresh Mac (step by step)

1. **Install Xcode Command Line Tools** and wait until it finishes:
   ```bash
   xcode-select --install
   git --version && clang --version   # both must work; the macOS git stub is not enough
   ```
2. *(Optional, recommended)* Install [Homebrew](https://brew.sh) first and run the `eval "$(/opt/homebrew/bin/brew shellenv)"` line it prints (Apple Silicon).
3. **Install chezmoi and apply the dotfiles** with this single command. It installs chezmoi to `~/.local/bin`, which this repo puts on `PATH`:
   ```bash
   sh -c "$(curl -fsLS get.chezmoi.io/lb)" -- init --apply lujames13
   ```
   (`get.chezmoi.io/lb` is the same installer with `BINDIR=$HOME/.local/bin`. Plain `get.chezmoi.io` installs to `./bin` in the current directory, which is **not** on `PATH`.)
4. **After apply**, start a fresh shell (`exec zsh`) or open a new terminal tab, then check:
   ```bash
   command -v chezmoi
   chezmoi --version
   p10k configure   # no ~/.p10k.zsh is managed yet, so the wizard runs on first start
   ```

> **Note:** this repo manages `~/.zprofile`. If you already have one, `chezmoi apply` will show a diff. Merge any custom lines into the template (`chezmoi cd`, edit `dot_zprofile.tmpl`) before applying.
>
> **Do not re-run the Oh My Zsh installer** after apply; it overwrites `~/.zshrc`.

### Other platforms

- **Linux**: curl and git (auto-installed if missing), then run the same one-liner from step 3.
- **Windows**: Git for Windows or WSL2 (recommended).

### What Gets Installed

The installation process will automatically:

1. **Install package managers** (Homebrew on macOS, update on Linux, winget check on Windows)
2. **Install WezTerm** terminal emulator
3. **Install JetBrains Mono Nerd Font** for beautiful terminal experience
4. **Set up Zsh with Oh My Zsh** and Powerlevel10k theme
5. **Install modern CLI tools** for enhanced productivity
6. **Install development tools** (optional, with user prompts)
7. **Apply configurations** and reload shell

## 📋 Installation Steps Breakdown

### Phase 1: Package Managers
- **macOS**: Installs Homebrew
- **Linux**: Updates system package managers (apt/dnf/pacman)
- **Windows**: Verifies winget availability

### Phase 2: Terminal Setup
- Installs WezTerm terminal emulator
- Cross-platform installation via package managers

### Phase 3: Font Installation
- Downloads and installs JetBrains Mono Nerd Font
- Proper font cache refresh on Linux
- Registry installation on Windows

### Phase 4: Shell Enhancement
- Installs Zsh (if not present)
- Sets up Oh My Zsh framework
- Installs Powerlevel10k theme
- Adds essential Zsh plugins:
  - zsh-autosuggestions
  - zsh-syntax-highlighting
  - zsh-history-substring-search
  - zsh-completions

### Phase 5: Modern CLI Tools
- **eza**: Enhanced `ls` replacement with colors and icons
- **bat**: Syntax-highlighted `cat` replacement
- **fd**: Fast and user-friendly `find` replacement
- **fzf**: Fuzzy finder for files and command history
- **zoxide**: Smart `cd` replacement with frecency
- **ripgrep**: Ultra-fast text search
- **micro**: Modern terminal text editor

### Phase 6: Development Environment (Optional)
Interactive installation of:
- **NVM**: Node Version Manager
- **Google Cloud SDK** (macOS only)
- Common development tools (git, curl, wget, build tools)

`run_once_after_06b` also installs **uv** (Python toolchain) non-interactively:
`brew install uv` on macOS, the official Astral installer into `~/.local/bin` on
Linux/WSL (with `UV_NO_MODIFY_PATH=1`, so it never edits shell rc files). It is skipped if `uv` is already on `PATH`.

## Python with uv

```bash
uv --version
uv python install   # optional: fetch a CPython (uv also fetches one on demand)
uv venv             # create .venv
uv run script.py    # run in the project environment
uv sync             # install project dependencies
```

Docs: https://docs.astral.sh/uv/. zsh completion loads automatically when `uv` is on `PATH`.

### Removing old Miniconda (manual)

This repo used to ship Miniconda. The dotfiles no longer install or initialize it, but they do **not** delete an existing install. The old paths were `~/miniconda` (macOS) and `~/miniconda3` (Linux/WSL). To clean up yourself:

1. While conda is still callable (use the full path if the hook is gone), run `conda init --reverse` for each affected shell, e.g. `~/miniconda/bin/conda init --reverse zsh bash`.
2. Remove the directory: `rm -rf ~/miniconda` (macOS) or `rm -rf ~/miniconda3` (Linux/WSL).
3. Open a new shell. If `command -v conda` still succeeds, check unmanaged files such as `~/.bash_profile`, `~/.bashrc`, and any pre-#15 `~/.zprofile` backup.
4. If the prompt still shows a conda env, disable the `anaconda` (and any conda/virtualenv) segment in the unmanaged `~/.p10k.zsh`, or re-run `p10k configure`.

### Phase 7: Configuration & Reload
- Applies WezTerm configuration
- Verifies font installation
- Reloads shell configuration
- Displays installation summary

## 🎯 Post-Installation Setup

### 1. Configure Powerlevel10k Theme
```bash
p10k configure
```

### 2. Restart Terminal
Restart your terminal to apply all changes and see the new configuration.

### 3. Test New Commands
```bash
# Try the enhanced commands
ls          # Now uses eza with icons
ll          # Long listing with eza
la          # All files with eza
cat file    # Now uses bat with syntax highlighting
cd project  # Now uses zoxide for smart navigation
```

### 4. Fuzzy Finding
- **Ctrl+T**: Fuzzy find files
- **Ctrl+R**: Fuzzy search command history
- **Alt+C**: Fuzzy change directory

## 🔧 Customization

### Adding Custom Configurations

Create `~/.zshrc.local` for personal customizations:
```bash
# ~/.zshrc.local
export MY_CUSTOM_VAR="value"
alias myalias="command"
```

### Modifying Chezmoi Templates

Edit templates and reapply:
```bash
chezmoi edit ~/.zshrc
chezmoi apply
```

### Adding New Files
```bash
chezmoi add ~/.config/newfile
chezmoi cd
# Edit files in the chezmoi source directory
chezmoi apply
```

## 🖥️ Platform-Specific Features

### macOS
- Homebrew integration
- Google Cloud SDK
- iTerm2 shell integration support
- macOS-specific aliases and PATH handling

### Linux
- Multi-distro support (Ubuntu/Debian, Fedora, Arch)
- Flatpak integration
- Font cache management
- Platform-specific tool names (batcat, fdfind)

### Windows
- WSL2 optimized configurations
- PowerShell-based font installation
- Windows PATH integration options
- Native Windows tool alternatives

## 🛠️ Management Commands

### Update Dotfiles
```bash
chezmoi update
```

### Check Status
```bash
chezmoi status
```

### View Differences
```bash
chezmoi diff
```

### Edit Configuration
```bash
chezmoi edit ~/.zshrc
```

### Apply Changes
```bash
chezmoi apply
```

## 📁 File Structure

```
.
├── README.md
├── .chezmoi.toml.tmpl                    # Chezmoi configuration
├── dot_zshrc.tmpl                        # Zsh configuration
├── dot_zprofile.tmpl                     # Login-shell PATH (brew, ~/.local/bin)
├── .chezmoitemplates/brew-shellenv.sh    # Shared brew shellenv snippet for run_* scripts
├── dot_wezterm.lua.tmpl                  # WezTerm configuration
├── run_once_before_01-*.sh.tmpl          # Package managers
├── run_once_before_02-*.sh.tmpl          # WezTerm installation  
├── run_once_before_03-*.sh.tmpl          # Font installation
├── run_once_before_04-*.sh.tmpl          # Shell tools
├── run_once_after_05-*.sh.tmpl           # CLI tools
├── run_once_after_06-*.sh.tmpl           # Development tools
├── run_after_07-*.sh.tmpl                # WezTerm config
└── run_after_08-*.sh.tmpl                # Reload & summary
```

## 🚨 Troubleshooting

### Font Not Displaying Correctly
1. Restart WezTerm
2. Verify font installation:
   ```bash
   # Linux
   fc-list | grep -i jetbrains
   
   # macOS
   ls ~/Library/Fonts/ | grep -i jetbrains
   ```

### `chezmoi: command not found`
The official installer does not modify `PATH`; without `/lb` it installs to `./bin` of the directory you ran it from.
1. Find the binary:
   ```bash
   ls -l ./bin/chezmoi "$HOME/bin/chezmoi" "$HOME/.local/bin/chezmoi" "$(brew --prefix 2>/dev/null)/bin/chezmoi" 2>/dev/null
   ```
2. Run it by full path, and move it to the supported location:
   ```bash
   mkdir -p "$HOME/.local/bin"
   mv ./bin/chezmoi "$HOME/.local/bin/chezmoi"   # or: mv "$HOME/bin/chezmoi" ...
   ```
   Or reinstall: `sh -c "$(curl -fsLS get.chezmoi.io/lb)"`. (`brew install chezmoi` also works, but avoid having two copies.)
3. Run `chezmoi apply` once so `~/.zshrc` / `~/.zprofile` put `~/.local/bin` on `PATH`, then `exec zsh`.

### `powerlevel10k not found` / `[oh-my-zsh] theme 'powerlevel10k/powerlevel10k' not found`
Oh My Zsh only looks in `$ZSH_CUSTOM/themes/powerlevel10k`, not `~/powerlevel10k`. Check both, then repair once:
```bash
ls -d "$HOME/powerlevel10k" "${ZSH_CUSTOM:-$HOME/.oh-my-zsh/custom}/themes/powerlevel10k" 2>/dev/null
T="${ZSH_CUSTOM:-$HOME/.oh-my-zsh/custom}/themes/powerlevel10k"
mkdir -p "$(dirname "$T")"
if [[ -d "$HOME/powerlevel10k" && ! -e "$T" ]]; then
  ln -s "$HOME/powerlevel10k" "$T"
elif [[ ! -e "$T" ]]; then
  git clone --depth=1 https://github.com/romkatv/powerlevel10k.git "$T"
fi
exec zsh
```
Do not re-run the Oh My Zsh installer (it overwrites `~/.zshrc`). A zsh that still has only `~/powerlevel10k` is also handled by `~/.zshrc`, which sources it directly.

### Other "command not found" after installation
Open a new terminal (or `exec zsh`) so `~/.zprofile` / `~/.zshrc` are re-read.

### Permission Errors on Linux
Some installations may require sudo. The scripts will prompt when needed.

### Windows-Specific Issues
- Use WSL2 for the best experience
- Some tools may not be available in native Windows
- PowerShell execution policy may need adjustment

## 🔄 Updating and Maintenance

### Update All Tools
```bash
# Update chezmoi itself
chezmoi upgrade

# Update dotfiles
chezmoi update

# Update package managers
# macOS
brew update && brew upgrade

# Linux (Ubuntu/Debian)
sudo apt update && sudo apt upgrade

# Fedora
sudo dnf update
```

### Backup Before Major Changes
```bash
chezmoi archive > dotfiles-backup-$(date +%Y%m%d).tar.gz
```

## 🤝 Contributing

1. Fork the repository
2. Make your changes
3. Test on multiple platforms
4. Submit a pull request

## 📄 License

This project is open source and available under the [MIT License](LICENSE).

## 💡 Inspiration and Credits

- [chezmoi](https://chezmoi.io) - Dotfiles manager
- [Oh My Zsh](https://ohmyzsh.sh) - Zsh framework
- [Powerlevel10k](https://github.com/romkatv/powerlevel10k) - Zsh theme
- [WezTerm](https://wezfurlong.org/wezterm/) - Terminal emulator
- Modern CLI tools community

---

**Generated for**: Cross-platform development environments  
**Last Updated**: 2025  
**Author**: lujames13 (lujames13@gmail.com)

Enjoy your enhanced development environment! 🎉
