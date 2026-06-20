# CachyOS Desktop Ansible Playbook

Local-only Ansible playbook to provision a CachyOS desktop: third-party
repos, packages, firewall, fonts, shell, terminal, browser policy, and
editor. Targets `localhost` with `connection: local` — run it on the
box, not against it.

## Quick Start

**One-time: install required Ansible collections**
```sh
ansible-galaxy collection install -r requirements.yml
```

**Local run** (on the CachyOS box itself)
```sh
ansible-playbook site.yml --ask-become-pass
```

**Remote run** (from your Mac against the CachyOS box)
```sh
# 1. Fill in your box's IP and username in inventory_remote.yml
# 2. Copy your SSH key to the box (one-time)
ssh-copy-id daniel@<box-ip>
# 3. Run
ansible-playbook -i inventory_remote.yml site.yml --ask-become-pass
```

**Partial runs by tag**
```sh
ansible-playbook site.yml --ask-become-pass --tags fonts,terminal
ansible-playbook -i inventory_remote.yml site.yml --ask-become-pass --tags aur
```

**Dry run**
```sh
ansible-playbook site.yml --ask-become-pass --check --diff
```

Tags available: `os_update`, `repos`, `packages` (covers pacman + aur),
`pacman`, `ufw`, `aur`, `fonts`, `shell`, `terminal`, `firefox`, `editor`.

## Layout

```
.
├── ansible.cfg
├── inventory.yml                # localhost, connection=local
├── requirements.yml             # community.general, ansible.posix, kewlfft.aur
├── site.yml                     # entrypoint
├── arch-playbook.md             # this file
└── roles/
    ├── os_update/               # cachyos-rate-mirrors + keyring + pacman -Syu
    ├── repos/                   # sublime-text + lizardbyte third-party repos
    ├── packages_pacman/         # pacman packages (official + 3rd-party repos)
    ├── ufw/                     # UFW policy (deny incoming, trust tailscale0)
    ├── packages_aur/            # AUR packages via paru
    ├── fonts/                   # Nerd Fonts (manual zip extraction)
    ├── shell/                   # zsh + Oh My Zsh + zsh-syntax-highlighting
    ├── terminal/                # alacritty + Dracula theme
    ├── firefox/                 # enterprise policies.json (Dracula theme)
    └── editor/                  # LazyVim starter
```

Execution order in [site.yml](site.yml):
`os_update → repos → packages_pacman → ufw → packages_aur → fonts →
shell → terminal → firefox → editor`.

## Roles

### `os_update`

[roles/os_update/tasks/main.yml](roles/os_update/tasks/main.yml)

1. Refreshes CachyOS mirrors with `cachyos-rate-mirrors`
2. Updates `archlinux-keyring` and `cachyos-keyring` first (avoids
   signature failures on stale systems)
3. Runs `pacman -Syu`
4. Prints a reminder to reboot if a `linux*` package was upgraded

Toggle mirror refresh via `os_update_refresh_mirrors` in
[defaults/main.yml](roles/os_update/defaults/main.yml).

### `repos`

[roles/repos/tasks/main.yml](roles/repos/tasks/main.yml)

Configures the only two third-party pacman repos that have direct
upstream support for Arch:

| Repo | Source | Signing |
|---|---|---|
| Sublime Text | `https://download.sublimetext.com/arch/stable/x86_64` | GPG key `8A8F901A`, fetched from `download.sublimetext.com` |
| LizardByte (Sunshine) | `https://github.com/LizardByte/pacman-repo/releases/latest/download` | `SigLevel = Optional` (releases signed via GitHub) |

The Sublime Text task ([sublime_text.yml](roles/repos/tasks/sublime_text.yml))
imports and locally-signs the GPG key only if it isn't already trusted —
safe to re-run.

LizardByte ([lizardbyte.yml](roles/repos/tasks/lizardbyte.yml)) just adds
the repo block; no key import needed.

Both repos are appended to `/etc/pacman.conf` via `blockinfile` with
ANSIBLE-MANAGED markers, so the role is idempotent.

### `packages_pacman`

[roles/packages_pacman/tasks/main.yml](roles/packages_pacman/tasks/main.yml)
— installs the list in [defaults/main.yml](roles/packages_pacman/defaults/main.yml):

