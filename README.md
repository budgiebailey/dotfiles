# dotfiles
sudo pacman -S --needed git stow zsh starship ghostty nano micro eza bat zoxide \
  zsh-autosuggestions zsh-syntax-highlighting github-cli ttf-jetbrains-mono-nerd

cd ~/dotfiles && stow -t ~ zsh starship ghostty git nano
