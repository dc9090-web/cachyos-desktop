# 🖥️ CachyOS Desktop Playbook

**One command takes a fresh CachyOS install to a finished desktop:** system upgraded, 61 packages installed, firewall up, game streaming ready, fonts, shell, terminal, browser, editor and Claude Code all configured.

![CachyOS](https://img.shields.io/badge/CachyOS-desktop-00aaff?logo=archlinux&logoColor=white)
![Ansible](https://img.shields.io/badge/Ansible-playbook-ee0000?logo=ansible&logoColor=white)
![ansible-lint](https://img.shields.io/badge/ansible--lint-production-brightgreen)
![Roles](https://img.shields.io/badge/roles-12-blueviolet)
![Packages](https://img.shields.io/badge/packages-54_repo_+_7_AUR-orange)

It is an [Ansible](https://docs.ansible.com/) playbook. Run it on the box itself or against it over SSH, and re-run it whenever you like: every role is idempotent, so a second run only changes what has drifted.

**Contents:** [At a glance](#-at-a-glance) · [Quick start](#-quick-start) · [What gets installed](#-what-gets-installed) · [What gets configured](#%EF%B8%8F-what-gets-configured) · [After the run](#%EF%B8%8F-after-the-run) · [Customization](#-customization) · [Security notes](#-security-notes) · [Layout](#%EF%B8%8F-layout)

---

## ✨ At a glance

| | Area | What you get |
|---|---|---|
| 🔄 | **System** | Mirrors ranked, keyrings refreshed, full `pacman -Syu`, and a reboot gate when the kernel changes |
| 📦 | **Software** | 54 packages from the repos and 7 from the AUR, plus two extra pacman repos (Sublime Text, Yutani) |
| 🛡️ | **Firewall** | UFW: deny all incoming, trust the Tailscale interface, allow game streaming from the LAN only |
| 🎮 | **Game streaming** | Moonshine host running as a service, ready for Moonlight clients on your other devices |
| 🔤 | **Fonts** | 7 Nerd Font families, system-wide |
| 🐚 | **Shell** | zsh as default shell, Oh My Zsh, syntax highlighting, Starship prompt |
| ⌨️ | **Terminal** | Alacritty with the Dracula theme and JetBrainsMono Nerd Font |
| 🦊 | **Browser** | Firefox policy that installs the Dracula theme |
| 📝 | **Editor** | Neovim with the LazyVim starter |
| 🤖 | **Claude Code** | `~/AI` workspace, a two-line Dracula status line, `settings.json` wired up |
| 🧩 | **Services** | `tailscaled`, `sshd`, `docker`, `ufw` and `moonshine` enabled and started |

---

## 🚀 Quick start

**1. Install the one Ansible collection it needs** (once)

```sh
ansible-galaxy collection install -r requirements.yml
```

**2. Run it**

On the CachyOS box itself:

```sh
ansible-playbook site.yml --ask-become-pass
```

Or from another machine, over SSH:

```sh
# Fill in the box's address and your username in inventory_remote.yml, then:
ssh-copy-id daniel@<box-ip>
ansible-playbook -i inventory_remote.yml site.yml --ask-become-pass
```

> [!IMPORTANT]
> **A first run on a fresh install stops once for a reboot.** The system upgrade almost always replaces the running kernel. When it does, the play stops right after the upgrade and prints `REBOOT REQUIRED`. Reboot, run the same command again, and it carries on through everything else. [Why?](#1--os_update)

**Run only part of it**

```sh
ansible-playbook site.yml --ask-become-pass --tags fonts,terminal
```

| Tag | Runs |
|---|---|
| `os_update` | system upgrade |
| `repos` | third-party pacman repos |
| `packages` | repo **and** AUR packages |
| `pacman` · `aur` | one or the other |
| `ufw` | firewall |
| `moonshine` | game streaming host |
| `fonts` · `shell` · `terminal` · `firefox` · `editor` | each of those |
| `claude_code` | Claude Code workspace, status line, settings |

**See what would change without changing it**

```sh
ansible-playbook site.yml --ask-become-pass --check --diff
```

---

## 📦 What gets installed

61 packages in all. **Source** says where each comes from: `repo` is the CachyOS and Arch repos, `AUR` is built with `paru`, and `sublime-text` and `yutani` are the two extra repos this playbook adds.

### 🐚 Shell and terminal tools

| Package | What it is | Source |
|---|---|---|
| `zsh` | The shell, set as your default | repo |
| `starship` | Cross-shell prompt (replaces CachyOS's default Powerlevel10k) | repo |
| `alacritty` | GPU-accelerated terminal emulator | repo |
| `tmux` | Terminal multiplexer | repo |
| `htop` | Interactive process viewer | repo |
| `btop` | Resource monitor | repo |
| `nvtop` | GPU process monitor for AMD, Intel and NVIDIA | repo |
| `nload` | Network traffic and bandwidth monitor | repo |
| `dysk` | Mounted filesystems at a glance | repo |
| `fastfetch` | System information tool | repo |

### 🌐 Networking and VPN

| Package | What it is | Source |
|---|---|---|
| `tailscale` | Mesh VPN; `tailscaled` is enabled and started | repo |
| `openssh` | SSH; `sshd` is enabled and started | repo |
| `proton-vpn-gtk-app` | Proton VPN desktop app | repo |
| `curl` | Data transfer over URLs | repo |
| `wget` | File downloader | repo |
| `speedtest-cli` | Internet speed test from the terminal | repo |

### 🧭 Browsers

| Package | What it is | Source |
|---|---|---|
| `firefox` | Mozilla's build, not the Flatpak | repo |
| `librewolf` | Privacy-focused Firefox fork | repo |
| `brave-bin` | Brave browser | repo |
| `google-chrome` | Google Chrome, stable channel | AUR |

### 💬 Communication

| Package | What it is | Source |
|---|---|---|
| `discord` | Voice and text chat | repo |
| `signal-desktop` | Signal messenger | repo |
| `proton-mail-bin` | Proton Mail and Calendar desktop app | repo |
| `whatsapp-cosmic-git` | Unofficial native WhatsApp client for COSMIC | yutani |
| `hexchat` | Graphical IRC client | AUR |

### 🎬 Media and graphics

| Package | What it is | Source |
|---|---|---|
| `vlc` | Media player | repo |
| `mpv` | Media player | repo |
| `gimp` | Image editor | repo |

### 📁 Files and remote access

| Package | What it is | Source |
|---|---|---|
| `filezilla` | FTP, FTPS and SFTP client | repo |
| `remmina` | Remote desktop client | repo |
| `okular` | Document viewer | repo |
| `etcher-bin` | Flash OS images to USB drives and SD cards | repo |

### 🎮 Gaming

| Package | What it is | Source |
|---|---|---|
| `steam` | Steam | repo (multilib) |
| `moonshine-bin` | Game streaming **host** for Moonlight clients; [set up as a service](#6--moonshine) | AUR |
| `yutani` | Live thumbnails, hotkeys and a panel applet for EVE Online on COSMIC | yutani |

### 🧰 Editors and development

| Package | What it is | Source |
|---|---|---|
| `neovim` | Editor; [set up with LazyVim](#11--editor) | repo |
| `nano` | Simple terminal editor | repo |
| `sublime-text` | Sublime Text | sublime-text |
| `visual-studio-code-bin` | VS Code, Microsoft's official build with the full Marketplace | AUR |
| `obsidian` | Markdown knowledge base | repo |
| `git` | Version control | repo |
| `github-cli` | GitHub from the terminal (`gh`) | repo |
| `lazygit` | Terminal UI for git | repo |
| `gitkraken` | Graphical git client | AUR |
| `postman-bin` | API development and testing | AUR |
| `ripgrep` | Fast recursive search (`rg`) | repo |
| `fd` | Fast, friendly alternative to `find` | repo |
| `unzip` | Zip extraction | repo |

### 🐳 Containers

| Package | What it is | Source |
|---|---|---|
| `docker` | Container engine; the service is enabled and you're added to the `docker` group | repo |
| `docker-buildx` | BuildKit build plugin | repo |
| `docker-compose` | Multi-container apps | repo |
| `ctop` | `top` for containers | repo |

### 🤖 AI

| Package | What it is | Source |
|---|---|---|
| `claude-code` | Claude Code CLI; [configured by its own role](#12--claude_code) | repo |
| `claude-desktop` | Official Claude desktop app | repo |

### 🔐 Passwords

| Package | What it is | Source |
|---|---|---|
| `1password` | 1Password (the AUR is its official path on Arch) | AUR |

### 🧩 COSMIC desktop

| Package | What it is | Source |
|---|---|---|
| `cosmic-store` | COSMIC's app store | repo |
| `yutani-sysmon` | Panel applet: CPU, GPU, memory and disk I/O | yutani |
| `yutani-net-traffic` | Panel applet: live download and upload rates | yutani |
| `yutani-ai-usage` | Panel applet: Claude usage limits | yutani |
| `yutani-weather` | Panel applet: conditions and forecasts, with your own OpenWeather key | yutani |
| `yutani-vpn` | Panel applet and root helper: ProtonVPN over WireGuard | yutani |

### 🔤 Fonts

Seven [Nerd Font](https://www.nerdfonts.com/) families from release **v3.5.1**, installed system-wide in `/usr/local/share/fonts/NerdFonts/`:

`JetBrainsMono` · `IosevkaTermSlab` · `Hack` · `FiraCode` · `SourceCodePro` · `Meslo` · `RobotoMono`

### ➕ Also pulled in by the roles

| Package | Why |
|---|---|
| `paru` | The AUR helper that builds the AUR packages |
| `ufw` | The firewall (already on CachyOS; installed if it was removed) |
| `jq` | Needed by the Claude Code status line |
| `archlinux-keyring`, `cachyos-keyring` | Updated before the system upgrade so signatures verify |

### ➖ Removed

| Package | Why |
|---|---|
| `sunshine` | Replaced by Moonshine. Removed if present, along with the LizardByte pacman repo it came from |

> [!TIP]
> **Repo first, AUR second.** CachyOS repackages a lot of popular AUR software. Anything `pacman -Si <name>` can find goes in the repo list, not the AUR list: it installs faster, needs no build, and doesn't break when an AUR package is deleted.

---

## ⚙️ What gets configured

Twelve roles, in this order:

| # | Role | Tag | In one line |
|---|---|---|---|
| 1 | [`os_update`](#1--os_update) | `os_update` | Rank mirrors, refresh keyrings, upgrade everything, stop for a reboot if the kernel changed |
| 2 | [`repos`](#2--repos) | `repos` | Add the Sublime Text and Yutani pacman repos |
| 3 | [`packages_pacman`](#3--packages_pacman) | `packages`, `pacman` | Install repo packages; enable Tailscale, SSH and Docker |
| 4 | [`ufw`](#4--ufw) | `ufw` | Firewall: deny incoming, trust Tailscale |
| 5 | [`packages_aur`](#5--packages_aur) | `packages`, `aur` | Build and install AUR packages with paru |
| 6 | [`moonshine`](#6--moonshine) | `moonshine` | Game streaming host: service, LAN firewall rules |
| 7 | [`fonts`](#7--fonts) | `fonts` | Nerd Fonts |
| 8 | [`shell`](#8--shell) | `shell` | zsh, Oh My Zsh, Starship |
| 9 | [`terminal`](#9--terminal) | `terminal` | Alacritty and its Dracula theme |
| 10 | [`firefox`](#10--firefox) | `firefox` | Firefox enterprise policy |
| 11 | [`editor`](#11--editor) | `editor` | Neovim with LazyVim |
| 12 | [`claude_code`](#12--claude_code) | `claude_code` | Claude Code workspace, status line, settings |

### 1 · `os_update`

1. Ranks the CachyOS mirrors with `cachyos-rate-mirrors`.
2. Updates `archlinux-keyring` and `cachyos-keyring` first, so a stale system doesn't fail signature checks.
3. Runs a full `pacman -Syu`.
4. Checks whether the running kernel's modules are still on disk. If not, **the play stops here** and asks for a reboot.

> [!NOTE]
> **Why stop?** pacman deletes the running kernel's modules when it upgrades the kernel. Until the box reboots, nothing can load a module that isn't loaded already: Docker and `tailscaled` may fail to start, UFW saves multi-port rules without applying them, and Moonshine gets no input devices. Stopping early beats failing halfway. The second run finds nothing to upgrade and continues.

### 2 · `repos`

Adds two pacman repos to `/etc/pacman.conf`, each trusted by its full GPG key fingerprint:

| Repo | Provides | Key fingerprint |
|---|---|---|
| **Sublime Text** | `sublime-text` | `1EDDE2CDFC025D17F6DA9EC0ADAE6AD28A8F901A` |
| **[Yutani](https://github.com/dc9090-web/yutani-repo)** | `yutani`, `whatsapp-cosmic-git`, the five Yutani applets | `0839A301A0D74BF69A1CF2F6513E4FFAAE611ADF` |

Keys are downloaded only when pacman doesn't already trust them. The Yutani repo requires signatures (`SigLevel = Required`). The role also removes the old LizardByte repo that earlier versions added for Sunshine.

### 3 · `packages_pacman`

1. Removes retired packages (currently just `sunshine`).
2. Installs [every repo package listed above](#-what-gets-installed).
3. Enables and starts `tailscaled`, `sshd` and `docker`.
4. Adds your user to the `docker` group.

`sshd` runs with the distro defaults. The firewall only lets SSH in over Tailscale, but review `/etc/ssh/sshd_config` before exposing the box any further.

### 4 · `ufw`

| Rule | Effect |
|---|---|
| Default incoming → **deny** | All unsolicited inbound traffic on Ethernet and Wi-Fi is blocked |
| Default outgoing → **allow** | Outbound and established connections are unaffected |
| `tailscale0` → **allow in** | Everything on your tailnet can reach the box: SSH, Moonshine, and so on |

It also makes sure the `ufw` package is present and `ufw.service` is enabled, since on Arch `ufw enable` alone doesn't bring the firewall back at boot.

**Net effect:** SSH is reachable only over Tailscale. Moonshine is reachable over Tailscale and, on its own ports only, from the LAN. Everything else inbound is blocked.

### 5 · `packages_aur`

Runs `paru -S --needed --noconfirm` once per package, as your user (paru refuses to run as root).

Only packages that exist nowhere but the AUR are in this list. An entry can set `skip: true` to be left out, with a reminder printed to install it by hand.

> [!NOTE]
> **Passwordless pacman, only while paru runs.** paru calls `sudo pacman` to install what it builds, and a sudo timestamp can expire mid-run. The role adds a sudoers rule for `pacman` before the builds and **removes it afterwards**, even if a build fails.

### 6 · `moonshine`

Sets up [Moonshine](https://github.com/hgaiser/moonshine), the host that Moonlight clients stream from.

1. Enables lingering for your user (`loginctl enable-linger`), so Moonshine can run applications while nobody is logged in.
2. Adds your user to the `input` group, so streamed games can read Moonshine's virtual gamepads when streaming headless.
3. Enables and starts `moonshine@<user>.service`. The first start writes a default `~/.config/moonshine/config.toml` and the pairing certificates.
4. Opens Moonshine's ports in UFW **for the local network only**:

   | Protocol | Ports | Use |
   |---|---|---|
   | TCP | 47984, 47989, 48010 | Pairing, application list, start of stream |
   | UDP | 47998, 47999, 48000, 48001 | Video, control and input, audio, microphone |
   | UDP | 5353 | Automatic discovery |

5. Prints a reboot reminder if the running kernel's modules are missing.

The local network is detected from the default route (for example `192.168.18.0/24`). The control panel is not opened to the network; Moonshine serves it on the box only, at `https://127.0.0.1:47990`.

### 7 · `fonts`

Downloads each Nerd Font family's zip from the GitHub release and extracts it into its own directory, then refreshes the font cache.

A `.installed-<version>` marker is written per family, and only families without one are downloaded, so a re-run with nothing to do downloads nothing. To upgrade, bump `nerd_fonts_version`.

### 8 · `shell`

1. Installs [Oh My Zsh](https://ohmyz.sh/), unattended.
2. Clones the `zsh-syntax-highlighting` plugin.
3. Writes a managed `~/.zshrc` that loads Oh My Zsh with the `git` and `zsh-syntax-highlighting` plugins and starts the Starship prompt.
4. Makes zsh your default shell.

The managed `.zshrc` deliberately skips CachyOS's own zsh config, which would load Powerlevel10k over Starship. Your previous `.zshrc` is backed up on the first run.

> [!TIP]
> Put your own aliases and functions in **`~/.zshrc.local`**. It is sourced at the end of `.zshrc` and the playbook never touches it.

### 9 · `terminal`

1. Clones the [Dracula theme for Alacritty](https://github.com/dracula/alacritty) into `~/.config/alacritty/dracula`.
2. Writes `~/.config/alacritty/alacritty.toml`: Dracula colors, `JetBrainsMono Nerd Font` at size 10, and zsh as a login shell.

### 10 · `firefox`

Writes a system-wide Firefox policy at `/etc/firefox/policies/policies.json` that installs add-ons by URL. By default it installs the official [Dracula Dark Theme](https://addons.mozilla.org/en-US/firefox/addon/dracula-dark-colorscheme/).

### 11 · `editor`

1. If `~/.config/nvim` is already a LazyVim config, does nothing at all. Your changes are never touched by a re-run.
2. Otherwise moves any existing `~/.config/nvim` aside to a timestamped `.bak` folder.
3. Clones the [LazyVim starter](https://github.com/LazyVim/starter) into `~/.config/nvim`.
4. Removes the starter's `.git`, so you can put the config under your own version control.

### 12 · `claude_code`

1. Creates the workspace folder `~/AI`.
2. Clones the [status line](https://github.com/dc9090-web/claude-status-line) into `~/AI/statusline` and installs it as `~/.claude/statusline.sh`. It is a two-line Dracula status line: directory, git state, model and effort on the first line; context, 5-hour quota, 7-day quota, cost and lines changed on the second.
3. Merges a `statusLine` entry into `~/.claude/settings.json`.

`settings.json` is **merged, never replaced**. Your theme and any permissions you've granted are kept, and a file that isn't valid JSON stops the play rather than being overwritten.

---

## 🖐️ After the run

A few things need you, because they involve a login, a key, or a click:

- [ ] **Reboot** if the run asked for one, then run the playbook again to finish.
- [ ] **Log out and back in**, so zsh becomes your shell and the `docker` and `input` group memberships apply.
- [ ] **Join your tailnet:** `sudo tailscale up`. The service is running but not signed in.
- [ ] **Pair a Moonlight client** with Moonshine. See [Moonshine's README](https://github.com/hgaiser/moonshine#pairing-with-a-client).
- [ ] **Place the Yutani applets:** *Settings → Desktop → Panel → Applets*, search for *Yutani*.
- [ ] **Weather applet:** paste your own OpenWeather API key into its settings.
- [ ] **AI Usage applet:** sign in to Claude from its settings.
- [ ] **Firefox:** click *Enable* on the Dracula theme the first time Firefox offers it.
- [ ] **Neovim:** launch `nvim` once and let LazyVim install its plugins.
- [ ] **Claude Code:** run `claude` and sign in.
- [ ] **GitHub CLI:** run `gh auth login`.

---

## 🔧 Customization

Every role keeps its settings in `roles/<role>/defaults/main.yml`.

| To change | Edit | Setting |
|---|---|---|
| Repo packages | [`packages_pacman`](roles/packages_pacman/defaults/main.yml) | `pacman_packages`, `pacman_packages_absent` |
| AUR packages | [`packages_aur`](roles/packages_aur/defaults/main.yml) | `aur_packages` |
| Which services start | [`packages_pacman`](roles/packages_pacman/defaults/main.yml) | `enable_tailscaled`, `enable_sshd`, `enable_docker`, `docker_users` |
| Reboot gate, mirror ranking | [`os_update`](roles/os_update/defaults/main.yml) | `os_update_stop_if_reboot_needed`, `os_update_refresh_mirrors` |
| Firewall policy | [`ufw`](roles/ufw/defaults/main.yml) | `ufw_default_incoming`, `ufw_trusted_interfaces` |
| Moonshine service, linger, `input` group | [`moonshine`](roles/moonshine/defaults/main.yml) | `moonshine_enable_service`, `moonshine_enable_linger`, `moonshine_add_input_group` |
| Who can reach Moonshine | [`moonshine`](roles/moonshine/defaults/main.yml) | `moonshine_open_firewall`, `moonshine_allowed_cidrs` |
| Font families and version | [`fonts`](roles/fonts/defaults/main.yml) | `nerd_fonts`, `nerd_fonts_version` |
| Oh My Zsh plugins | [`shell`](roles/shell/defaults/main.yml) | `zsh_plugins` |
| Terminal font and size | [`terminal`](roles/terminal/defaults/main.yml) | `alacritty_font_family`, `alacritty_font_size` |
| Firefox add-ons | [`firefox`](roles/firefox/defaults/main.yml) | `firefox_extensions_to_install` |
| Keep an existing Neovim config | [`editor`](roles/editor/defaults/main.yml) | `lazyvim_backup_existing` |
| Claude Code workspace, status line, extra settings | [`claude_code`](roles/claude_code/defaults/main.yml) | `claude_code_workspace_dir`, `claude_code_statusline_enabled`, `claude_code_settings` |

---

## 🔒 Security notes

> [!WARNING]
> **Docker bypasses UFW.** Docker writes its own firewall rules, so a container port published with `-p 8080:80` is reachable from the LAN whatever UFW says. Publish to loopback (`-p 127.0.0.1:8080:80`) for anything that shouldn't be exposed.

> [!WARNING]
> **The `docker` group is root.** Anyone in it can run privileged containers and mount the host filesystem. The playbook adds your user for convenience; set `docker_users: []` and use `sudo docker` if you'd rather not.

> [!CAUTION]
> **Never open Moonshine's ports to the internet** or forward them on your router. To stream from outside the house, use Tailscale, which the firewall already trusts.

- **The `input` group can read every input device,** keyboards included. The Moonshine role adds your user so headless streaming gets gamepads; set `moonshine_add_input_group: false` if you only stream with a desktop session open.
- **Moonshine can power the box down.** Its package lets members of the `moonshine` group suspend, reboot and shut down, for a paired client's *Sleep PC* and *Shut down* buttons.
- **SSH host keys are verified** on remote runs, because your sudo password travels over that connection. After reinstalling the box, clear its old key with `ssh-keygen -R <box-ip>`.
- **Secrets stay out of the playbook.** API keys and sign-ins for the applets and Claude are entered on the box and kept in the system keyring.

---

## 🗺️ Layout

```
.
├── site.yml                 # entry point: the 12 roles, in order
├── inventory.yml            # this machine (localhost)
├── inventory_remote.yml     # the box, over SSH
├── ansible.cfg
├── requirements.yml         # community.general
├── .ansible-lint
└── roles/
    ├── os_update/           # mirrors, keyrings, pacman -Syu, reboot gate
    ├── repos/               # Sublime Text and Yutani pacman repos
    ├── packages_pacman/     # repo packages, core services
    ├── ufw/                 # firewall
    ├── packages_aur/        # AUR packages via paru
    ├── moonshine/           # game streaming host
    ├── fonts/               # Nerd Fonts
    ├── shell/               # zsh, Oh My Zsh, Starship
    ├── terminal/            # Alacritty, Dracula
    ├── firefox/             # enterprise policy
    ├── editor/              # Neovim, LazyVim
    └── claude_code/         # workspace, status line, settings.json
```

---

## 📝 Notes

- **Built for CachyOS.** It assumes the CachyOS repos, `multilib` and `paru`, and installs `paru` itself if it's missing.
- **Re-running is the supported way to stay in sync.** Two tasks report `changed` by design: the mirror ranking, and `pacman -Syu` when it has work to do.
- **`ansible-lint` passes clean** at the `production` profile. The only skipped rule is the `<role>_` variable-prefix convention.
- **Out of scope:** dotfiles beyond the managed `.zshrc`, GPU drivers and kernel choice (CachyOS handles those at install time), and window manager or desktop configuration.
