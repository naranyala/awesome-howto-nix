# Howto Nix

> A factual, structured reference of resources, tools, and documentation for working with the Nix ecosystem — package manager, Nix language, NixOS, and flakes.

## Table of Contents

- [What Is Nix](#what-is-nix)
- [Getting Started](#getting-started)
- [Official Documentation](#official-documentation)
- [Learning Materials](#learning-materials)
- [Cheat Sheets & Quick Reference](#cheat-sheets--quick-reference)
- [Core Concepts](#core-concepts)
- [Nix Language](#nix-language)
- [Nixpkgs](#nixpkgs)
- [Flakes](#flakes)
- [Module System](#module-system)
- [Home Manager](#home-manager)
- [NixOS Configuration](#nixos-configuration)
  - [Installation Patterns](#installation-patterns)
  - [Generation Management & Rollback](#generation-management--rollback)
  - [Boot Managers](#boot-managers)
  - [Disk & Storage](#disk--storage)
  - [Desktop Environments](#desktop-environments)
  - [Display Managers](#display-managers)
  - [Window Managers](#window-managers)
  - [Sound](#sound)
  - [GPU Drivers](#gpu-drivers)
  - [Gaming](#gaming)
  - [Networking](#networking)
  - [Bluetooth](#bluetooth)
  - [WiFi](#wifi)
  - [Firewall](#firewall)
  - [Security & Secrets](#security--secrets)
  - [Virtualization & Containers](#virtualization--containers)
  - [Font Configuration](#font-configuration)
  - [Locale, Timezone & Keyboard](#locale-timezone--keyboard)
  - [User & Group Management](#user--group-management)
  - [Sudo & doas](#sudo--doas)
  - [SSH Server](#ssh-server)
  - [Printing & Scanning](#printing--scanning)
  - [Power Management](#power-management)
  - [Logging](#logging)
  - [Systemd Services & Timers](#systemd-services--timers)
  - [Flatpak & AppImage](#flatpak--appimage)
  - [WSL Setup](#wsl-setup)
  - [Cloud Providers](#cloud-providers)
- [User-Level Configuration](#user-level-configuration)
  - [Shell Configuration](#shell-configuration)
  - [Terminal Emulators](#terminal-emulators)
  - [Editors & IDEs](#editors--ides)
  - [Browsers](#browsers)
  - [File Managers](#file-managers)
  - [File Sync](#file-sync)
  - [Password Managers](#password-managers)
  - [Clipboard & Notifications](#clipboard--notifications)
  - [Status Bars & Launchers](#status-bars--launchers)
  - [Backup](#backup)
  - [Office & Media](#office--media)
- [Package Discovery](#package-discovery)
- [Option Search](#option-search)
- [CLI Utilities](#cli-utilities)
  - [Build & Rebuild Wrappers](#build--rebuild-wrappers)
  - [Package Search & Indexing](#package-search--indexing)
  - [Store Inspection & Visualization](#store-inspection--visualization)
  - [Diff & Comparison](#diff--comparison)
  - [Maintenance & Cleanup](#maintenance--cleanup)
  - [Nix Run Wrappers](#nix-run-wrappers)
- [Development Environments](#development-environments)
- [Code Quality Tools](#code-quality-tools)
- [Language-Specific Packaging](#language-specific-packaging)
- [Data Science & ML](#data-science--ml)
- [Binary Caches](#binary-caches)
- [Flake Frameworks & Libraries](#flake-frameworks--libraries)
- [Project Templates](#project-templates)
- [Configuration Editors & GUIs](#configuration-editors--guis)
- [Overlays & External Repos](#overlays--external-repos)
- [NixOS Modules (Community)](#nixos-modules-community)
- [Operational Notes](#operational-notes)
- [Common Issues & Mitigations](#common-issues--mitigations)
- [Community & Communication](#community--communication)
- [Blog Aggregators & News](#blog-aggregators--news)

---

## What Is Nix

Nix consists of the following components:

| Component | Description | URL |
|-----------|-------------|-----|
| **Nix** | A purely functional package manager with reproducible, declarative builds and a content-addressable store | <https://nixos.org/> |
| **Nix language** | A domain-specific, lazily evaluated, dynamically typed language for declaring packages and system configurations | — |
| **Nixpkgs** | The primary package collection (~100,000+ packages) | <https://github.com/NixOS/nixpkgs> |
| **NixOS** | A Linux distribution built on Nix and Nixpkgs, configured declaratively via the Nix module system | <https://nixos.org/> |
| **Flakes** | A feature providing reproducible, composable Nix configurations with explicit inputs/outputs and a lockfile | <https://wiki.nixos.org/wiki/Flakes> |
| **Home Manager** | A Nix-based user environment manager for dotfiles and user-level packages | <https://github.com/nix-community/home-manager> |
| **nix-darwin** | Nix-based system configuration for macOS | <https://github.com/LnL7/nix-darwin> |

---

## Getting Started

| Resource | Format | URL |
|----------|--------|-----|
| Nix in 100 Seconds | Video (~2 min) | <https://www.youtube.com/watch?v=lOf9bOIqNjA> |
| Zero to Nix | Multi-page guide | <https://zero-to-nix.com/> |
| NixOS & Flakes Book | Multi-page guide | <https://nixos-and-flakes.thiscute.world/> |
| How to Learn Nix | Blog series | <https://ianthehenry.com/posts/how-to-learn-nix/> |
| nix.dev | Official documentation | <https://nix.dev/> |

---

## Official Documentation

| Document | Scope | URL |
|----------|-------|-----|
| Nix Reference Manual | Commands, language spec, store | <https://nix.dev/manual/nix/stable/> |
| NixOS Manual | Installation, system config, modules | <https://nixos.org/manual/nixos/stable/> |
| Nixpkgs Manual | Package building, language bindings | <https://nixos.org/manual/nixpkgs/stable/> |
| NixOS Wiki | Community articles on packages, hardware, services | <https://wiki.nixos.org/> |
| Nixpkgs Contributor Guide | Adding/updating packages | <https://nixos.org/manual/nixpkgs/stable/#chap-quick-start> |

---

## Learning Materials

### Written Guides

| Resource | Scope | URL |
|----------|-------|-----|
| Zero to Nix | Flake-centric introduction: installation, packages, flakes, shells | <https://zero-to-nix.com/> |
| Nix Pills | Nix language, derivations, builders, stdenv | <https://nixos.org/guides/nix-pills/> |
| Nix Shorts | Nix commands, flakes, shell usage, module options | <https://github.com/justinwoo/nix-shorts> |
| Nix from First Principles: Flake Edition | Nix language, flakes, packaging, development | <https://github.com/JillRuthven/nix-from-first-principles> |
| NixOS Asia Tutorial Series | Flakes, NixOS, Home Manager setup | <https://github.com/nixos-asia/nixos-asia.github.io> |

### Books

| Book | Scope | URL |
|------|-------|-----|
| NixOS & Flakes Book | Installation, flakes, Home Manager, configuration patterns | <https://nixos-and-flakes.thiscute.world/> |
| NixOS in Production | Production deployment, operations | <https://leanpub.com/nixos-in-production> |
| Wombat's Book of Nix | Nix language and flakes | <https://womboting.eu/book/> |

### Video Series

| Series | Content | URL |
|--------|---------|-----|
| The Nix Hour | Weekly sessions covering concepts and Q&A | <https://www.youtube.com/@thenixhour> |
| Nixology | Foundational series on Nix concepts | <https://www.youtube.com/playlist?list=PLRGI9KQ3_HP_OFRG6R-p4iFgESI8AtMEl> |
| Vimjoyer NixOS Tutorials | Practical configuration guides | <https://www.youtube.com/playlist?list=PLt8lYzcLNHMjfxkXwkFLhnNfd6m8xrgdK> |
| Nix Friday | Community learning streams | <https://www.youtube.com/@nixfriday> |
| Wil T Nix Guides | Flakes-based installation and configuration | <https://www.youtube.com/@wiltnix> |

### Interactive Tutorials

| Tutorial | Type | URL |
|----------|------|-----|
| A Tour of Nix | Browser-based Nix language exercises | <https://nixcloud.io/tour/> |
| Explainix | Visual Nix syntax explainer | <https://explainix.juspay.in/> |
| Nix Shell Workshop | Shell environment exercises | <https://github.com/hmenkeag/nix-shell-workshop> |

### Workshops

| Workshop | Focus | URL |
|----------|-------|-----|
| Nix Shell Workshop | `nix-shell` and `nix develop` for development | <https://github.com/hmenkeag/nix-shell-workshop> |
| Scrive Nix Workshop | Packaging and the Nix language | <https://github.com/scrive/nix-workshop> |

---

## Cheat Sheets & Quick Reference

| Resource | Description | URL |
|----------|-------------|-----|
| Nix - A One Pager | Single-page Nix language reference | <https://github.com/tazjin/nix-1p> |
| NixOS Cheatsheet | Common commands, config options, and patterns | <https://wiki.nixos.org/wiki/NixOS_Cheatsheet> |
| Nix Language Reference | Full language specification | <https://nix.dev/manual/nix/stable/language/> |
| Nix Command Quick Reference | Built-in commands overview | <https://wiki.nixos.org/wiki/Nix_command> |
| Flake Schema Reference | Flake inputs/outputs specification | <https://wiki.nixos.org/wiki/Flakes> |
| Home Manager Option Search | Search interface for Home Manager options | <https://home-manager-options.extranix.com/> |
| NixOS Option Search | Search interface for NixOS options | <https://search.nixos.org/options> |
| Nixpkgs Package Search | Search interface for nixpkgs packages | <https://search.nixos.org/packages> |

---

## Core Concepts

| Concept | Description | Reference |
|---------|-------------|-----------|
| **Derivation** | The atomic build unit — a specification of how to build a package | `nix.dev/manual/nix/stable/language/derivations` |
| **Nix Store** | Content-addressable, immutable store at `/nix/store` | `nix.dev/manual/nix/stable/store/` |
| **Garbage Collection** | Removing unreferenced store paths | `nix.dev/manual/nix/stable/command-ref/nix-collect-garbage` |
| **Substituter** | A binary cache server providing pre-built store paths | `zero-to-nix.com/concepts/caching` |
| **Overlay** | Mechanism for overriding or extending packages in nixpkgs | `wiki.nixos.org/wiki/Overlays` |
| **Channel** | Named, versioned collection of nixpkgs packages (`nixos-24.11`, `nixos-unstable`) | `nix.dev/manual/nix/stable/command-ref/nix-channel` |
| **Generation** | A complete system configuration stored as a bootable entry | `nixos.org/manual/nixos/stable/#sec-garbage-collection` |
| **NAR** | Serialization format for Nix store paths | `nix.dev/manual/nix/stable/glossary#gloss-nar` |
| **flake.lock** | Lockfile pinning all flake inputs to specific revisions | `nix.dev/manual/nix/stable/command-ref/new-cli/nix3-flake-lock` |

---

## Nix Language

| Resource | Type | URL |
|----------|------|-----|
| Official Language Reference | Reference | <https://nix.dev/manual/nix/stable/language/> |
| Language Basics (nix.dev) | Tutorial | <https://nix.dev/tutorials/first-steps/nix-language> |
| Nix - A One Pager | Quick reference | <https://github.com/tazjin/nix-1p> |
| Explainix | Visual explainer | <https://explainix.juspay.in/> |

Language characteristics:
- Dynamically typed, purely functional
- Lazy evaluation
- JSON-like syntax with functions, `let ... in`, `rec`, `with`, imports
- No side effects — computations produce values, not actions

### Common Nix Language Patterns

| Pattern | Description | Example |
|---------|-------------|---------|
| `let ... in` | Local variable binding | `let x = 1; in x + 1` |
| `rec { }` | Recursive attribute set (attrs can reference each other) | `rec { a = 1; b = a + 1; }` |
| `with expr;` | Bring attribute set into scope | `with builtins; head [1 2 3]` |
| `import` | Load and evaluate a Nix file | `import ./foo.nix` |
| `callPackage` | Dependency injection using nixpkgs | `pkgs.callPackage ./mypackage.nix {}` |
| `mkIf`, `mkDefault`, `mkForce` | Module conditionals and precedence | `config = mkIf cfg.enable { ... }` |
| `lib.mkOption` | Declare a module option with type and description | `lib.mkOption { type = lib.types.bool; default = false; }` |

---

## Nixpkgs

| Resource | Description | URL |
|----------|-------------|-----|
| Repository | ~100,000+ packages | <https://github.com/NixOS/nixpkgs> |
| Manual | Documentation for using and contributing | <https://nixos.org/manual/nixpkgs/stable/> |
| Package Search | Web interface for searching packages | <https://search.nixos.org/packages> |
| Contributor Guide | Steps for adding and updating packages | <https://nixos.org/manual/nixpkgs/stable/#chap-quick-start> |
| Nixpkgs Review Tool | Verifies that changes build correctly | <https://github.com/Mic92/nixpkgs-review> |

---

## Flakes

Flakes provide a schema for Nix projects with explicit inputs and outputs, with reproducibility via `flake.lock`.

| Resource | Description | URL |
|----------|-------------|-----|
| Flakes (NixOS Wiki) | Documentation of the flakes feature | <https://wiki.nixos.org/wiki/Flakes> |
| Flakes Chapter (Zero to Nix) | Flake concepts and usage | <https://zero-to-nix.com/concepts/flakes> |
| `nix flake` Reference Manual | CLI reference for flake commands | <https://nix.dev/manual/nix/stable/command-ref/new-cli/nix3-flake> |

### Flake Inputs/Outputs Pattern

A typical flake structure:

| Flake Output | Purpose |
|--------------|---------|
| `nixosConfigurations.<hostname>` | Full NixOS system configuration |
| `homeConfigurations.<username>` | Home Manager user configuration |
| `devShells.<system>.default` | Development environment for `nix develop` |
| `packages.<system>.<pkg>` | Buildable packages from the flake |
| `formatter.<system>` | Code formatter (alejandra, nixfmt) |
| `darwinConfigurations.<hostname>` | nix-darwin macOS configuration |

Common flake inputs:

| Input | Purpose | URL |
|-------|---------|-----|
| `nixpkgs` | Package collection | `github:NixOS/nixpkgs/nixos-unstable` |
| `home-manager` | User environment management | `github:nix-community/home-manager` |
| `nix-darwin` | macOS system configuration | `github:LnL7/nix-darwin` |

### Flake Frameworks & Libraries

| Tool | Description | URL |
|------|-------------|-----|
| flake-utils | Helper functions for flake `devShells` and `packages` outputs | <https://github.com/numtide/flake-utils> |
| flake.parts | Modular framework for splitting flakes into reusable components | <https://flake.parts/> |
| flakelight | Modular flakes framework to reduce boilerplate | <https://github.com/nix-community/flakelight> |
| Snowfall Lib | File structure and module loading convention for flakes | <https://github.com/snowfallorg/snowfall-lib> |
| services-flake | NixOS-like service declarations for use in flakes | <https://github.com/juspay/services-flake> |
| niv | Dependency pinning for non-flake Nix setups | <https://github.com/nmattia/niv> |

### Project Templates

| Resource | Description | URL |
|----------|-------------|-----|
| Official Templates | Templates via `nix flake init -t templates#<name>` | <https://github.com/NixOS/templates> |
| nix-starter-configs | Documented NixOS + home-manager + flakes templates | <https://github.com/Misterio77/nix-starter-configs> |
| dustinlyons/nixos-config | Flake starter for NixOS or nix-darwin | <https://github.com/dustinlyons/nixos-config> |
| vimjoyer/flake-starter-config | Minimal flake starter with explanations | <https://github.com/vimjoyer/flake-starter-config> |

### Community Configuration Collections

| Resource | Description | URL |
|----------|-------------|-----|
| Configuration Collection (Wiki) | Curated list of community NixOS configurations for reference | <https://wiki.nixos.org/wiki/Configuration_Collection> |
| NixOS By Example | Practical configuration examples for common system setups | <https://ops.functionalalgebra.com/nixos-by-example/> |
| ryan4yin/nix-config | Flake-based NixOS + nix-darwin + Home Manager with tutorial comments | <https://github.com/ryan4yin/nix-config> |
| Misterio77/nix-starter-configs | Commented configuration with explanations for each section | <https://github.com/Misterio77/nix-starter-configs> |

---

## Module System

The NixOS module system is a declarative configuration system with option declarations, type checking, and merging.

| Resource | Description | URL |
|----------|-------------|-----|
| Module System Tutorial | Introduction and deep dive | <https://nix.dev/tutorials/module-system/> |
| Module System Source | Implementation in nixpkgs | <https://github.com/NixOS/nixpkgs/blob/master/lib/modules.nix> |
| Module Options Reference | `lib.mkOption` and related functions | <https://nixos.org/manual/nixpkgs/stable/#sec-option-declarations> |

---

## Home Manager

Manages user-level configuration (dotfiles, packages, services) declaratively via Nix.

| Resource | Description | URL |
|----------|-------------|-----|
| Home Manager Manual | Documentation with option listings | <https://nix-community.github.io/home-manager/> |
| Home Manager Repository | Source code | <https://github.com/nix-community/home-manager> |
| Option Search (extranix) | Search interface for Home Manager options | <https://home-manager-options.extranix.com/> |
| Simple Home Manager (Flakes) | Starter configuration with flakes | <https://github.com/Evertras/simple-homeemanager> |

### Home Manager Common Usage Patterns

| Pattern | Description | Reference |
|---------|-------------|-----------|
| `home.packages` | Declarative list of user-level packages | `nix-community.github.io/home-manager/` |
| `programs.*` | Pre-configured program modules (git, zsh, alacritty, etc.) | `nix-community.github.io/home-manager/` |
| `home.file` / `home.sessionVariables` | Deploy files and set environment variables per-user | `nix-community.github.io/home-manager/` |
| Standalone vs NixOS module | Can run standalone or integrated into NixOS config | `wiki.nixos.org/wiki/Home_Manager` |

---

## NixOS Configuration

### Installation Patterns

| Pattern | Description | URL |
|---------|-------------|-----|
| Official ISO (Graphical) | ISO with Calamares graphical installer | <https://nixos.org/download/> |
| Official ISO (Minimal) | Text-based installer with manual partitioning | <https://nixos.org/download/> |
| Dual-boot with Windows | Install alongside existing Windows on separate partition | <https://wiki.nixos.org/wiki/Installation#Dual_boot> |
| Virtual Machine | Install in VirtualBox, QEMU/KVM, VMware | <https://wiki.nixos.org/wiki/VirtualBox> |
| NixOS Anywhere | Install to a remote machine via SSH | <https://github.com/nix-community/nixos-anywhere> |
| nixos-up | Interactive installer from the installation ISO | <https://github.com/epicmoran/nixos-up> |

### Generation Management & Rollback

| Command | Description |
|---------|-------------|
| `nixos-rebuild switch` | Build and activate a new generation |
| `nixos-rebuild switch --rollback` | Roll back to the previous generation |
| `nix-env --list-generations` | List all generations |
| Boot menu rollback | Select a previous generation from GRUB/systemd-boot at boot time |
| `nix-collect-garbage -d` | Delete old generations and run garbage collection |
| `sudo nixos-rebuild delete-generations +5` | Keep only the last 5 generations |

### Boot Managers

| Boot Manager | NixOS Option | Description | URL |
|--------------|-------------|-------------|-----|
| GRUB | `boot.loader.grub.enable` | Default for BIOS systems | <https://wiki.nixos.org/wiki/GRUB> |
| systemd-boot | `boot.loader.systemd-boot.enable` | Default for UEFI systems | <https://wiki.nixos.org/wiki/Systemd-boot> |
| rEFInd | `boot.loader.refind.enable` | Graphical UEFI boot manager | <https://wiki.nixos.org/wiki/REFInd> |
| Lanzaboote | External module | Secure Boot support with systemd-boot | <https://github.com/nix-community/lanzaboote> |

### Disk & Storage

| Tool | Description | URL |
|------|-------------|-----|
| disko | Declarative disk partitioning and formatting via Nix | <https://github.com/nix-community/disko> |
| LVM | `boot.initrd.supportedFilesystems` with LVM | <https://wiki.nixos.org/wiki/LVM> |
| Btrfs snapshots | `services.snapper` for automatic filesystem snapshots | <https://wiki.nixos.org/wiki/Btrfs> |
| ZFS | `services.zfs` — ZFS filesystem support and management | <https://wiki.nixos.org/wiki/ZFS> |
| Full disk encryption | LUKS configuration via `boot.initrd.luks` | <https://wiki.nixos.org/wiki/Full_Disk_Encryption> |

### Desktop Environments

| Environment | NixOS Module | URL |
|-------------|-------------|-----|
| GNOME | `services.xserver.desktopManager.gnome` | <https://wiki.nixos.org/wiki/GNOME> |
| KDE Plasma | `services.desktopManager.plasma6` | <https://wiki.nixos.org/wiki/Plasma_6> |
| Xfce | `services.xserver.desktopManager.xfce` | <https://wiki.nixos.org/wiki/Xfce> |
| Cinnamon | `services.xserver.desktopManager.cinnamon` | <https://wiki.nixos.org/wiki/Cinnamon> |

### Display Managers

| Display Manager | NixOS Module | Description | URL |
|-----------------|-------------|-------------|-----|
| GDM | `services.xserver.displayManager.gdm` | GNOME Display Manager | <https://wiki.nixos.org/wiki/GDM> |
| SDDM | `services.xserver.displayManager.sddm` | Qt-based, default for KDE | <https://wiki.nixos.org/wiki/SDDM> |
| LightDM | `services.xserver.displayManager.lightdm` | Lightweight, cross-DE | <https://wiki.nixos.org/wiki/LightDM> |
| ly | `services.displayManager.ly` | TUI display manager | <https://wiki.nixos.org/wiki/Ly> |
| greetd | `services.greetd` | Minimal, configurable | <https://wiki.nixos.org/wiki/Greetd> |
| none | `services.xserver.displayManager.defaultSession` | TTY login only | — |

### Window Managers

| Window Manager | Type | NixOS Module | URL |
|----------------|------|-------------|-----|
| Sway | Wayland tiling | `programs.sway` | <https://wiki.nixos.org/wiki/Sway> |
| Hyprland | Wayland tiling | `programs.hyprland` | <https://wiki.nixos.org/wiki/Hyprland> |
| i3 | X11 tiling | `services.xserver.windowManager.i3` | <https://wiki.nixos.org/wiki/I3> |
| Xmonad | X11 tiling | `services.xserver.windowManager.xmonad` | <https://wiki.nixos.org/wiki/Xmonad> |
| bspwm | X11 tiling | `services.xserver.windowManager.bspwm` | <https://wiki.nixos.org/wiki/Bspwm> |
| AwesomeWM | X11 dynamic | `services.xserver.windowManager.awesome` | <https://wiki.nixos.org/wiki/AwesomeWM> |
| River | Wayland dynamic | `programs.river` | <https://wiki.nixos.org/wiki/River> |

### Sound

| Server | NixOS Module | Description | URL |
|--------|-------------|-------------|-----|
| PipeWire | `services.pipewire.enable` | Default sound server on current NixOS | <https://wiki.nixos.org/wiki/PipeWire> |
| PulseAudio | `services.pulseaudio.enable` | Legacy sound server | <https://wiki.nixos.org/wiki/PulseAudio> |
| ALSA | `sound.enable` | Kernel-level sound (base layer) | <https://wiki.nixos.org/wiki/ALSA> |

### GPU Drivers

| GPU | NixOS Module | Description | URL |
|-----|-------------|-------------|-----|
| NVIDIA (proprietary) | `services.xserver.videoDrivers = ["nvidia"]` | Official NVIDIA driver | <https://wiki.nixos.org/wiki/Nvidia> |
| NVIDIA (open-source) | `services.xserver.videoDrivers = ["nouveau"]` | Community reverse-engineered driver | <https://wiki.nixos.org/wiki/Nouveau> |
| AMD | `services.xserver.videoDrivers = ["amdgpu"]` | Open-source AMD GPU driver | <https://wiki.nixos.org/wiki/AMDGPU> |
| Intel | `services.xserver.videoDrivers = ["modesetting"]` | Open-source Intel GPU driver | <https://wiki.nixos.org/wiki/Intel_Graphics> |
| Vulkan | `hardware.opengl.extraPackages` | Vulkan API support (per-GPU) | <https://wiki.nixos.org/wiki/Accelerated_Video_Playback> |

### Gaming

| Tool | NixOS Module/Package | Description | URL |
|------|---------------------|-------------|-----|
| Steam | `programs.steam.enable` | Steam client and runtime | <https://wiki.nixos.org/wiki/Steam> |
| Gamescope | `programs.gamescope` | Micro-compositor for Steam Deck mode | <https://wiki.nixos.org/wiki/Gamescope> |
| Wine | `pkgs.wine` | Windows compatibility layer | <https://wiki.nixos.org/wiki/Wine> |
| Proton | Via Steam | Valve's Wine fork for gaming | <https://wiki.nixos.org/wiki/Steam> |
| Lutris | `pkgs.lutris` | Game launcher for multiple platforms | <https://wiki.nixos.org/wiki/Lutris> |
| MangoHud | `pkgs.mangohud` | Performance overlay for Vulkan/OpenGL | <https://wiki.nixos.org/wiki/MangoHud> |
| Jovian NixOS | External module | SteamOS-like experience on x86_64 | <https://github.com/Jovian-Experiments/Jovian-NixOS> |

### Networking

| Topic | NixOS Module/Option | URL |
|-------|---------------------|-----|
| NetworkManager | `networking.networkmanager.enable` | <https://wiki.nixos.org/wiki/NetworkManager> |
| systemd-networkd | `networking.useNetworkd` | <https://wiki.nixos.org/wiki/Systemd-networkd> |
| Network interfaces | `networking.interfaces` | <https://wiki.nixos.org/wiki/Networking> |
| DNS | `networking.nameservers` | <https://wiki.nixos.org/wiki/Networking#dns> |
| Tailscale | `services.tailscale.enable` | <https://wiki.nixos.org/wiki/Tailscale> |
| WireGuard | `networking.wg-quick.interfaces` | <https://wiki.nixos.org/wiki/WireGuard> |
| nginx | `services.nginx` | <https://wiki.nixos.org/wiki/Nginx> |

### Bluetooth

| Module | Description | URL |
|--------|-------------|-----|
| `hardware.bluetooth.enable` | Enable Bluetooth support | <https://wiki.nixos.org/wiki/Bluetooth> |
| `services.blueman.enable` | Blueman GUI for Bluetooth management | <https://wiki.nixos.org/wiki/Bluetooth> |

### WiFi

| Module | Description | URL |
|--------|-------------|-----|
| NetworkManager | `networking.networkmanager.enable` — manages WiFi connections | <https://wiki.nixos.org/wiki/NetworkManager> |
| iwd | `networking.wireless.iwd.enable` — alternative to wpa_supplicant | <https://wiki.nixos.org/wiki/Iwd> |

### Firewall

| Module | Description | URL |
|--------|-------------|-----|
| `networking.firewall.enable` | Enable the NixOS firewall (nftables) | <https://wiki.nixos.org/wiki/Firewall> |
| `networking.firewall.allowedTCPPorts` | Open specific TCP ports | <https://wiki.nixos.org/wiki/Firewall> |
| `networking.firewall.allowedUDPPorts` | Open specific UDP ports | <https://wiki.nixos.org/wiki/Firewall> |

### Security & Secrets

| Tool | Description | URL |
|------|-------------|-----|
| sops-nix | Secrets management with Mozilla SOPS | <https://github.com/Mic92/sops-nix> |
| agenix | Secrets management with age encryption | <https://github.com/ryantm/agenix> |
| TPM support | `security.tpm2.enable` | <https://wiki.nixos.org/wiki/TPM> |
| Secure Boot | Lanzaboote module | <https://github.com/nix-community/lanzaboote> |
| nix-mineral | Security hardening module | <https://github.com/nix-community/nix-mineral> |

### Virtualization & Containers

| Tool | NixOS Module | Description | URL |
|------|-------------|-------------|-----|
| Docker | `virtualisation.docker.enable` | Docker daemon | <https://wiki.nixos.org/wiki/Docker> |
| Podman | `virtualisation.podman.enable` | Rootless container runtime | <https://wiki.nixos.org/wiki/Podman> |
| libvirt/QEMU/KVM | `virtualisation.libvirtd.enable` | VM hypervisor | <https://wiki.nixos.org/wiki/Libvirt> |
| Virt-Manager | `programs.virt-manager.enable` | GUI for VM management | <https://wiki.nixos.org/wiki/Virt-manager> |
| Waydroid | `services.waydroid.enable` | Android in a container | <https://wiki.nixos.org/wiki/Waydroid> |
| Distrobox | `pkgs.distrobox` | Containerized development environments | <https://wiki.nixos.org/wiki/Distrobox> |

### Font Configuration

| Module | Description | URL |
|--------|-------------|-----|
| `fonts.packages` | List of fonts to install system-wide | <https://wiki.nixos.org/wiki/Fonts> |
| `fonts.fontDir.enable` | Create `/run/current-system/sw/share/fonts` | <https://wiki.nixos.org/wiki/Fonts> |
| `fonts.fontconfig` | Fontconfig rules and preferences | <https://wiki.nixos.org/wiki/Fonts> |

### Locale, Timezone & Keyboard

| Option | Description | URL |
|--------|-------------|-----|
| `i18n.defaultLocale` | System locale (e.g., `en_US.UTF-8`) | <https://wiki.nixos.org/wiki/Locales> |
| `i18n.extraLocaleSettings` | Per-category locale overrides | <https://wiki.nixos.org/wiki/Locales> |
| `time.timeZone` | Timezone (e.g., `America/New_York`) | <https://nixos.org/manual/nixos/stable/#opt-time.timeZone> |
| `services.xserver.xkb.layout` | Keyboard layout (e.g., `us`, `de`) | <https://nixos.org/manual/nixos/stable/#opt-services.xserver.xkb.layout> |
| `services.xserver.xkb.variant` | Keyboard variant (e.g., `colemak`, `dvorak`) | <https://nixos.org/manual/nixos/stable/#opt-services.xserver.xkb.variant> |
| `console.keyMap` | Console (TTY) keymap | <https://nixos.org/manual/nixos/stable/#opt-console.keyMap> |

### User & Group Management

| Option | Description | URL |
|--------|-------------|-----|
| `users.users.<name>` | Declare a system user | <https://nixos.org/manual/nixos/stable/#sec-users-and-groups> |
| `users.groups.<name>` | Declare a group | <https://nixos.org/manual/nixos/stable/#sec-users-and-groups> |
| `users.mutableUsers` | Whether users can be modified after activation | <https://nixos.org/manual/nixos/stable/#opt-users.mutableUsers> |
| `users.users.<name>.extraGroups` | Assign user to supplementary groups | <https://nixos.org/manual/nixos/stable/#opt-users.users._name_.extraGroups> |

### Sudo & doas

| Option | Description | URL |
|--------|-------------|-----|
| `security.sudo.enable` | Enable sudo (default: enabled) | <https://nixos.org/manual/nixos/stable/#opt-security.sudo.enable> |
| `security.sudo.wheelNeedsPassword` | Whether wheel group members need a password | <https://nixos.org/manual/nixos/stable/#opt-security.sudo.wheelNeedsPassword> |
| `security.doas.enable` | Enable doas as a lightweight sudo alternative | <https://nixos.org/manual/nixos/stable/#opt-security.doas.enable> |

### SSH Server

| Option | Description | URL |
|--------|-------------|-----|
| `services.openssh.enable` | Enable the OpenSSH server | <https://wiki.nixos.org/wiki/OpenSSH> |
| `services.openssh.settings` | sshd_config as an attribute set | <https://wiki.nixos.org/wiki/OpenSSH> |
| `services.openssh.authorizedKeys` | Declarative SSH key management | <https://wiki.nixos.org/wiki/OpenSSH> |

### Printing & Scanning

| Service | NixOS Module | Description | URL |
|---------|-------------|-------------|-----|
| CUPS | `services.printing.enable` | Common UNIX Printing System | <https://wiki.nixos.org/wiki/Printing> |
| SANE | `hardware.sane.enable` | Scanner access | <https://wiki.nixos.org/wiki/Printing#scanning> |
| Avahi | `services.avahi.enable` | mDNS/DNS-SD for network printer discovery | <https://wiki.nixos.org/wiki/Printing> |

### Power Management

| Tool | NixOS Module | Description | URL |
|------|-------------|-------------|-----|
| TLP | `services.tlp.enable` | Advanced power management for laptops | <https://wiki.nixos.org/wiki/Power_management> |
| auto-cpufreq | `services.auto-cpufreq.enable` | CPU frequency scaling optimization | <https://wiki.nixos.org/wiki/Power_management> |
| thermald | `services.thermald.enable` | Intel thermal daemon | <https://wiki.nixos.org/wiki/Power_management> |

### Logging

| Module | Description | URL |
|--------|-------------|-----|
| `services.journald` | systemd journal configuration | <https://nixos.org/manual/nixos/stable/#opt-services.journald> |
| `journalctl` | CLI tool for viewing logs | `man journalctl` |
| `services.rsyslogd` | Traditional syslog daemon | <https://nixos.org/manual/nixos/stable/#opt-services.rsyslogd> |

### Systemd Services & Timers

| Topic | Description | URL |
|-------|-------------|-----|
| `systemd.services` | Declarative systemd service definitions | <https://nixos.org/manual/nixos/stable/#sec-systemd> |
| `systemd.timers` | Declarative systemd timer definitions | <https://nixos.org/manual/nixos/stable/#sec-systemd> |
| `systemd.packages` | Load systemd units from a package | <https://nixos.org/manual/nixos/stable/#opt-systemd.packages> |
| `systemctl` | CLI for managing services (`status`, `start`, `stop`, `restart`) | `man systemctl` |

### Flatpak & AppImage

| Module | Description | URL |
|--------|-------------|-----|
| `services.flatpak.enable` | Enable Flatpak alongside NixOS | <https://wiki.nixos.org/wiki/Flatpak> |
| AppImage | Run AppImage files directly (requires FHS userland or `nix-ld`) | <https://wiki.nixos.org/wiki/AppImage> |
| `programs.nix-ld.enable` | Run unpatched dynamic binaries on NixOS | <https://wiki.nixos.org/wiki/Nix-ld> |

### WSL Setup

| Resource | Description | URL |
|----------|-------------|-----|
| NixOS-WSL | NixOS on Windows Subsystem for Linux | <https://github.com/nix-community/NixOS-WSL> |
| WSL installation | Configuration for WSL backend | <https://wiki.nixos.org/wiki/NixOS_on_WSL> |

### Cloud Providers

| Provider | Description | URL |
|----------|-------------|-----|
| Hetzner | NixOS images available on Hetzner Cloud | <https://wiki.nixos.org/wiki/Hetzner> |
| AWS | NixOS AMIs on Amazon EC2 | <https://wiki.nixos.org/wiki/Amazon_EC2> |
| DigitalOcean | NixOS available as a distribution | <https://wiki.nixos.org/wiki/DigitalOcean> |
| nixos-generators | Generate custom cloud images from NixOS config | <https://github.com/nix-community/nixos-generators> |

---

## User-Level Configuration

### Shell Configuration

| Shell | NixOS Module / Home Manager | URL |
|-------|----------------------------|-----|
| bash | `programs.bash` (NixOS) / `programs.bash` (HM) | <https://nix-community.github.io/home-manager/options.html#opt-programs.bash> |
| zsh | `programs.zsh` (NixOS) / `programs.zsh` (HM) | <https://nix-community.github.io/home-manager/options.html#opt-programs.zsh> |
| fish | `programs.fish` (NixOS) / `programs.fish` (HM) | <https://nix-community.github.io/home-manager/options.html#opt-programs.fish> |
| nushell | `programs.nushell` (NixOS) / `programs.nushell` (HM) | <https://nix-community.github.io/home-manager/options.html#opt-programs.nushell> |

### Terminal Emulators

| Terminal | Home Manager Module | URL |
|----------|-------------------|-----|
| Alacritty | `programs.alacritty` | <https://nix-community.github.io/home-manager/options.html#opt-programs.alacritty> |
| Kitty | `programs.kitty` | <https://nix-community.github.io/home-manager/options.html#opt-programs.kitty> |
| foot | `programs.foot` | <https://nix-community.github.io/home-manager/options.html#opt-programs.foot> |
| GNOME Terminal | `programs.gnome-terminal` | <https://nix-community.github.io/home-manager/options.html#opt-programs.gnome-terminal> |

### Editors & IDEs

| Editor | NixOS Module / Home Manager | URL |
|--------|----------------------------|-----|
| Neovim | `programs.neovim` (NixOS) / `programs.neovim` (HM) | <https://wiki.nixos.org/wiki/Neovim> |
| Helix | `programs.helix` (NixOS) / `programs.helix` (HM) | <https://wiki.nixos.org/wiki/Helix> |
| Emacs | `services.emacs` (NixOS) / `programs.emacs` (HM) | <https://wiki.nixos.org/wiki/Emacs> |
| VS Code | `programs.vscode` (HM) | <https://wiki.nixos.org/wiki/Visual_Studio_Code> |
| JetBrains | `programs.jetbrains` (via nixpkgs) | <https://wiki.nixos.org/wiki/JetBrains> |
| NixVim | Nix module system for Neovim | <https://github.com/nix-community/nixvim> |

### Browsers

| Browser | NixOS Module | URL |
|---------|-------------|-----|
| Firefox | `programs.firefox` (NixOS) / `programs.firefox` (HM) | <https://wiki.nixos.org/wiki/Firefox> |
| Chromium | `pkgs.chromium` | <https://wiki.nixos.org/wiki/Chromium> |
| Tor Browser | `pkgs.tor-browser-bundle` | <https://wiki.nixos.org/wiki/Tor_Browser> |

### File Managers

| File Manager | Package | URL |
|--------------|---------|-----|
| Thunar | `pkgs.xfce.thunar` | <https://docs.xfce.org/xfce/thunar/start> |
| Nautilus | `pkgs.nautilus` | <https://wiki.gnome.org/Apps/Files> |
| Dolphin | `pkgs.dolphin` | <https://apps.kde.org/dolphin/> |
| ranger | `pkgs.ranger` (CLI) | <https://github.com/ranger/ranger> |
| yazi | `pkgs.yazi` (CLI) | <https://github.com/sxyazi/yazi> |

### File Sync

| Service | NixOS Module | URL |
|---------|-------------|-----|
| Syncthing | `services.syncthing.enable` | <https://wiki.nixos.org/wiki/Syncthing> |
| Nextcloud (client) | `services.nextcloud-client` | <https://wiki.nixos.org/wiki/Nextcloud> |
| Nextcloud (server) | `services.nextcloud` | <https://wiki.nixos.org/wiki/Nextcloud> |

### Password Managers

| Manager | Package / Module | URL |
|---------|-----------------|-----|
| KeePassXC | `pkgs.keepassxc` | <https://wiki.nixos.org/wiki/KeePassXC> |
| Bitwarden | `pkgs.bitwarden-desktop` | <https://bitwarden.com/> |
| pass | `programs.password-store` (HM) | <https://wiki.nixos.org/wiki/Pass> |
| 1Password | `programs._1password` (HM) | <https://github.com/nix-community/home-manager> |

---

## Package Discovery

| Tool | Description | URL |
|------|-------------|-----|
| search.nixos.org/packages | Official web interface to nixpkgs packages | <https://search.nixos.org/packages> |
| Nix Package Versions | Browse historical package versions and channel revisions | <https://lazamar.co.uk/nix-versions/> |
| Noogle | Search engine for Nix library functions by type signature | <https://noogle.dev/> |
| Searchix | Search interface for Nixpkgs, NixOS, Home Manager, and Darwin options | <https://searchix.extranix.com/> |
| nix-index | Locate which package provides a given file path | <https://github.com/nix-community/nix-index-database> |
| MyNixOS | Flake browser and configuration generator | <https://mynixos.com/> |
| FlakeHub | Platform for discovering and publishing Nix flakes | <https://flakehub.com/> |
| Nixhub | Search package versions with API | <https://nixhub.io/> |

---

## Option Search

| Tool | Description | URL |
|------|-------------|-----|
| search.nixos.org/options | Official NixOS and Home Manager option search | <https://search.nixos.org/options> |
| NüschtOS Search | Static-page search for NixOS options | <https://mipmip.github.io/nixos-options-search/> |
| manix | CLI tool for searching Nixpkgs, NixOS, and Home Manager documentation | <https://github.com/ssliver/manix> |
| optnix | TUI option searcher for NixOS modules | <https://github.com/juspay/optnix> |

---

## CLI Utilities

### Build & Rebuild Wrappers

| Tool | Description | URL |
|------|-------------|-----|
| nh | Wrapper for `nixos-rebuild` and `home-manager` with colored output | <https://github.com/nix-community/nh> |
| nixos-rebuild (built-in) | Built-in NixOS configuration builder and switcher | `nixos.org/manual/nixos/stable/#sec-changing-config` |
| home-manager switch | Home Manager configuration activator | <https://nix-community.github.io/home-manager/> |
| darwin-rebuild | nix-darwin configuration builder | <https://github.com/LnL7/nix-darwin> |

### Package Search & Indexing

| Tool | Description | URL |
|------|-------------|-----|
| nix-index / nix-index-database | Maps file paths to packages that provide them | <https://github.com/nix-community/nix-index-database> |
| comma | Runs binaries from nix-index without installing the package | <https://github.com/boydaihungst/comma> |
| manix | CLI search for options, functions, and package documentation | <https://github.com/ssliver/manix> |

### Store Inspection & Visualization

| Tool | Description | URL |
|------|-------------|-----|
| nix-tree | Interactive TUI for browsing derivation dependencies | <https://github.com/utdemir/nix-tree> |
| nix-du | Visualizes which GC roots consume the most store space | <https://github.com/samueldr/nix-du> |
| nix-melt | TUI viewer for `flake.lock` | <https://github.com/berberman/nix-melt> |
| nix-output-monitor | Displays build progress with graphs and timing | <https://github.com/maralorn/nix-output-monitor> |

### Diff & Comparison

| Tool | Description | URL |
|------|-------------|-----|
| nix-diff | Explains why two store paths differ at the derivation level | <https://github.com/Gabriel439/nix-diff> |
| nvd | Compares package versions between NixOS generations | <https://github.com/astro/nvd> |

### Maintenance & Cleanup

| Tool | Description | URL |
|------|-------------|-----|
| nix-collect-garbage (built-in) | Garbage collector for removing unused store paths | `nix.dev/manual/nix/stable/command-ref/nix-collect-garbage` |
| nix-store --optimize | Deduplicates identical files in the store | `nix.dev/manual/nix/stable/command-ref/nix-store-optimise` |
| nix-prefetch | Computes hashes and download URLs for source archives | <https://github.com/nix-community/nix-prefetch> |

### Nix Run Wrappers

| Tool | Description | URL |
|------|-------------|-----|
| nix-alien | Runs binaries not packaged in nixpkgs by patching library paths | <https://github.com/thiagokokada/nix-alien> |

---

## Development Environments

| Tool | Description | URL |
|------|-------------|-----|
| `nix-shell` | Creates an ad-hoc shell environment from a Nix expression | `nix.dev/manual/nix/stable/command-ref/nix-shell` |
| `nix develop` | Flake-aware replacement for `nix-shell` | `nix.dev/manual/nix/stable/command-ref/new-cli/nix3-develop` |
| `nix shell` | Runs a shell with packages from a flake | `nix.dev/manual/nix/stable/command-ref/new-cli/nix3-shell` |
| direnv | Loads/unloads environment variables per directory | <https://direnv.net/> |
| nix-direnv | flake-compliant Nix loader for direnv | <https://github.com/nix-community/nix-direnv> |
| devenv | Reproducible development environments with built-in services | <https://github.com/cachix/devenv> |
| Devbox | Shareable development environments | <https://github.com/jetpack-io/devbox> |
| devshell | `mkShell` replacement with TOML-based configuration | <https://github.com/numtide/devshell> |
| make-shell | Modular `mkShell` replacement with composable inputs | <https://github.com/antonk52/make-shell> |

---

## Code Quality Tools

### Formatters

| Tool | Description | URL |
|------|-------------|-----|
| alejandra | Nix code formatter | <https://github.com/kamadorueda/alejandra> |
| nixfmt | Reference Nix formatter (RFC 166 compliant) | <https://github.com/NixOS/nixfmt> |
| treefmt-nix | Multi-language project formatter via a single Nix file | <https://github.com/numtide/treefmt-nix> |

### Linters

| Tool | Description | URL |
|------|-------------|-----|
| statix | Lints and fixes Nix anti-patterns | <https://github.com/nerdypepper/statix> |
| deadnix | Identifies unused bindings in Nix files | <https://github.com/astro/deadnix> |
| nixpkgs-hammering | Lints nixpkgs expressions for common issues | <https://github.com/jtojnar/nixpkgs-hammering> |
| pre-commit-hooks.nix | Integrates linters and formatters as Git pre-commit hooks | <https://github.com/cachix/pre-commit-hooks.nix> |

### Language Servers (LSP)

| Tool | Description | URL |
|------|-------------|-----|
| nil | Nix language server | <https://github.com/oxalica/nil> |
| nixd | Nix language server based on Nix libraries | <https://github.com/nix-community/nixd> |

---

## Language-Specific Packaging

### Rust

| Tool | Description | URL |
|------|-------------|-----|
| crane | General-purpose Rust build framework | <https://github.com/ipetkov/crane> |
| fenix | Rust toolchain overlays | <https://github.com/nix-community/fenix> |
| naersk | Builds Rust packages from `Cargo.toml` | <https://github.com/nix-community/naersk> |
| cargo2nix | Generates Nix expressions from Cargo workspaces | <https://github.com/cargo2nix/cargo2nix> |
| rust-overlay | Pre-built Rust toolchain overlays for flake inputs | <https://github.com/oxalica/rust-overlay> |
| nix-cargo-integration | Integrates Cargo projects with Nix | <https://github.com/yusdacra/nix-cargo-integration> |

### Python

| Tool | Description | URL |
|------|-------------|-----|
| poetry2nix | Converts Poetry projects to Nix derivations | <https://github.com/nix-community/poetry2nix> |
| uv2nix | Builds Python packages using uv as the resolver | <https://github.com/adisbladis/uv2nix> |
| Python in Nixpkgs | `pkgs.python3`, `buildPythonPackage`, `python3Packages` | <https://nixos.org/manual/nixpkgs/stable/#python> |

### Node.js / JavaScript

| Tool | Description | URL |
|------|-------------|-----|
| Napalm | Node.js package builder | <https://github.com/nix-community/napalm> |
| node2nix | Generates Nix expressions from `package.json` | <https://github.com/svanderburg/node2nix> |
| npmlock2nix | Builds Node.js projects from `package-lock.json` | <https://github.com/nix-community/npmlock2nix> |

### Go

| Tool | Description | URL |
|------|-------------|-----|
| gomod2nix | Builds Go projects from `go.mod` | <https://github.com/nix-community/gomod2nix> |

### Haskell

| Tool | Description | URL |
|------|-------------|-----|
| cabal2nix | Generates Nix expressions from `.cabal` files | <https://github.com/NixOS/cabal2nix> |
| haskell.nix | Alternative Haskell infrastructure | <https://github.com/input-output-hk/haskell.nix> |
| haskell-flake | Flake utilities for Haskell projects | <https://github.com/justinwoo/haskell-flake> |

### Other Languages

| Language | Tool | URL |
|----------|------|-----|
| PHP | composer2nix | <https://github.com/svanderburg/composer2nix> |
| Ruby | Bundix | <https://github.com/nix-community/bundix> |
| Java | mvn2nix | <https://github.com/nix-community/mvn2nix> |
| Scala | sbt-derivation | <https://github.com/zio/sbt-derivation> |
| Scala | sbtix | <https://github.com/nix-community/sbtix> |
| .NET | dotnetCorePackages | <https://nixos.org/manual/nixpkgs/stable/#dotnet> |
| OCaml | opam2nix | <https://github.com/nix-community/opam2nix> |
| Clojure | clj-nix | <https://github.com/jlesquembre/clj-nix> |
| Crystal | crystal2nix | <https://github.com/nix-community/crystal2nix> |
| Elm | elm2nix | <https://github.com/nix-community/elm2nix> |
| Gleam | nix-gleam | <https://github.com/ntjess/nix-gleam> |
| Julia | Manifest2Nix.jl | <https://github.com/JuliaNix/Manifest2Nix.jl> |
| PureScript | purs-nix | <https://github.com/jordanisaacs/purs-nix> |
| Zig | zig2nix | <https://github.com/nix-community/zig2nix> |
| Zig | zon2nix | <https://github.com/nix-community/zon2nix> |
| Lean | lean4-nix | <https://github.com/leanprover/lean4-nix> |
| Arduino | nixduino | <https://github.com/nix-community/nixduino> |
| Multiple | dream2nix | <https://github.com/nix-community/dream2nix> |

---

## Data Science & ML

| Resource | Description | URL |
|----------|-------------|-----|
| Data Science Workgroup (Wiki) | Overview of tooling in Nix: Python, R, Julia, Jupyter | <https://wiki.nixos.org/wiki/Data_Science_workgroup> |
| JupyterWith | Nix-based framework for declarative Jupyter environments | <https://github.com/tweag/jupyterWith> |
| rix | R package for creating reproducible Nix-based R environments | <https://docs.ropensci.org/rix/> |
| Python environments (nix.dev) | Official tutorial on Python development with Nix | <https://nix.dev/tutorials/nixos/python> |

---

## Binary Caches

| Service | Type | Description | URL |
|---------|------|-------------|-----|
| cache.nixos.org | Public | Official NixOS binary cache (default substituter) | <https://cache.nixos.org/> |
| Cachix | Hosted | Managed binary cache service with push/pull CLI | <https://www.cachix.org/> |
| Attic | Self-hosted | Multi-tenant binary cache server | <https://github.com/zhaofengli/attic> |
| nix-community cache | Public | Community-maintained cache | <https://nix-community.cachix.org/> |

---

## Configuration Editors & GUIs

| Tool | Type | Description | URL |
|------|------|-------------|-----|
| Nix Software Center | Desktop (GTK) | GUI for browsing and installing nixpkgs packages | <https://github.com/vlinkz/nix-software-center> |
| NixOS Configuration Editor | Desktop (Rust/GTK) | GUI editor for NixOS configuration files | <https://github.com/nix-community/nixos-config-editor> |
| MyNixOS | Web | Flake browser, option search, and configuration generator | <https://mynixos.com/> |

---

## Overlays & External Repos

| Repository | Description | URL |
|------------|-------------|-----|
| NUR (Nix User Repositories) | Aggregates user-maintained packages | <https://github.com/nix-community/nur> |
| chaotic-nyx | Daily package builds from nixpkgs master | <https://github.com/chaotic-cx/nyx> |
| nixpkgs-wayland | Wayland compositor and tool packages | <https://github.com/nix-community/nixpkgs-wayland> |
| neovim-nightly-overlay | Daily builds of Neovim | <https://github.com/nix-community/neovim-nightly-overlay> |
| zig-overlay | Mirrored Zig compiler binaries | <https://github.com/mitchellh/zig-overlay> |
| System Manager | System configuration for non-NixOS Linux distributions | <https://github.com/nix-community/system-manager> |

### Overlay Usage Patterns

| Pattern | Description | Example |
|---------|-------------|---------|
| Override a single package | Replace one package in nixpkgs with a different version | `nixpkgs.overlays = [ (final: prev: { firefox = prev.firefox-bin.overrideAttrs {...}; }) ];` |
| Add a package from a flake input | Import packages from an external flake | `inputs.my-overlay.packages.${pkgs.system}` |
| Use an overlay from a Git repository | Load overlay from a remote repo | `builtins.fetchTarball "https://github.com/..."` |
| Multiple overlays | Stack overlays via a list | `nixpkgs.overlays = [ overlay1 overlay2 overlay3 ];` |
| Flake `nixpkgs.overlays` | Declarative overlay application in flakes | `inputs.nixpkgs.lib.nixosSystem { overlays = [...]; }` |

---

## NixOS Modules (Community)

| Module | Description | URL |
|--------|-------------|-----|
| Home Manager | Declarative user-level environment and dotfile management | <https://github.com/nix-community/home-manager> |
| nix-darwin | System configuration management for macOS | <https://github.com/LnL7/nix-darwin> |
| impermanence | Manages persistent state across reboots | <https://github.com/nix-community/impermanence> |
| Stylix | System-wide color scheme and typography theming | <https://github.com/danth/stylix> |
| base16.nix | Theme generation from base16 color scheme definitions | <https://github.com/SenchoPens/base16.nix> |
| NixVim | Neovim distribution configured via Nix modules | <https://github.com/nix-community/nixvim> |
| musnix | Real-time audio kernel and JACK/PipeWire configuration | <https://github.com/musnix/musnix> |
| Self Host Blocks | Modular server configuration for self-hosted services | <https://github.com/ricott1/selfhostblocks> |
| Simple NixOS Mailserver | Complete mailserver configuration | <https://gitlab.com/simple-nixos-mailserver/nixos-mailserver> |
| nix-bitcoin | Bitcoin node configuration | <https://github.com/nix-bitcoin/nix-bitcoin> |
| nix-topology | Infrastructure diagram generation from NixOS configs | <https://github.com/oddlama/nix-topology> |
| NixOS Hardware | Hardware-specific NixOS modules | <https://github.com/NixOS/nixos-hardware> |
| Jovian NixOS | Steam Deck and SteamOS-like environment | <https://github.com/Jovian-Experiments/Jovian-NixOS> |
| NixOS-WSL | NixOS on Windows Subsystem for Linux | <https://github.com/nix-community/NixOS-WSL> |
| disko | Declarative disk partitioning and formatting | <https://github.com/nix-community/disko> |
| sops-nix | Secrets management with Mozilla SOPS | <https://github.com/Mic92/sops-nix> |
| agenix | Secrets management with age encryption | <https://github.com/ryantm/agenix> |
| nix-mineral | Security hardening module | <https://github.com/nix-community/nix-mineral> |
| lanzaboote | Secure Boot with systemd-boot | <https://github.com/nix-community/lanzaboote> |
| robotnix | Declarative Android (AOSP) image building | <https://github.com/nix-community/robotnix> |

---

## Operational Notes

- **`nixos-unstable` vs `nixos-XX.XX`**: The `nixos-unstable` channel tracks the latest packages; `nixos-XX.XX` (e.g., `nixos-24.11`) tracks point releases with a 6-month cycle.
- **Pinning nixpkgs**: Flake inputs are locked in `flake.lock`, ensuring reproducible builds across machines and time. Non-flake usage can use `nixpkgs-unstable` channel or [niv](https://github.com/nmattia/niv) for pinning.
- **`nix develop` for per-project environments**: Declare dependencies in `devShells` rather than installing globally.
- **Binary cache configuration**: Adding a substituter such as Cachix reduces build times. Configure via `nix.settings.substituters` and `nix.settings.trusted-public-keys`.
- **Configuration in Git**: Keep `/etc/nixos` (or your flake directory) under version control for rollback and auditing.
- **Garbage collection**: `nix-collect-garbage -d` removes old generations and frees store space.
- **Declarative service configuration**: Use NixOS modules (`services.*`, `programs.*`) rather than editing systemd units or config files directly.

---

## Common Issues & Mitigations

| Issue | Cause | Mitigation |
|-------|-------|------------|
| `/nix/store` grows indefinitely | Nix never deletes store paths automatically | Run `nix-collect-garbage -d` to remove old generations |
| Packages installed with `nix-env` are not reproducible | `nix-env` modifies a user profile imperatively | Use `environment.systemPackages` or `home.packages` |
| Rebuilding takes a long time | No binary cache configured for custom packages | Set up Cachix or a custom substituter |
| Flake inputs are not updating | `flake.lock` pins inputs | Run `nix flake update` or `nix flake lock --update-input <name>` |
| Home Manager and NixOS modules conflict | Same option managed by both | Scope options to either `nixosConfigurations` or `homeConfigurations` |
| Container networking fails | Firewall rules block container DNS or forwarding | Configure `networking.firewall.extraCommands` for the container network |
| Missing documentation for options | Option descriptions may be sparse in community modules | Check the module source in nixpkgs or the module's repository |
| Broken config after rebuild | Configuration error in Nix files | Select a previous generation from the boot menu or run `nixos-rebuild switch --rollback` |
| `nixos-rebuild` fails with "failed to build" | Package build error in nixpkgs | Check [status.nixos.org](https://status.nixos.org/) for channel status; try a different revision |

---

## Community & Communication

| Channel | Platform | URL |
|---------|----------|-----|
| Discourse | Forum | <https://discourse.nixos.org/> |
| Matrix | Chat | <https://matrix.to/#/#nix:nixos.org> |
| IRC | Libera.Chat `#nixos` | <https://web.libera.chat/#nixos> |
| Discord | Unofficial community server | <https://discord.gg/naMgvexb6q> |
| Reddit | r/NixOS | <https://www.reddit.com/r/NixOS/> |
| NixOS Wiki | Community documentation | <https://wiki.nixos.org/> |

---

## Blog Aggregators & News

| Resource | Description | URL |
|----------|-------------|-----|
| Planet NixOS | Aggregates blog posts from Nix community members | <https://planet.nixos.org/> |
| NixCon Talks | Archive of conference presentations | <https://talks.nixcon.org/> |
| Determinate Systems Blog | Technical articles on Nix and flakes | <https://determinate.systems/posts> |
| Tweag Blog | Nix-related engineering posts | <https://www.tweag.io/blog/> |
| Nixcademy Blog | Nix training and consulting articles | <https://nixcademy.com/blog/> |

---

## Contributing

Additions should be:

1. **Related to Nix/NixOS** — tools, documentation, modules, or resources used within the ecosystem
2. **Actively maintained** — recent activity or stable with no critical open issues
3. **Described factually** — state what it does
4. **Placed in the correct section** — use the most specific applicable category

To contribute, open a pull request with the resource added.

---

## License

[![CC0](https://licensebuttons.net/p/zero/1.0/88x31.png)](https://creativecommons.org/publicdomain/zero/1.0/)

This document is dedicated to the public domain under the [CC0 1.0 Universal](https://creativecommons.org/publicdomain/zero/1.0/) license.

---

<p align="center">
  <em>Last updated: 2026-04-07</em>
</p>
