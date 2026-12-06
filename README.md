```
╔────────────────────────────────────────────────────────────────────────────────────────╗
│                                                                                        │
│                                                                                        │
│                                                                                        │
│         __    ____    __                                                               │
│        /  \   \   \  /  \                                                              │
│        \   \   \   \/   /                                                              │
│      ___\   \___\      /                                                               │
│     /            \    /   /\                                                           │
│    /______________\   \  /  \                                                          │
│         /   /      \   \/   /       ___ ___      __    ___   __  __  __                │
│  ______/   /        \  /   /___   /' __` __`\  /'__`\ / __`\/\ \/\ \/\ \               │
│ /         /          \/        \  /\ \/\ \/\ \/\  __//\ \L\ \ \ \_/ \_/ \              │
│ \____    /\          /   ______/  \ \_\ \_\ \_\ \____\ \____/\ \___x___/'              │
│     /   /  \        /   /          \/_/\/_/\/_/\/____/\/___/  \/__//__/                │
│    /   /\   \______/___/_____                                                          │
│    \  /  \   \              /                                                          │
│     \/   /    \____    ____/                                                           │
│         /      \   \   \                                                               │
│        /   /\   \   \   \                                                              │
│        \__/  \___\   \__/                                                              │
│                                                                                        │
│                                                                                        │
│                                                                                        │
╚────────────────────────────────────────────────────────────────────────────────────────╝
```

Hi! I build **reproducible infrastructure and developer tooling with Nix**, and on the side I reverse engineer and hack on **embedded hardware**.

> 🔎 **Open to roles in Nix / infrastructure / platform engineering / embedded Linux / full-stack web development.**

📦 Most of my personal projects live on Codeberg: **[codeberg.org/oricat](https://codeberg.org/oricat)**

## Skills

- **Nix:** flakes, NixOS modules, overlays, home-manager, disko, sops-nix, NixOS VM tests, deploy-rs, Lix
- **Infra / DevOps:** self-hosted Nix CI (Gradient), binary caches, remote builders, GCP Cloud Run pipelines, Infisical, Tailscale, nginx/ACME, PostgreSQL, Prometheus/Grafana, Docker images built with Nix
- **Embedded / hardware:** firmware patching (Ingenic X1600 MIPS), BLE protocol reverse engineering, NVIDIA Jetson, Apple Silicon (Asahi Linux)
- **Languages:** Nix, CFML (Lucee), Python, Shell, Lua, Rust, QML, TypeScript, PowerShell

## Work @ [emotions-ch](https://github.com/emotions-ch)

| Project | What it is |
|---|---|
| **[lucee-nix](https://github.com/emotions-ch/lucee-nix)** | Nix flake for building, testing and deploying Lucee/CFML apps: overlays, prebuilt and from-source Lucee builds, an extension catalog, a managed and patched MasaCMS, declarative CFConfig, a Docker image builder tested in a NixOS VM, and `nix flake init` templates. I'm the main author. |
| **[lucee-manager](https://github.com/emotions-ch/lucee-manager)** | CLI that finds Lucee dev instances, assigns them ports and generates and runs an nginx reverse proxy in front of them |
| **[Mura-Patcher](https://github.com/emotions-ch/Mura-Patcher)** | Python security patcher for Mura CMS 7.2–7.4, with a Windows `.exe` cross-built using Nix |
| **Company infrastructure** *(private)* | NixOS fleet flake: disko-provisioned build hosts with hardening and sops secrets, a self-hosted Gradient CI organisation declared in Nix, remote KVM builders, Cloud Run deploys of Nix-built images, self-hosted Infisical, SSH reachable only over Tailscale, installer images and NixOS tests |
| **Developer environment** *(private)* | NixOS-on-WSL onboarding: one PowerShell script installs WSL, the distro and the flake config, handles auth, connects the CI as an MCP server for AI tooling, and keeps the machine updated with a timer |
| **Client work** *(private)* | Maintained and migrated 40+ CFML / Masa CMS websites, intranets and ERP/DMS apps, including Mura → Masa upgrade guides, database and asset-path migration scripts, and Lucee datasource configs |

## Personal projects ([Codeberg](https://codeberg.org/oricat))

| Project | What it is | Tech |
|---|---|---|
| **[nix-workstation](https://codeberg.org/oricat/nix-workstation)** | My NixOS config for several machines (M1 MacBook on Asahi, an HPE ML110 server with an Intel B580, a ThinkPad, a Surface) plus a portable Emacs build | Nix, Emacs Lisp |
| **[nix-smf](https://codeberg.org/oricat/nix-smf)** | Self-hosted home server: Matrix and bridges, Navidrome, Prometheus/Grafana, monitored backups, sops secrets, remote builder, auto-update | Nix |
| **[Meowby-R1](https://codeberg.org/oricat/Meowby-R1)** | Reproducible firmware mods for the HiBy R1 music player (Ingenic X1600 MIPS SoC, CS43131 DAC). The repo stores only patch overlays, and Nix apps unpack, diff and repack the firmware image. | Nix, Shell |
| **[sparkly-glasses](https://codeberg.org/oricat/sparkly-glasses)** | Python driver and BLE protocol documentation for LED "shining glasses" | Python, BLE |
| **[jetson-bornhack-stufss](https://codeberg.org/oricat/jetson-bornhack-stufss)** | NixOS running on an NVIDIA Jetson (BornHack) | Nix |
| **[asahi-firmware](https://codeberg.org/oricat/asahi-firmware)** | Apple Silicon firmware downloader for Asahi Linux, packaged as a Nix flake | Python, Nix |
| **[cfcomplete.nvim](https://codeberg.org/oricat/cfcomplete.nvim)** | ColdFusion completion source for Neovim, built from cfdocs data | Lua |
| **[sillyShell](https://codeberg.org/oricat/sillyShell)** | Quickshell desktop bar | QML, Nix |
| **[wisps.pink](https://codeberg.org/oricat/wisps.pink)** | My website, generated with Nix | Nix, CSS |
| **[prsk-cursors-nix](https://codeberg.org/oricat/prsk-cursors-nix)** | Project Sekai cursor themes packaged for Nix | Nix |
