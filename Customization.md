# Customization

## Clone the repo

```bash
git clone https://github.com/PurpleFlood/nyx.git
cd nyx
```

When inside the repo, nyx automatically uses the local flake instead of the remote one.

## Add a tool

Edit `nix/tools.nix` and add the package to the appropriate group:

```nix
groups = {
  web = with pkgs; [
    burpsuite
    caido-desktop   # ← add here
    sqlmap
  ];
};
```

Then rebuild:

```bash
nyx update full
```

## Create a custom profile

In `flake.nix`, add a new devShell and/or image output that picks only the groups you need. Use light and full as examples.

## Override a package

Nix overlays let you pin or patch any tool version. Add an overlay in `flake.nix`:

```nix
nixpkgs.overlays = [
  (final: prev: {
    sqlmap = prev.sqlmap.overrideAttrs (old: {
      version = "1.8";
      src = prev.fetchFromGitHub { /* ... */ };
    });
  })
];
```