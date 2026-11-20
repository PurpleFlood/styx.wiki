# Comparison

| | Nyx | Exegol | Kali VM | ParrotOS |
|---|---|---|---|---|
| **Type** | Nix flake | Docker wrapper | Virtual machine | Full distro |
| **Reproducible builds** | ✅ Deterministic (flake.lock) | ❌ Dockerfile + apt | ❌ | ❌ |
| **Image size** | Small (no base distro) | Large (Debian-based) | Very large | Full OS |
| **DevShell (native)** | ✅ | ❌ Container only | ❌ | N/A (is the host) |
| **Hardware access** | ✅ via devShell | Limited | USB passthrough | Native |
| **GPU (hashcat)** | ✅ via devShell | Limited | VT-x passthrough | Native |
| **Network isolation** | ✅ Container mode | ✅ | ✅ | ❌ |
| **Built-in VPN** | ✅ | ✅ | Manual | Manual |
| **Rollback** | ✅ git checkout flake.lock | ❌ | Snapshots | ❌ |
| **Custom profiles** | ✅ Edit tools.nix | Fork Dockerfiles | Manual install | Manual install |
| **Multi-arch** | ✅ x86_64 + aarch64 | x86_64 mainly | x86_64 + ARM | x86_64 + ARM |
| **Prerequisite** | Nix | Docker + Python | Hypervisor | Bare metal / VM |
| **Learning curve** | Low (usage) / Medium (customization) | Low | Low | Low |