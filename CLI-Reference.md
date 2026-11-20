# CLI Reference

## Image management

### `nyx install [light|full]`
Build and load an image. Default: light.

### `nyx uninstall [light|full]`
Remove an image and its associated containers.

### `nyx update [light|full]`
Rebuild an image from the latest flake revision. Skips if already up to date.

### `nyx images`
List installed nyx images with size and status.

## Workspace management

### `nyx start <name> [options]`
Start a workspace. Creates the container if it doesn't exist. Notifies if a new version is available.

| Option | Description |
|---|---|
| `--profile light\|full` | Tool profile (default: light) |
| `--vpn <file.ovpn>` | Connect VPN automatically |

### `nyx stop <name>`
Stop a running workspace.

### `nyx restart <name> [options]`
Recreate the container with the latest image. Preserves workspace data.

| Option | Description |
|---|---|
| `--profile light\|full` | Switch tool profile |

### `nyx list`
List all workspaces with their profile, status and VPN state.

### `nyx rm <name>`
Remove a workspace and its data.

## Examples

```bash
# Install full image
nyx install full

# Start a workspace with VPN
nyx start htb-box --vpn lab.ovpn

# Start with full profile
nyx start bounty --profile full

# Update all images
nyx update

# Switch a workspace to full profile
nyx restart htb-box --profile full

# List workspaces
nyx list

# Clean up
nyx stop htb-box
nyx rm htb-box
```