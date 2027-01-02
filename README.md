# dotfiles

Configs for zsh, Starship, Ghostty, Git and nano, managed with [GNU Stow](https://www.gnu.org/software/stow/). Written for Arch Linux.

## Restore

### 1. Install packages

```bash
sudo pacman -S --needed git openssh stow zsh starship ghostty nano micro eza bat zoxide \
  zsh-autosuggestions zsh-syntax-highlighting github-cli ttf-jetbrains-mono-nerd
```

```bash
sudo zypper addrepo https://download.opensuse.org/repositories/shells:zsh-users:zsh-autosuggestions/openSUSE_Tumbleweed/shells:zsh-users:zsh-autosuggestions.repo
sudo zypper addrepo https://download.opensuse.org/repositories/shells:zsh-users:zsh-syntax-highlighting/openSUSE_Tumbleweed/shells:zsh-users:zsh-syntax-highlighting.repo
sudo zypper refresh
sudo zypper install zsh-autosuggestions zsh-syntax-highlighting

sudo zypper install git openssh stow zsh starship ghostty nano micro-editor eza bat zoxide \
  zsh-autosuggestions zsh-syntax-highlighting gh jetbrains-mono-fonts
```

### 2. Clone

```bash
git clone https://github.com/budgiebailey/dotfiles ~/dotfiles
cd ~/dotfiles
```

### 3. Back up existing configs

Stow won't overwrite real files.

```bash
for f in .zshrc .gitconfig .nanorc .config/starship.toml .config/ghostty/config; do
  [ -e ~/$f ] && [ ! -L ~/$f ] && mv ~/$f ~/$f.bak
done
```

### 4. Link

```bash
mkdir -p ~/.config
stow -n -v -t ~ zsh starship ghostty git nano   # dry run
stow -t ~ zsh starship ghostty git nano
```

### 5. Change shell

```bash
chsh -s /usr/bin/zsh
```

Log out and back in.

## SSH key and GitHub

Git signs every commit and tag with `~/.ssh/id_ed25519`. Restore it from a backup, or make a new one:

```bash
ssh-keygen -t ed25519
```

Set permissions:

```bash
chmod 700 ~/.ssh
chmod 600 ~/.ssh/id_ed25519
chmod 644 ~/.ssh/id_ed25519.pub
```

Log in (choose SSH and upload the key when asked), then add it as a signing key:

```bash
gh auth login
gh auth refresh -h github.com -s admin:ssh_signing_key
gh ssh-key add ~/.ssh/id_ed25519.pub --type signing
echo "$(git config user.email) $(cat ~/.ssh/id_ed25519.pub)" > ~/.ssh/allowed_signers
```

## Test

### GitHub login

```bash
ssh -T git@github.com
gh auth status
```

### Signing

```bash
cd "$(mktemp -d)" && git init -q
git commit --allow-empty -m "signing test"
git log --show-signature -1   # expect: Good "git" signature
```

### Verified on GitHub

From the same folder:

```bash
gh repo create signing-test --private --source=. --push
gh api repos/budgiebailey/signing-test/commits --jq '.[0].commit.verification'
```

Expect `"verified": true`, then delete the test repo in its Settings page.

### Shell and links

```bash
echo $SHELL   # /usr/bin/zsh
readlink -f ~/.zshrc ~/.gitconfig ~/.nanorc ~/.config/starship.toml ~/.config/ghostty/config
```

Each path should point into `~/dotfiles`.

## Troubleshooting

- **`which: command not found`**: Arch doesn't include it by default. Use `chsh -s /usr/bin/zsh`.
- **Missing zsh plugin errors**: `sudo pacman -S --needed zsh-autosuggestions zsh-syntax-highlighting`, then `exec zsh`.
- **Icons show as boxes over SSH**: install a Nerd Font on the computer you're connecting from and select it in your terminal.
