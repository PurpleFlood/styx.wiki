# Profiles

Nyx organises tools into groups by pentest phase. Profiles combine these groups.

## Light

Essentials for CTF, web hacking and basic box pwning. Fast to build, small image size.

**Included groups:** recon, web, exploit, post-exploit, network, crypto, wordlists, utilities

## Full

Complete pentest toolkit. Everything in light plus extra tools for each phase.

**Additional groups:** recon-extra, web-extra, exploit-extra, post-extra, network-extra, cloud, wireless, reverse, forensic, misc

## Hardware (planned)

Dedicated profile for hardware hacking, radio and physical assessments. Designed primarily for devShell use (native hardware access).

**Planned tools:** aircrack-ng, hashcat (GPU), gnuradio, rtl-sdr, proxmark3, binwalk, flashrom

## Tool list

See [`nix/tools.nix`](https://github.com/PurpleFlood/nyx/blob/main/nix/tools.nix) for the full list of tools in each group.