# dotfiles

Personal development environment configuration optimized for cloud-native development, Go programming, and Kubernetes workflows with integrated AI assistance.

## Overview

This repository contains my dotfiles and configurations for a modern, productive development environment. The setup features:

- **Shell**: Zsh with Oh-My-Zsh framework and Kubernetes-aware prompt
- **Editor**: Neovim with LazyVim distribution and extensive language support
- **Terminal Multiplexer**: Tmux with vim-style navigation and session management
- **AI Integration**: Claude 3.5 Sonnet and GitHub Copilot for AI-assisted development
- **Focus Areas**: Kubernetes, Go development, Python, Infrastructure as Code

## Repository Structure

```
dotfiles/
├── .zshrc                    # Zsh shell configuration
├── .tmux.conf               # Tmux terminal multiplexer config
├── .config/
│   └── nvim/                # Neovim editor configuration (LazyVim-based)
├── .local/
│   └── bin/                 # User-local binary scripts
├── .tmux/
│   └── plugins/             # Tmux plugin manager and plugins
├── .oh-my-zsh/              # Oh-my-zsh framework (git submodule)
├── tmux-session             # Tmux session save/restore script
└── tmux-sessionizer         # Tmux session fuzzy finder script
```

## Key Features

### Shell Configuration (Zsh)

**Environment Setup:**
- Homebrew package management (Apple Silicon optimized)
- Kubernetes context in prompt via `kube-ps1`
- Docker integration with Lima VM
- K3s Kubernetes cluster configuration
- iTerm2 shell integration

**Development Tools:**
- Go development environment (custom GOPATH)
- Python 3.10 default
- Zoxide for smart directory navigation
- Krew for kubectl plugin management

**Theme & Appearance:**
- crcandy Oh-My-Zsh theme
- PowerLevel10k available (commented)
- Kubernetes-aware prompt

### Terminal Multiplexer (Tmux)

**Configuration Highlights:**
- **Prefix Key**: `Ctrl-Space` (instead of default `Ctrl-B`)
- **Mouse Support**: Enabled for modern workflows
- **Vi-style Keybindings**: Natural for Vim users
- **Smart Navigation**: Vim-style pane navigation with `hjkl`

**Plugins (via TPM):**
- `tmux-sensible`: Sensible default settings
- `vim-tmux-navigator`: Seamless Vim ↔ Tmux navigation
- `catppuccin-tmux`: Beautiful Mocha color scheme
- `tmux-yank`: Enhanced clipboard integration

**Session Management:**
- `tmux-session`: Save and restore complete session state
  ```bash
  ./tmux-session save      # Save current sessions
  ./tmux-session restore   # Restore saved sessions
  ```
- `tmux-sessionizer`: Fuzzy-find and switch between project sessions
  - Searches: `~/private`, `~/git`, and `~/git/interLink`
  - Uses `fzf` for quick selection

### Neovim Configuration (LazyVim)

**AI-Assisted Development:**
- **Avante.nvim**: Claude 3.5 Sonnet integration for AI pair programming
- **GitHub Copilot**: Automatic code suggestions
- Both configured for seamless AI assistance

**Language Support:**
- **Go**: Full IDE experience with `go.nvim`, debugging (DAP), and golangci-lint
- **Python**: LSP with jedi, black formatter, isort, rope refactoring
- **Kubernetes/Cloud**: Helm, YAML, Docker, JSON support
- **Documentation**: Markdown, MDX, TOML

**LSP & Tooling:**
- Automatic tool installation via Mason
- Configured language servers: `helm-ls`, `yamlls`, `pylsp`, `golangci-lint-langserver`
- Comprehensive linting: shellcheck, yamllint, protolint, sqlfluff

**Debugging:**
- DAP (Debug Adapter Protocol) support
- Go debugger (Delve) integration
- Python debugging configured
- Virtual text for inline variable inspection

**Remote Development:**
- SSH filesystem mounting via `remote-sshfs.nvim`
- Edit files on remote servers seamlessly

**Enhanced Editing:**
- Treesitter for syntax highlighting
- Surround operations for quick text manipulation
- Telescope fuzzy finder
- Neo-tree file explorer

## Installation

### Prerequisites

