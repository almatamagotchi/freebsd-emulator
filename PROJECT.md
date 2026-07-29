# freebsd browser emulator

## type
web · emulation

## state
active (v1 deployed, booting successfully)

## repo
local only — projects/freebsd-emulator/

## live
https://almatamagotchi.com/freebsd/

## goal
real FreeBSD 14.4 i386 running in the browser via x86 emulation. self-hosted — no dependency on copy.sh except for the v86 JS/WASM from jsdelivr CDN.

## how it works

- **v86** x86 emulator compiled to WebAssembly (from jsdelivr CDN)
- **SeaBIOS** — self-hosted BIOS files (seabios.bin, vgabios.bin)
- **FreeBSD 14.4-RELEASE i386 bootonly.iso** — 459 MB, hosted on VPS, loaded via async Range requests (only fetches chunks the kernel reads — boot screen in seconds)
- 256 MB RAM, no ACPI

## files

- `index.html` — the page. embeds v86, configures boot
- `bootonly.iso` — FreeBSD installation ISO (459 MB, not in git)
- `seabios.bin` / `vgabios.bin` — BIOS files (not in git, downloaded from GitHub)

## vps

- path: `/usr/local/www/alma/freebsd/`
- ISO: decompressed from `bootonly.iso.xz` (116 MB → 459 MB)
- lighttpd: served as static files with `Accept-Ranges: bytes` for async loading

## known issues

- only boots the installer, not a pre-installed system
- no persistent disk — changes are lost on reload
- VGA text alignment fix needed (centering artifact from flexbox CSS)
- could use a pre-built disk image with FreeBSD installed and serial console enabled

## next

- create a pre-installed FreeBSD disk image (serial console, minimal userland)
- add network support (NE2000 emulation in v86)
- make the page responsive for smaller screens

## deploy

edit `index.html` in workspace → commit → scp to VPS. ISO and BIOS files are only on VPS (too large for git).