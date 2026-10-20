# linux-setup

Personal Arch Linux install scripts, post-install bootstrap and dotfiles for a Hyprland (Wayland) desktop. Everything is Bash scripts, package lists and config files; there is no build, test or lint step.

> **Warning:** `installer/archinstall.sh` partitions and **wipes the disk you select** (`wipefs` and `sgdisk --zap-all`). It asks for confirmation twice, but it is only meant to be run from the Arch live ISO on a machine you are happy to erase.

## What is in here

| Directory | Run as | Purpose |
|---|---|---|
| `installer/` | root, from the Arch live ISO (UEFI only) | Interactive base install: partitioning, `pacstrap`, chroot configuration, Limine boot loader |
| `bootstrap/` | regular user, on the installed system | Installs packages, runs per-feature setup scripts, symlinks the dotfiles |
| `dotfiles/` | via GNU Stow | Config packages that mirror `$HOME` |

## Installer

Run from inside `installer/`, because the scripts use `./utils.sh` and `./pacman.conf` by relative path:

```bash
cd installer && bash archinstall.sh
```

`archinstall.sh` checks for internet and UEFI, then prompts for the disk, hostname, username, timezone (default `Asia/Dhaka`), locale, EFI partition size (default 2G), root partition size (default 200G) and the root and user passwords. It then:

- refreshes mirrors with `reflector` (country is hardcoded to Bangladesh);
- wipes the disk and creates a GPT layout: EFI (FAT32), root (ext4) and home (ext4, rest of the disk);
- runs `pacstrap` with `base`, `linux`, firmware, Intel/AMD microcode, `base-devel`, `networkmanager`, `sudo`, `efibootmgr`, `limine`, `git`, `vim` and `zsh`;
- generates `fstab` and calls `chroot.sh` via `arch-chroot`.

`chroot.sh` sets the timezone, locale, hostname and passwords, creates the user (in `wheel`, with zsh), enables NetworkManager, installs Limine through `limine.sh` and rebuilds the initramfs. It grants the `wheel` group passwordless sudo.

Partition sizes must be given in `G`. NVMe disks are assumed to use `p1/p2/p3` partition names and all other disks `1/2/3`.

## Bootstrap

After the first boot, clone this repo to `~/linux-setup` (the stow step uses that path) and run, as the normal user:

```bash
bash bootstrap/setup.sh
```

`setup.sh`:

1. refreshes mirrors with `reflector` and runs `pacman -Syu`;
2. builds `paru` from the AUR if it is missing;
3. installs every `bootstrap/packages/*.txt` list except `aur.txt` with `pacman --needed`;
4. runs `nvidia.sh`, `shell.sh`, `docker.sh` and `bluetooth.sh`;
5. stows the `alacritty`, `hypr`, `shell`, `vim`, `walls` and `waybar` packages into `$HOME`;
6. enables `docker` and `fstrim.timer`.

Helper scripts:

- `nvidia.sh` exits early if no NVIDIA GPU is detected; otherwise it installs `nvidia-open-dkms` and related packages and writes `/etc/modprobe.d/nvidia.conf`. It only prints the `mkinitcpio` module and rebuild steps; it does not edit `mkinitcpio.conf`.
- `shell.sh` installs Oh My Zsh (keeping the existing `.zshrc`) plus the `zsh-autosuggestions` and `zsh-syntax-highlighting` plugins.
- `docker.sh` adds the user to the `docker` group (log out and in afterwards) and enables `docker.socket`.
- `bluetooth.sh` enables the `bluetooth` service.
- `network.sh` (disables `NetworkManager-wait-online`) and `git.sh` (sets global git name, email and default branch) are standalone and not called by `setup.sh`.

Package lists are one package per line, with blank lines and `#` comments ignored. Groups: `base`, `audio`, `browser`, `dev`, `fonts`, `hyprland`, `media`, and `aur`.

## Dotfiles

Each directory under `dotfiles/` is a GNU Stow package.

| Package | Contents |
|---|---|
| `alacritty` | Terminal colors, JetBrainsMono Nerd Font |
| `hypr` | Hyprland config (`hyprland.lua`) and `hyprpaper.conf` |
| `shell` | `.bash_profile` / `.zprofile` (start Hyprland on tty1), `.zshrc` (Oh My Zsh, `git sudo archlinux` plugins, fzf using `fd`) |
| `vim` | `.vimrc` plus `~/.vim/*.vim` modules; plugins are `git clone`d into `~/.vim/plugged` on first start, with no plugin manager |
| `walls` | Wallpaper image |
| `waybar` | Bar config and CSS |

To apply a single package manually: `stow --dir=dotfiles --target="$HOME" -S <package>`.

## Known limitations

- Mirror country (Bangladesh) and the default timezone are hardcoded.
- `bootstrap/setup.sh` stows from `$HOME/linux-setup/dotfiles`, so the repo must live at `~/linux-setup`.
- `bootstrap/packages/aur.txt` is skipped by `setup.sh`; nothing in the repo installs those packages yet.
- The Hyprland config assumes a 1920x1080@200 monitor and sets NVIDIA environment variables.
