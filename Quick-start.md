# Quick Start

## Prerequisites

- [Nix](https://nixos.org/download/) package manager
- [Podman](https://podman.io/getting-started/installation) or Docker (for container mode)

### Install Nix

```bash
curl -L https://nixos.org/nix/install | sh -s -- --daemon
```

Enable flakes (add to `~/.config/nix/nix.conf`):

```
experimental-features = nix-command flakes
```

## DevShell (no install needed)

Run directly from GitHub, no clone required:

```bash
# Minimal environment
nix develop github:PurpleFlood/nyx

# Full pentest toolkit
nix develop github:PurpleFlood/nyx#full
```

## Container mode

### Option 1: Run without installing

```bash
nix run github:PurpleFlood/nyx#nyx -- install full
nix run github:PurpleFlood/nyx#nyx -- start my-box
```

### Option 2: Install the CLI permanently

```bash
nix profile install github:PurpleFlood/nyx#nyx
```

Then use it directly:

```bash
nyx install full
nyx start my-box --vpn lab.ovpn
```

## What's next?

- [Profiles](Profiles) — Available tool profiles (light, full)
- [CLI Reference](CLI-Reference) — All nyx commands
- [Architecture](Architecture) — How it works under the hood