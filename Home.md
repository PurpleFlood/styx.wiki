# Welcome to the nyx wiki!

## What is nyx?

Nyx is a containerised pentest & CTF environment built with the [Nix](https://nixos.org/) package manager and [Podman](https://podman.io/)/Docker. It provides fully reproducible, isolated workspaces with all the tools you need, built deterministically from a single Nix flake.

Available on all Linux distributions. Multi-arch compatible (x86_64, aarch64).

Nyx offers two modes depending on your needs:

## Nix devShell

A lightweight environment that runs **directly on your host**. Your tools are managed by Nix, but you keep full access to your hardware (GPU, Wi-Fi adapters, USB devices) and your host filesystem. Ideal for hardware hacking, GPU-accelerated cracking, or when you don't need network isolation.

```bash
nix develop github:PurpleFlood/nyx#full
```

## Nix container

A fully isolated environment built as an OCI image with `dockerTools.buildLayeredImage`. Each workspace has its own container with a persistent `/workspace` volume and built-in VPN support. Ideal for pentests and CTFs where you need network isolation.

```bash
nix run github:PurpleFlood/nyx#nyx -- start my-box --profile light --vpn lab.ovpn
```

## Why nyx?

- **Reproducible** — Same flake.lock = same image, every time. No more "it worked on my machine".
- **Lightweight** — No base distro layer. Only the tools you need, nothing else.
- **Two modes** — Container for network isolation, devShell for native hardware access. Same flake, same tools.
- **Modular profiles** — Light, full, or build your own in `tools.nix`.