# HatebeakOS

**Fat parrots can't fly.**

Oi oi oi. A satirical live Linux distro riffing on Parrot OS, built by Josh
with his two Muses, Morgan la Fay and Merlin, as an experiment. Not upkept:
built once, uploaded, fork it and run with it. No release cadence, no support
burden, no upkeep promised.

## Live-first, no installer

There is no installer. This was our experiment — if you really want it as
your desktop, fork it and figure out installation yourself.

Boot **Live** and nothing is saved. Boot **Live + persistence** with a USB
partition labeled `persistence` and files/settings survive reboot.
Persistence is not encrypted: anyone with the stick can read what's on it.
Guard the stick.

## v4

- ISO: `hatebeakos-v4-amd64.hybrid.iso` (not in this repo — Drive / release asset)
- SHA-256: `0b6d6687d15ea9f72cb253e2ac43e8da8dffc24ef2fac2582d041629fa74c7a1`
- Hardware-tested Dec 31, 2026. Territory + theme, XFCE, no installer.

This repo holds the text source: live-build `config/` (package lists, hooks,
includes.chroot text files, bootloader config), including `squawk`,
`territory`, cheat sheet, README and motd. Binary assets (wallpaper, sprites,
login squawk, ISO) are excluded from the repo.

Live user: hatebeak / hatebeak (live session only).

## The bird

Veteran African grey. Never cute. No pirate jokes. `squawk` is the package
manager (apt underneath, `--raw` for plain apt). Tools: beakscan (nmap),
seedcracker (john), cagebreak (aircrack-ng), manybeaks (hydra),
mimic / regurgitate explain themselves. Real tool names always work.

Fan tribute nod to Signs of the Swarm in our own lettering — not affiliated,
no band music, logo, or album art included.