- **Shells / TUI:** `zsh`, `starship` *(prompt — replaces CachyOS's default p10k)*, `htop`, `btop`, `nvtop`, `nload`, `dysk`, `tmux`, `fastfetch`
- **Networking:** `tailscale`, `openssh`, `curl`, `wget`, `speedtest-cli`
- **Browsers:** `firefox` *(Mozilla binary from `extra`, not the flatpak)*
- **Communication:** `discord`, `signal-desktop`
- **Media:** `vlc`, `mpv`, `gimp`
- **Files / remote:** `filezilla`, `remmina`, `okular`
- **Gaming:** `steam` (multilib is on by default in CachyOS)
- **App store:** `cosmic-store` (COSMIC desktop's software store)
- **Containers:** `docker`, `docker-buildx`, `docker-compose`, `ctop`
- **Editors / terminal:** `nano`, `neovim`, `alacritty`, `obsidian`, `sublime-text`,
  `sunshine` *(last two come from third-party repos configured in `repos`)*
- **LazyVim deps:** `git`, `ripgrep`, `fd`, `lazygit`, `unzip`

Also enables `tailscaled` (toggle with `enable_tailscaled`), `sshd`
(toggle with `enable_sshd`), and `docker` (toggle with `enable_docker`).
Docker group membership for the target user is added by default — see
the warning below.

> The role just enables `sshd` with the distro defaults. Hardening
> (key-only auth, custom port, firewall rules) is intentionally not
> automated — review `/etc/ssh/sshd_config` and your firewall before
> exposing the host beyond a trusted network.

> **Docker group = root.** Anyone in the `docker` group can run
> privileged containers, mount the host filesystem, and trivially
> escalate to root. The `docker_users` default adds your login user for
> convenience; set it to `[]` and use `sudo docker` if you'd rather not
> grant that. Rootless Docker is the proper alternative — out of scope
> here.

### `ufw`

[roles/ufw/tasks/main.yml](roles/ufw/tasks/main.yml)

Configures and enables UFW, which ships pre-installed on CachyOS — no
package install needed.

- **Default incoming → `deny`** — all unsolicited inbound traffic
  blocked on Ethernet and Wi-Fi. Outgoing and established/related
  unaffected.
- **`tailscale0` → allow in** — all traffic in on the Tailscale
  interface is permitted, so SSH, Sunshine, etc. are reachable from
  your tailnet.

**Net effect**
- SSH reachable only over Tailscale
- Sunshine reachable only over Tailscale
- LAN/Wi-Fi: incoming blocked, outgoing fine
- Loopback: unaffected (UFW special-cases it)

Tweak in [defaults/main.yml](roles/ufw/defaults/main.yml):

- `ufw_default_incoming` — change to `reject` to send ICMP unreachable
  instead of silently dropping
- `ufw_trusted_interfaces` — add more interfaces to allow all-in

### `packages_aur`

[roles/packages_aur/tasks/main.yml](roles/packages_aur/tasks/main.yml)
— installs the list in [defaults/main.yml](roles/packages_aur/defaults/main.yml)
via paru:

- `google-chrome`
- `hexchat` *(moved from pacman — dropped from official Arch repos)*
- `brave-bin`
- `librewolf-bin` *(privacy-focused Firefox fork; `-bin` avoids compiling from Firefox source)*
- `moonlight-qt`
- `postman-bin`
- `gitkraken`
- `balena-etcher` *(USB image flasher)*
- `visual-studio-code-bin` *(Microsoft's official build — full Marketplace; swap for `code` in `extra` for the FOSS alternative)*
- `claude-desktop-bin`
- `1password` *(AUR is the official path per 1Password's docs)*
- `proton-vpn-gtk-app`
- `proton-mail-bin`

Uses `kewlfft.aur.aur` and runs as `target_user` (paru refuses root, by
design).

> **`claude-desktop` variants in AUR:** `claude-desktop` (default),
> `claude-desktop-bin`, `claude-desktop-native`, `claude-desktop-appimage`.
> Swap by editing `aur_packages`.

### `fonts`

[roles/fonts/tasks/main.yml](roles/fonts/tasks/main.yml) — installs Nerd
Fonts to `/usr/local/share/fonts/NerdFonts/<Family>/` from the
[v3.4.0 release](https://github.com/ryanoasis/nerd-fonts/releases/tag/v3.4.0).

Families installed:
JetBrainsMono, IosevkaTermSlab, Hack, FiraCode, SourceCodePro, Meslo,
RobotoMono.

**Idempotency:** writes a `.installed-<version>` marker per family. To
upgrade, bump `nerd_fonts_version` in
[defaults/main.yml](roles/fonts/defaults/main.yml) — the marker mismatch
triggers re-extraction and the `Refresh font cache` handler runs `fc-cache -fv`.

### `shell`

[roles/shell/tasks/main.yml](roles/shell/tasks/main.yml)

1. Installs Oh My Zsh unattended with `--keep-zshrc` (only creates
   `~/.oh-my-zsh`; doesn't write a `.zshrc`)
2. Clones `zsh-users/zsh-syntax-highlighting` into the OMZ custom
   plugins directory
3. Renders a **managed `.zshrc`** from
   [templates/zshrc.j2](roles/shell/templates/zshrc.j2) that:
   - Sources Oh My Zsh directly (bypasses
     `/usr/share/cachyos-zsh-config/cachyos-config.zsh`, which would
     otherwise load Powerlevel10k and clobber Starship)
   - Sets `ZSH_THEME=""` and `plugins=(git zsh-syntax-highlighting)`
   - Initialises Starship: `eval "$(starship init zsh)"`
   - Sources `~/.zshrc.local` at the end if it exists — drop your
     personal aliases/functions there to survive playbook re-runs
4. `chsh`'s the target user to zsh

The first run backs up the existing `.zshrc` (timestamped suffix added
by Ansible's `backup: true`). The new login shell only takes effect on
next login. Starship reads `~/.config/starship.toml` if present —
otherwise it uses sensible defaults. Run `starship preset --list` to
see preset configs you can drop in.

### `terminal`

[roles/terminal/tasks/main.yml](roles/terminal/tasks/main.yml)

1. Clones [`dracula/alacritty`](https://github.com/dracula/alacritty)
   into `~/.config/alacritty/dracula`
2. Renders [alacritty.toml.j2](roles/terminal/templates/alacritty.toml.j2)
   to `~/.config/alacritty/alacritty.toml` — imports the Dracula `.toml`
   and sets `JetBrainsMono Nerd Font`

Font family and size are vars in
[defaults/main.yml](roles/terminal/defaults/main.yml).

### `firefox`

[roles/firefox/tasks/main.yml](roles/firefox/tasks/main.yml)

Writes a system-wide Firefox enterprise policy at
`/etc/firefox/policies/policies.json` to install add-ons by URL. Default
list installs the official [Dracula Dark Theme](https://addons.mozilla.org/en-US/firefox/addon/dracula-dark-colorscheme/).

> **One-click follow-up:** Firefox installs themes via policy but doesn't
> auto-activate them. On first launch you'll see a notification — click
> *Enable* on the Dracula theme. Subsequent launches keep it active.

Add more themes/extensions by appending AMO `latest.xpi` URLs to
`firefox_extensions_to_install` in
[defaults/main.yml](roles/firefox/defaults/main.yml).

### `editor`

[roles/editor/tasks/main.yml](roles/editor/tasks/main.yml)

1. Backs up any existing `~/.config/nvim` (timestamped `.bak.<epoch>`
   suffix) — only if it isn't already a git checkout
2. Clones the [LazyVim starter](https://github.com/LazyVim/starter)
   into `~/.config/nvim`
3. Removes the starter's `.git` so you can put your own VCS on it

LazyVim does its plugin sync the first time you launch `nvim` —
intentional, not Ansible's job.

## Customization

Each role exposes its knobs through `defaults/main.yml`:

- Add/remove pacman packages → [packages_pacman/defaults/main.yml](roles/packages_pacman/defaults/main.yml)
- Add/remove AUR packages → [packages_aur/defaults/main.yml](roles/packages_aur/defaults/main.yml)
- UFW policy → [ufw/defaults/main.yml](roles/ufw/defaults/main.yml)
- Bump Nerd Fonts version → [fonts/defaults/main.yml](roles/fonts/defaults/main.yml)
- Change OMZ plugins → [shell/defaults/main.yml](roles/shell/defaults/main.yml)
- Change Alacritty font → [terminal/defaults/main.yml](roles/terminal/defaults/main.yml)
- Add Firefox extensions/themes → [firefox/defaults/main.yml](roles/firefox/defaults/main.yml)

## Out of Scope

- Dotfiles management (`.zshrc` content beyond the plugins line, `git`
  config, etc.) — to be covered separately.
- GPU drivers, kernel choice — CachyOS handles these at install time.
- Window manager / DE config.

## Notes

- CachyOS ships with `paru`, Chaotic-AUR, and `multilib` enabled by
  default — the playbook assumes those.
- The play uses `--ask-become-pass`; passwordless sudo would let you
  drop the flag.
- All roles are idempotent — re-running is the supported way to keep
  the system in sync with the playbook.
