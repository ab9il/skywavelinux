# Skywave Linux

## Global Software Defined Radio at Your Fingertips

Turn your PC into the ultimate shortwave radio. Skywave Linux is an operating system using bleeding-edge technology to robustly access broadcast media, utility, military, and amateur radio signals from anywhere in the world, using internet-connected software defined radio servers. There are well over a thousand of them, making it possible to enjoy high performance SDR radio operation without any requirement of you to set up large antennas or own radio hardware. All you need to do is boot Skywave Linux on a computer with internet access, find a remote SDR server in your region of interest, and tune across the bands to find signals.

### About this New Way of Building an Operating System

Skywave Linux is now adopting atomic / image-based architecture! It comes to
you as a bootc operating system image, assembled similarly to Bluefin and Bazzite,
using shared OCI layers. It is practically unbreakable, since the system core
is built and tested here in the cloud, before deployed to you, while your userpace
applications are separately built, tested, and maintained.

Skywave Linux no longer packs as many tools into the initial download, so you can get
up and going faster. You also have tremendous freedom in the applications you install,
including Podman / Docker containers from any of the popular Linux distributions. With
containers, you can run a mix of apps from various distributions, and even Windows, if
you so choose.

**In other words, you can now run just about anything imaginable.**

<div align="center">

[![Skywave Linux is now image based.](https://github.com/ab9il/AB9IL/raw/master/skywavelinux-atomic.jpg)]()

</div>

### What Makes this System Different?

- **Fedora Linux Core:** This base image uses [Fedora Silverblue](https://fedoraproject.org/atomic-desktops/silverblue/).
- **Enhancements from Project Bluefin:** Cloud-ready builds and deployment pipeline of [Project Bluefin](https://docs.projectbluefin.io/).
- **Scrollable Tiling**: Navigate windows on an infinite horizontal ribbon using Niri, augmented by the [Noctalia](https://github.com/noctalia-dev/noctalia) desktop shell.
- **Frequent Security & Atomic Upgrades**: Images are rebuilt daily, pulling the latest upstream updates and packages. Updates apply atomically in the background.

#### Special Web Browser Tools:

- Mediumwave Tuner for Internet SDRs
- Aviation Tuner for Internet SDRs
- Internet SDR Map


#### Added Applications (Runtime):

- **CLI tools (Homebrew)**:
  - Extra bling and conveniences for the Bash shell
  - Cosign (authentication keys for git, etc.)
  - Fzf / Ripgrep / terminal based search tools
  - Tor (The Onion Router)
  - Lazygit (git content manager)
  - Lf (file manager)
  - Neovim (text / code editor)
  - Sshuttle (ssh based tunneling / VPN)
  - Uv (Python manager)
- **GUI apps (Flatpak)**:
  - Audacity (audio editor)
  - Bazaar (Flatpak manager)
  - Bleachbit (system cleaner)
  - Bottles (run Windows apps)
  - Brave (web browser)
  - DistroShelf (container manager)
  - Filezilla (ftp client)
  - Fldigi (multi mode digital decoder)
  - Gpredict (weather satellite tracking)
  - JS8Call (JS8 digital mode decoder)
  - Obsidian (Markdown based note-taking)
  - Shortwave (internet radio studio streams)
  - WSJTX (weak signal digital modes)
  - Transmission (bit torrent client)
  - VLC (media player)
  - Zathura (PDF reader)

#### Removed or Disabled

- Firefox (web browser)

#### Configuration Changes

- **Desktop Environment:**
  - Niri Scrolling Window Manager with Noctalia.
- **SDR Hardware Drivers:**
  - hackrf
  - hackrf-devel
  - rtl-sdr
  - rtl-sdr-devel
  - SoapySDR
  - SoapySDR-devel
  - soapy-rtlsdr
  - soapy-uhd
  - uhd (You still need to install a binary for your uhd radio.)
  - uhd-devel
- **Timekeeing:** Extra Chrony settings for tighter NTP clock sync.


_Last updated: [2026-12-05]_


### Get this image by _rebasing:_

1. Install Bluefin, Bazzite, Aurora, or any Universal Blue Linux system.
2. Paste and execute these commands in the terminal:
```bash
sudo bootc switch --transport registry ghcr.io/ab9il/catbirdlinux:latest
sudo systemctl reboot
```
3. Run the software installer which will pull in items from FlatHub, HomeBrew, and also set up a Python virtual environment:
```bash
software-instaler.sh --catbird
```
```bash
sudo bootc switch --transport registry ghcr.io/ab9il/skywavelinux:latest
sudo systemctl reboot
```
4. Allow time for your Homebrew and Flatpak apps to download and install.

As your normal user, you can execute these as needed, in the terminal:

```bash
ujust install-default-apps    # Homebrew: the default Brewfile
ujust install-dev-tools       # Homebrew: the development Brewfile
ujust configure-dev-groups    # add yourself to docker and libvirt
ujust install-config          # re-apply the image defaults, backing up yours
```

First boot unpacks Homebrew and installs the default Flatpaks; both need a
network connection. Check them with `systemctl status brew-setup.service` and
`systemctl status flatpak-preinstall.service`.

#### Repository Structure

```text
skywavelinux/
├── Containerfile           # Image definitions pulling from uBlue base images
├── Justfile                # Management of image build and maintenance tasks
├── build_files/
│   └── build.sh            # Injects packages, configs, and COPR repos
├── system_files/
│   └── /etc, /usr...       # Injects files and configurations
├── .github/workflows/      # CI that builds images daily and on-push
└── disk_config/            # build-time metadata for drive and iso creation
└── docs/                   # documentation

```

#### Image Authenticity and Signing

Images are signed and authenticated using a Cosign key associated with this repository.

### Community & Support

- [Universal Blue Forums](https://universal-blue.discourse.group/)
- [Universal Blue Discord](https://discord.gg/WEu6BdFEtp)
- [Bluefin Discussions](https://github.com/ublue-os/bluefin/discussions)
- [Bootc Discussions](https://github.com/bootc-dev/bootc/discussions)
- [Book: The Era of Atomic Linux](https://skywavelinux.com/atomic-linux)

### Learn more

- [Universal Blue](https://universal-blue.org/)
- [bootc](https://containers.github.io/bootc/)
- [Project Bluefin contributing guide](https://docs.projectbluefin.io/contributing/)

### Contributing

See [CONTRIBUTING.md](CONTRIBUTING.md).


---
This repository is still under construction!
