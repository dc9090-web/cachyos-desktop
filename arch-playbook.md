# CachyOS Desktop Ansible Playbook

Ansible playbook to provision a CachyOS desktop: system upgrade,
third-party repos, packages, firewall, game streaming host, fonts, shell,
terminal, browser policy, and editor. Run it on the box itself (the
default inventory targets `localhost`) or against it over SSH.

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

SSH host keys are verified (the sudo password travels over this
connection). `ssh-copy-id` records the box's key on first contact; after
reinstalling the box, clear the old one with `ssh-keygen -R <box-ip>`.

**First run on a fresh install — expect one reboot**

The system upgrade almost always replaces the running kernel. When it
does, the play stops right after `os_update` and asks for a reboot (see
[`os_update`](#os_update)). Reboot, run the same command again, and it
carries on through the rest.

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
`pacman`, `ufw`, `aur`, `moonshine`, `fonts`, `shell`, `terminal`,
`firefox`, `editor`, `claude_code`.

## Layout

```
.
├── ansible.cfg
├── inventory.yml                # localhost, connection=local
├── inventory_remote.yml         # the box over SSH
├── requirements.yml             # community.general
├── .ansible-lint                # lint config (ansible-lint passes clean)
├── site.yml                     # entrypoint
├── arch-playbook.md             # this file
└── roles/
    ├── os_update/               # cachyos-rate-mirrors + keyring + pacman -Syu + reboot gate
    ├── repos/                   # sublime-text + yutani third-party repos
    ├── packages_pacman/         # pacman packages (official + 3rd-party repos)
    ├── ufw/                     # UFW policy (deny incoming, trust tailscale0)
    ├── packages_aur/            # AUR packages via paru
    ├── moonshine/               # Moonshine streaming host: service + LAN firewall rules
    ├── fonts/                   # Nerd Fonts (manual zip extraction)
    ├── shell/                   # zsh + Oh My Zsh + zsh-syntax-highlighting
    ├── terminal/                # alacritty + Dracula theme
    ├── firefox/                 # enterprise policies.json (Dracula theme)
    ├── editor/                  # LazyVim starter
    └── claude_code/             # ~/AI workspace, status line, Claude Code settings.json
```

Execution order in [site.yml](site.yml):
`os_update → repos → packages_pacman → ufw → packages_aur → moonshine →
fonts → shell → terminal → firefox → editor → claude_code`.

## Roles

### `os_update`

[roles/os_update/tasks/main.yml](roles/os_update/tasks/main.yml)

1. Refreshes CachyOS mirrors with `cachyos-rate-mirrors`
2. Updates `archlinux-keyring` and `cachyos-keyring` first (avoids
   signature failures on stale systems)
3. Runs `pacman -Syu`
4. Checks whether the running kernel's modules are still on disk
   (`/usr/lib/modules/$(uname -r)`). pacman deletes them when it upgrades
   the kernel, and until the box reboots nothing can load a module that
   isn't loaded already: Docker and `tailscaled` may fail to start, UFW
   saves multi-port rules without applying them, and Moonshine gets no
   input devices. So if they are gone, the play **stops here** with a
   `REBOOT REQUIRED` message. Reboot and re-run; the second run finds
   nothing to upgrade and continues.

Knobs in [defaults/main.yml](roles/os_update/defaults/main.yml):

- `os_update_refresh_mirrors` — set `false` to skip the mirror ranking
- `os_update_stop_if_reboot_needed` — set `false` to carry on with a stale
  kernel anyway (the message is still printed)

### `repos`

[roles/repos/tasks/main.yml](roles/repos/tasks/main.yml)

Configures two third-party pacman repos:

| Repo | Source | Signing |
|---|---|---|
| Sublime Text | `https://download.sublimetext.com/arch/stable/x86_64` | GPG key `1EDDE2CDFC025D17F6DA9EC0ADAE6AD28A8F901A`, fetched from `download.sublimetext.com` and trusted by full fingerprint |
| Yutani | `https://github.com/dc9090-web/yutani-repo/releases/download/$arch` | `SigLevel = Required`; GPG key `0839A301A0D74BF69A1CF2F6513E4FFAAE611ADF`, fetched from the [yutani-repo](https://github.com/dc9090-web/yutani-repo) GitHub repository |

Both tasks ([sublime_text.yml](roles/repos/tasks/sublime_text.yml),
[yutani.yml](roles/repos/tasks/yutani.yml)) import and locally-sign the
GPG key only if it isn't already trusted — safe to re-run.

Sublime Text is appended to `/etc/pacman.conf` via `blockinfile` with
ANSIBLE-MANAGED markers. Yutani uses `ini_file` on the `[yutani]` section
instead, so a box where the repo was already added with its own
`setup.sh` (which writes no markers) doesn't end up with the section
twice. Either way the role is idempotent.

[remove_lizardbyte.yml](roles/repos/tasks/remove_lizardbyte.yml) removes
the LizardByte repo block that earlier versions of this playbook added
for Sunshine. Sunshine has been replaced by Moonshine (see
[`moonshine`](#moonshine)); the task is a no-op on a fresh box.

### `packages_pacman`

[roles/packages_pacman/tasks/main.yml](roles/packages_pacman/tasks/main.yml)
— installs the list in [defaults/main.yml](roles/packages_pacman/defaults/main.yml):

- **Shells / TUI:** `zsh`, `starship` *(prompt — replaces CachyOS's default p10k)*, `htop`, `btop`, `nvtop`, `nload`, `dysk`, `tmux`, `fastfetch`
- **Networking:** `tailscale`, `openssh`, `curl`, `wget`, `speedtest-cli`, `proton-vpn-gtk-app`
- **Browsers:** `firefox` *(Mozilla binary, not the flatpak)*, `librewolf` *(privacy-focused Firefox fork)*, `brave-bin`
- **Communication:** `discord`, `signal-desktop`, `proton-mail-bin`
- **Media:** `vlc`, `mpv`, `gimp`
- **Files / remote:** `filezilla`, `remmina`, `okular`, `etcher-bin` *(USB image flasher)*
- **Gaming:** `steam` (multilib is on by default in CachyOS), `moonlight-qt` *(streaming client; the host side is [`moonshine`](#moonshine))*
- **App store:** `cosmic-store` (COSMIC desktop's software store)
- **Containers:** `docker`, `docker-buildx`, `docker-compose`, `ctop`
- **Editors / terminal:** `nano`, `neovim`, `alacritty`, `obsidian`,
  `sublime-text` *(from the third-party repo configured in `repos`)*
- **AI:** `claude-code` *(Claude Code CLI)*, `claude-desktop` *(official desktop app)* — both from the `cachyos` repo
- **Yutani** *(all from the `yutani` repo configured in `repos`)*: `yutani`,
  `whatsapp-cosmic-git`, and the COSMIC panel applets `yutani-sysmon`,
  `yutani-net-traffic`, `yutani-ai-usage`, `yutani-weather`, `yutani-vpn`
- **LazyVim deps:** `git`, `ripgrep`, `fd`, `lazygit`, `unzip`

> **Repo first, AUR second.** CachyOS repackages a lot of popular AUR
> software (`brave-bin`, `etcher-bin`, `proton-mail-bin`, `claude-desktop`,
> …), and `librewolf`, `moonlight-qt` and `proton-vpn-gtk-app` are in the
> official repos. Anything `pacman -Si <name>` can find belongs in this
> list, not in `aur_packages`: it installs faster, needs no build, and
> doesn't break when the AUR package is deleted — which is what happened
> to `librewolf-bin` and `claude-desktop-bin`.

Packages in `pacman_packages_absent` are removed first if present —
currently just `sunshine`, so boxes provisioned before the switch to
Moonshine converge. The removal is deliberately not recursive: on a box
that had Sunshine, `pacman -Rs` would also take `libayatana-appindicator`,
which `claude-desktop` uses for its tray icon.

> **Yutani applets need two manual steps.** Installing only makes them
> available: add them in *Settings → Desktop → Panel → Applets* (search
> for *Yutani*). Weather needs your own OpenWeather API key and AI Usage a
> Claude sign-in, both entered in the applet's settings and kept in the
> system keyring — neither is something the playbook should hold.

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

Configures and enables UFW. It ships pre-installed on CachyOS; the role
still makes sure the package is present and that `ufw.service` is enabled,
since on Arch `ufw enable` alone doesn't bring the firewall back at boot.

- **Default incoming → `deny`** — all unsolicited inbound traffic
  blocked on Ethernet and Wi-Fi. Outgoing and established/related
  unaffected.
- **`tailscale0` → allow in** — all traffic in on the Tailscale
  interface is permitted, so SSH, Moonshine, etc. are reachable from
  your tailnet.

**Net effect**
- SSH reachable only over Tailscale
- Moonshine reachable over Tailscale, and from the LAN on its own ports
  only (rules added by the [`moonshine`](#moonshine) role)
- LAN/Wi-Fi: all other incoming blocked, outgoing fine
- Loopback: unaffected (UFW special-cases it)

> **Docker bypasses UFW.** Docker writes its own iptables rules, so a
> container port published with `-p 8080:80` is reachable from the LAN
> whatever UFW says. Publish to loopback (`-p 127.0.0.1:8080:80`) for
> anything that shouldn't be exposed.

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
- `moonshine-bin` *(streaming host for Moonlight clients, replaces Sunshine; prebuilt, so no Rust toolchain — configured by the [`moonshine`](#moonshine) role)*
- `postman-bin`
- `gitkraken`
- `visual-studio-code-bin` *(Microsoft's official build — full Marketplace; swap for `code` in `extra` for the FOSS alternative)*
- `1password` *(AUR is the official path per 1Password's docs)*

Only packages that exist nowhere but the AUR are listed here — see the
note under [`packages_pacman`](#packages_pacman).

Runs `paru -S --needed --noconfirm` once per package as `target_user`
(paru refuses root, by design). An entry can set `skip: true` to be left
out with a reminder to install it by hand.

> **Passwordless pacman, only while paru runs.** paru calls `sudo pacman`
> to install what it builds, and a sudo timestamp can expire mid-run, so
> the role drops `/etc/sudoers.d/paru-pacman` (NOPASSWD for
> `/usr/bin/pacman`) before the builds and **removes it afterwards**, even
> if a build fails. It must not stay: passwordless pacman is passwordless
> root, because a package's install script runs as root. Earlier versions
> of this playbook left the file in place — the next run cleans it up.

### `moonshine`

[roles/moonshine/tasks/main.yml](roles/moonshine/tasks/main.yml)

Sets up [Moonshine](https://github.com/hgaiser/moonshine), the streaming
host that `moonlight-qt` (or any Moonlight client) connects to. The
`moonshine-bin` package itself comes from `packages_aur`; this role does
the *Enable the service* and *Open the firewall* steps from Moonshine's
README:

1. Enables lingering for the target user (`loginctl enable-linger`), so
   Moonshine can run applications while nobody is logged in.
2. Adds the target user to the `input` group (`usermod -aG input`), so
   streamed games can read Moonshine's virtual gamepads when streaming
   headless. Takes effect at the next login.
3. Enables and starts `moonshine@<target_user>.service`. The first start
   writes a default `~/.config/moonshine/config.toml` and the pairing
   certificates.
4. Adds two UFW rules, commented `Moonshine`, that allow its ports from
   the local network only:

   | Protocol | Ports | Use |
   |---|---|---|
   | TCP | 47984, 47989, 48010 | pairing, application list, start of stream |
   | UDP | 47998, 47999, 48000, 48001 | video, control/input, audio, microphone |
   | UDP | 5353 | automatic discovery |

   The control panel (47990) is not opened — Moonshine serves it on
   loopback only: `https://127.0.0.1:47990`.
5. Prints a reboot reminder if the running kernel's modules are no longer
   on disk (see below).

Knobs in [defaults/main.yml](roles/moonshine/defaults/main.yml):

- `moonshine_enable_service` — set `false` to install without starting it
- `moonshine_open_firewall` — set `false` to stay Tailscale-only
- `moonshine_allowed_cidrs` — networks allowed in. Defaults to the network
  of the default route (e.g. `192.168.18.0/24`); set it explicitly if the
  default route isn't your LAN, for instance while a full-tunnel VPN is up
- `moonshine_enable_linger` — set `false` if you only stream while
  logged in
- `moonshine_add_input_group` — set `false` if you only stream with an
  active desktop session. Members of `input` can read every input device,
  keyboards included, so this is a small trade of isolation for headless
  gamepad support

> **Never open these ports to the internet** or forward them on the
> router. To stream from outside the house, use Tailscale — `tailscale0`
> is already trusted by the `ufw` role.

> **Reboot after a kernel upgrade.** Moonshine needs the `uinput`, `uhid`
> and `cuse` kernel modules for its virtual keyboard, mouse and gamepads,
> and its multi-port UFW rules need `xt_multiport`. If `os_update` just
> upgraded the kernel, none of those can be loaded until the box reboots:
> the service starts and clients can pair, but their input goes nowhere,
> and UFW saves the rules without applying them. Everything comes up on
> its own after the reboot.

The package also ships, without any action from this role: a `moonshine`
system group, polkit rules letting members of that group inhibit sleep
and suspend/reboot/power off the box (for a paired client's *Sleep PC*
and *Shut down* buttons), udev rules for its virtual input devices, and a
`modules-load.d` drop-in.

### `fonts`

[roles/fonts/tasks/main.yml](roles/fonts/tasks/main.yml) — installs Nerd
Fonts to `/usr/local/share/fonts/NerdFonts/<Family>/` from the
[v3.5.1 release](https://github.com/ryanoasis/nerd-fonts/releases/tag/v3.5.1).

Families installed:
JetBrainsMono, IosevkaTermSlab, Hack, FiraCode, SourceCodePro, Meslo,
RobotoMono.

**Idempotency:** writes a `.installed-<version>` marker per family, and
only downloads the families that don't have one for the current version —
a re-run with nothing to do downloads nothing. To upgrade, bump
`nerd_fonts_version` in [defaults/main.yml](roles/fonts/defaults/main.yml):
the missing marker triggers a fresh download and extraction, and the
`Refresh font cache` handler runs `fc-cache -f`.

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

1. If `~/.config/nvim` is already a LazyVim config (it has
   `lua/config/lazy.lua`), does nothing at all — your changes are never
   touched by a re-run
2. Otherwise backs up any existing `~/.config/nvim` (timestamped
   `.bak.<epoch>` suffix). With `lazyvim_backup_existing: false` a
   foreign config is left alone instead and LazyVim isn't installed
3. Clones the [LazyVim starter](https://github.com/LazyVim/starter)
   into `~/.config/nvim`
4. Removes the starter's `.git` so you can put your own VCS on it

LazyVim does its plugin sync the first time you launch `nvim` —
intentional, not Ansible's job.

### `claude_code`

[roles/claude_code/tasks/main.yml](roles/claude_code/tasks/main.yml)

Sets up Claude Code for the target user. The `claude-code` package itself
comes from `packages_pacman`; this role does what lives in the home
directory:

1. Creates the workspace folder `~/AI`
2. Clones the [status line](https://github.com/dc9090-web/claude-status-line)
   into `~/AI/statusline` and copies `statusline.sh` to
   `~/.claude/statusline.sh` (executable). It is a two-line Dracula status
   line: directory, git state, model and effort on the first line;
   context, 5h quota, 7d quota, cost and churn on the second. Needs `jq`
   and `git`, which the role installs, plus a truecolor terminal with
   emoji support
3. Merges a `statusLine` entry pointing at that script into
   `~/.claude/settings.json`

`settings.json` is **merged, never replaced**. Claude Code and you both
write to it (theme, permissions you've granted, …), so keys the role
doesn't manage are left alone, and a file that isn't valid JSON fails
the play rather than being overwritten. The first run re-indents the
file and sorts its keys; after that a run with nothing to change reports
no change.

Knobs in [defaults/main.yml](roles/claude_code/defaults/main.yml):

- `claude_code_workspace_dir` — the workspace folder (default `~/AI`)
- `claude_code_statusline_enabled` — set `false` to skip the status line
- `claude_code_statusline_version` — branch or tag of the status line repo
- `claude_code_settings` — a dict of extra keys merged into
  `settings.json`; see the [settings reference](https://code.claude.com/docs/en/settings)

To pick up a newer status line, re-run with `--tags claude_code`: the
checkout is updated and the script re-copied.

## Customization

Each role exposes its knobs through `defaults/main.yml`:

- Add/remove pacman packages → [packages_pacman/defaults/main.yml](roles/packages_pacman/defaults/main.yml)
- Add/remove AUR packages → [packages_aur/defaults/main.yml](roles/packages_aur/defaults/main.yml)
- Reboot gate, mirror refresh → [os_update/defaults/main.yml](roles/os_update/defaults/main.yml)
- UFW policy → [ufw/defaults/main.yml](roles/ufw/defaults/main.yml)
- Moonshine service, firewall networks and ports → [moonshine/defaults/main.yml](roles/moonshine/defaults/main.yml)
- Bump Nerd Fonts version → [fonts/defaults/main.yml](roles/fonts/defaults/main.yml)
- Change OMZ plugins → [shell/defaults/main.yml](roles/shell/defaults/main.yml)
- Change Alacritty font → [terminal/defaults/main.yml](roles/terminal/defaults/main.yml)
- Add Firefox extensions/themes → [firefox/defaults/main.yml](roles/firefox/defaults/main.yml)
- Claude Code workspace, status line, settings → [claude_code/defaults/main.yml](roles/claude_code/defaults/main.yml)

## Out of Scope

- Dotfiles management (`.zshrc` content beyond the plugins line, `git`
  config, etc.) — to be covered separately.
- GPU drivers, kernel choice — CachyOS handles these at install time.
- Window manager / DE config.

## Notes

- CachyOS ships with `paru` and has `multilib` enabled by default — the
  playbook assumes the CachyOS repos and `multilib` (it installs `paru`
  itself if missing).
- The play uses `--ask-become-pass`; passwordless sudo would let you
  drop the flag.
- All roles are idempotent — re-running is the supported way to keep
  the system in sync with the playbook. Two tasks always report
  `changed` by design: the mirror refresh and, when it has work to do,
  `pacman -Syu`.
- `ansible-lint` passes clean at the `production` profile; the only
  skipped rule is the `<role>_` variable-prefix convention (see
  [.ansible-lint](.ansible-lint)).
