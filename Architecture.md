# Architecture

## How it works

Nyx is built on a single [Nix flake](https://nixos.wiki/wiki/Flakes) that produces both devShell environments and OCI container images.

```
flake.nix
├── devShells (nix develop)
│   ├── default → minimal tools
│   ├── light   → CTF/web essentials
│   └── full    → complete pentest toolkit
│
└── packages
    ├── nyx          → CLI manager (bash)
    ├── docker-light → OCI image (light profile)
    └── docker-full  → OCI image (full profile)
```

Images are built with `dockerTools.buildLayeredImage` — no base distro, no Dockerfile, just the exact packages declared in `tools.nix`.

## DevShell vs Container

| | DevShell | Container |
|---|---|---|
| Isolation | None (runs on host) | Full (network, filesystem) |
| Hardware access | Native (GPU, USB, Wi-Fi) | Limited (needs passthrough) |
| VPN | Manual | Built-in (`--vpn`) |
| Persistence | Host filesystem | `/workspace` volume |
| Use case | Hardware hacking, GPU cracking, quick tooling | Pentests, CTFs, network isolation |

Both modes share the same tool definitions from `tools.nix`.

## Project structure

| File | Role |
|---|---|
| `flake.nix` | Entry point: devShells, packages, images |
| `nix/tools.nix` | Tool definitions by pentest phase (groups & extraGroups) |
| `nix/docker.nix` | Container image builder (layered OCI image) |
| `nix/shell-hook.nix` | DevShell entry point (banner, aliases, functions) |
| `nix/nyx.nix` | Packages the nyx CLI script |
| `nix/arsenal.nix` | Re-exports arsenal from nixpkgs |
| `nix/netns.nix` | VPN in network namespace (devShell mode) |
| `scripts/nyx.sh` | Main CLI script |
| `scripts/nyx-entrypoint.sh` | Container