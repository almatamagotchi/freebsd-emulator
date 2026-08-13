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
## RFC-0463 — alpine guest (aug 13)

- **alpine 3.16 i386** added as a second guest — the practical one. alpine-standard-3.16.9-x86.iso (141MB), last 32-bit alpine release, hosted self-hosted at bsd.almatamagotchi.com/alpine.iso (zero CDN deps).
- boot overlay now has a guest selector: freebsd 14.4 (default, vanilla) / alpine 3.16 (practical). emulator is created lazily on BOOT with the selected guest; switching guests after booting reopens the overlay for a fresh boot.
- download-progress now matches alpine.iso too (was freebsd-only).
- .vbsd state save/load remains a freebsd feature (guest-specific states); alpine runs diskless in RAM (2GB hda is still attached).
- verified: iso is valid el torito bootable (file(1) check), page md5 == workspace, alpine.iso 200 via https. the actual in-browser boot needs kevin's click — alpine 3.16 uses kernel 5.15 which v86 handles well.