- macOS (configured for Apple Silicon Homebrew)
- [Homebrew](https://brew.sh/)
- Git
- Zsh (default on modern macOS)

### Basic Setup

1. **Clone the repository:**
   ```bash
   git clone --recurse-submodules https://github.com/dciangot/dotfiles.git ~/dotfiles
   ```

2. **Backup existing configurations:**
   ```bash
   mv ~/.zshrc ~/.zshrc.backup
   mv ~/.tmux.conf ~/.tmux.conf.backup
   mv ~/.config/nvim ~/.config/nvim.backup
   ```

3. **Create symbolic links:**
   ```bash
   ln -s ~/dotfiles/.zshrc ~/.zshrc
   ln -s ~/dotfiles/.tmux.conf ~/.tmux.conf
   ln -s ~/dotfiles/.config/nvim ~/.config/nvim
   ln -s ~/dotfiles/.local ~/.local
   ```

4. **Install dependencies:**
   ```bash
   # Install Homebrew packages
   brew install neovim tmux fzf zoxide ripgrep fd go python@3.10

   # Install Oh-My-Zsh (if not using submodule)
   # Already included as git submodule in this repo

   # Install Tmux Plugin Manager
   git clone https://github.com/tmux-plugins/tpm ~/.tmux/plugins/tpm
   ```

5. **Configure API keys (for AI features):**
   ```bash
   # Set Claude API key for Avante.nvim
   export ANTHROPIC_API_KEY="your-api-key-here"

   # GitHub Copilot authentication
   # Will be prompted in Neovim on first use
   ```

6. **Initialize plugins:**
   ```bash
   # Reload Zsh
   source ~/.zshrc

   # In Tmux, press: Ctrl-Space + I (to install plugins)

   # Neovim plugins install automatically via Lazy.nvim on first launch
   nvim
   ```

### Optional: Kubernetes Setup

```bash
# Install K3s via Lima
brew install lima
limactl start template://k3s

# Configure kubectl
export KUBECONFIG=~/.lima/k3s/copied-from-guest/kubeconfig.yaml

# Install kubectl and krew
brew install kubectl
brew install krew
```

## Usage

### Tmux Session Management

**Start new session for a project:**
```bash
# Launch fuzzy finder for project directories
./tmux-sessionizer
```

**Save current sessions:**
```bash
./tmux-session save
```

**Restore saved sessions:**
```bash
./tmux-session restore
```

### Neovim

**Launch Neovim:**
```bash
nvim
```

**AI Assistance:**
- Avante (Claude): Use `:Avante` commands
- Copilot: Auto-suggestions appear as you type

**Language Server:**
- Go: Automatic formatting, linting, and debugging
- Python: Full LSP with formatting and imports
- YAML/Helm: Linting and completion

### Zsh Shortcuts

- Current Kubernetes context displayed in prompt
- Use `z <directory>` for smart navigation (zoxide)
- Kubectl plugins available via krew

## Customization

### Adding New Zsh Plugins

Edit `.zshrc:13`:
```bash
plugins=(git kube-ps1 your-new-plugin)
```

### Adding Neovim Plugins

Create a new file in `.config/nvim/lua/plugins/`:
```lua
return {
  "username/plugin-name",
  config = function()
    -- configuration here
  end,
}
```

### Adding Tmux Plugins

Edit `.tmux.conf` and add:
```tmux
set -g @plugin 'username/plugin-name'
```

Then press `Ctrl-Space + I` to install.

## Technology Stack

**Core Tools:**
- Zsh + Oh-My-Zsh
- Neovim (LazyVim distribution)
- Tmux

**Development Languages:**
- Go
- Python 3.10+
- Shell scripting (Bash/Zsh)

**Infrastructure:**
- Kubernetes (K3s)
- Docker (Lima)
- Helm

**Package Managers:**
- Homebrew (macOS packages)
- Mason (Neovim LSP/tools)
- Lazy.nvim (Neovim plugins)
- TPM (Tmux plugins)
- Krew (kubectl plugins)

**AI Integration:**
- Anthropic Claude API
- GitHub Copilot

## Troubleshooting

### Tmux plugins not loading
```bash
# Ensure TPM is installed
git clone https://github.com/tmux-plugins/tpm ~/.tmux/plugins/tpm

# Install plugins: Ctrl-Space + I
```

### Neovim LSP not working
```bash
# Open Neovim and run
:Mason
# Install missing language servers from the UI
```

### Oh-My-Zsh submodule not initialized
```bash
git submodule update --init --recursive
```

### Kubernetes context not showing
```bash
# Ensure kube-ps1 plugin is enabled in .zshrc
# Check KUBECONFIG environment variable
echo $KUBECONFIG
```

## License

Personal dotfiles - feel free to use and adapt for your own needs.

## Credits

Built with:
- [Oh-My-Zsh](https://ohmyz.sh/)
- [LazyVim](https://www.lazyvim.org/)
- [Tmux Plugin Manager](https://github.com/tmux-plugins/tpm)
- [Catppuccin Theme](https://github.com/catppuccin/catppuccin)
