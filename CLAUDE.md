# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## What this repo is

Personal Arch Linux install and setup scripts plus dotfiles for a Hyprland (Wayland) desktop. There is no build, test, or lint step; everything is Bash scripts, package lists, and config files.

Three parts, run in this order on a new machine:

1. `installer/` - run as root from the Arch live ISO (UEFI only). Wipes a disk, installs the base system, boots with Limine.
2. `bootstrap/` - run as the regular user on the installed system. Installs packages, runs the per-feature scripts, and stows the dotfiles.
3. `dotfiles/` - GNU Stow packages, symlinked into `$HOME` by `bootstrap/setup.sh`.

## Running

```bash
# From the Arch live ISO, as root. Must be run from inside installer/:
# archinstall.sh uses ./utils.sh and ./pacman.conf relative paths.
cd installer && bash archinstall.sh

# After first boot, as the normal user (uses sudo internally):
bash bootstrap/setup.sh
```

`bootstrap/setup.sh` stows from `$HOME/linux-setup/dotfiles` (hardcoded), so the repo is expected to be cloned to `~/linux-setup`.

## installer/

- `archinstall.sh` - interactive: picks a disk, prompts for hostname, username, timezone (default `Asia/Dhaka`), locale, EFI size (default 2G), root size (default 200G), and root/user passwords. Checks internet and UEFI, copies `pacman.conf`, refreshes mirrors with reflector (`--country Bangladesh`), wipes the disk, creates GPT partitions (EFI fat32, root ext4, home ext4 on the rest), runs `pacstrap` (base, linux, firmware, Intel/AMD microcode, base-devel, networkmanager, sudo, efibootmgr, limine, git, vim, zsh), generates fstab, copies all `*.sh` into `/mnt`, then calls `chroot.sh` via `arch-chroot`.
- `chroot.sh` - runs inside the chroot with positional args `DISK ROOT_PART HOSTNAME USERNAME TIMEZONE LOCALE`. Sets timezone, locale, hostname, `/etc/hosts`, passwords; creates the user in `wheel` with zsh; enables NetworkManager and masks `NetworkManager-wait-online`; runs `limine.sh`; `mkinitcpio -P`.
- `limine.sh` - args `DISK ROOT_PART`. Copies the Limine UEFI binary, creates an `efibootmgr` entry (partition 1), writes `/boot/limine.conf` with microcode then initramfs modules.
- `utils.sh` - sourced helpers: `info`, `warn`, `error` (exits 1), `confirm` (y/N prompt), `step` (numbered step header). Sets `set -eEuo pipefail`.
- `pacman.conf` - installed to the live ISO and the target: color, `ParallelDownloads = 6`, core/extra/multilib enabled.

## bootstrap/

- `setup.sh` - entry point. Installs reflector and refreshes mirrors, `pacman -Syu`, builds `paru` from the AUR if missing, installs every `bootstrap/packages/*.txt` list except `aur.txt` via `pacman --needed`, runs `nvidia.sh`, `shell.sh`, `docker.sh`, `bluetooth.sh`, stows `alacritty hypr shell vim walls waybar`, enables `docker` and `fstrim.timer`.
- `nvidia.sh` - exits early if `lspci` shows no NVIDIA GPU; installs `nvidia-open-dkms` and related packages, writes `/etc/modprobe.d/nvidia.conf` (`nvidia_drm modeset=1`). Only prints the mkinitcpio module/rebuild steps; does not edit `/etc/mkinitcpio.conf`.
- `shell.sh` - installs Oh My Zsh (unattended, keeps the existing `.zshrc`) and the `zsh-autosuggestions` / `zsh-syntax-highlighting` plugins if missing.
- `docker.sh` - adds `$USER` to the `docker` group, enables `docker.socket`, disables `docker.service` autostart. Needs logout/login.
- `bluetooth.sh` - enables the `bluetooth` service.
- `network.sh` - disables `NetworkManager-wait-online.service`. Not called by `setup.sh`.
- `git.sh` - prompts for name/email and sets global git config, `init.defaultBranch main`. Not called by `setup.sh`.
- `packages/*.txt` - one package per line; blank lines and `#` comments are ignored. Groups: `base`, `audio`, `browser`, `dev`, `fonts`, `hyprland`, `media`, plus `aur.txt`.

## dotfiles/

Each top-level directory is a Stow package whose contents mirror `$HOME`:

- `alacritty` - terminal colors, JetBrainsMono Nerd Font.
- `hypr` - `hyprland.lua` (Hyprland config in Lua: 1920x1080@200 monitor, NVIDIA env vars, SUPER keybinds, autostarts alacritty/nm-applet/waybar/hyprpaper) and `hyprpaper.conf` (wallpaper from `~/.config/walls`).
- `shell` - `.bash_profile` / `.zprofile` auto-start Hyprland (`exec start-hyprland`) on tty1; `.zshrc` is Oh My Zsh with `git sudo archlinux` plugins, `EDITOR=vim`, fzf using `fd`.
- `vim` - `.vimrc` sources `~/.vim/{options,keybinds,plugins,colors,fzf}.vim`. `plugins.vim` is a minimal self-managed loader: it `git clone`s each plugin into `~/.vim/plugged` on first start (gitignored) and adds it to `runtimepath`; no plugin manager. Leader is Space.
- `walls` - wallpaper image.
- `waybar` - bar config and Tokyo Night-style CSS.

## Conventions when adding or changing things

- Scripts start with `#!/usr/bin/env bash` and `set -euo pipefail` (installer scripts get `-eE` via `utils.sh`).
- Package manager is `pacman` with `--needed --noconfirm`. To add a package, add it to the right `bootstrap/packages/*.txt` rather than to a script. `paru` is installed for AUR packages.
- Bootstrap scripts run as the normal user and call `sudo` per command; installer scripts run as root with no `sudo`.
- Keep scripts re-runnable: guard installs and clones with existence checks (`command -v`, `[[ -d ... ]]`), as `setup.sh` and `shell.sh` do.
- New per-feature bootstrap scripts must be added to the call list in `setup.sh` to run; new dotfile packages must be added to the `stow` line in `setup.sh`.
- Use the `==> ...` echo style for progress (or `info`/`step` in the installer).

## Quirks and gotchas

- `installer/archinstall.sh` is destructive: `wipefs -af` and `sgdisk --zap-all` on the selected disk (after two confirmations). Never run it outside a live ISO.
- Partition naming assumes `nvme` disks use `p1/p2/p3` and everything else `1/2/3`; EFI and root sizes must be given in `G`.
- Root and user passwords are briefly written to `/mnt/root-password` and `/mnt/user-password` (mode 600) and deleted at the end of `chroot.sh`.
- `chroot.sh` grants the `wheel` group passwordless sudo (`NOPASSWD: ALL` in `/etc/sudoers.d/00-wheel`).
- `aur.txt` is skipped by `setup.sh`; nothing in the repo installs those packages yet.
- `setup.sh` enables `docker` (`enable --now`) after `docker.sh` disabled `docker.service`, so the final state is docker enabled.
- Mirror country (`Bangladesh`) and timezone default (`Asia/Dhaka`) are hardcoded.
- `dotfiles/vim/.vim/fzf.vim` contains its keymaps twice (duplicated block).
