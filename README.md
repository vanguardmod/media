# VanguardMod media

Screenshots and other media of [VanguardMod](https://github.com/vanguardmod/vanguard)
for the manual ([vanguardmod/docs](https://github.com/vanguardmod/docs)), the
website, the project READMEs (shown from here, never copied) and
announcements. This repo is the single source of truth for images;
the manual copies the files it needs into its own `images/` folder at build time
so the book stays buildable from one repo.

## Layout

| Folder | Contents |
|---|---|
| `hitboxes/` | Hitbox visualisation (stand / crouch / prone, head / body / legs), bullet traces |
| `fun-modes/` | Fun-mode features (throwing knives, double jump, weapon wars, …) |
| `menus/` | In-game menus (main menu, changelog, admin menu, …) |
| `progress/` | XP save, prestige and skill rating: the scoreboard's Skill Rating and Prestige views, English and German |
| `console/` | Console output (banner, `vg_status`, `wg_status`, …) |
| `banners/` | Rotating server banners (v0.16.0) in every position (top, popup, centre, chat, console), English and German |
| `config-builder/` | Config Builder GUI, English and German |
| `website/` | vanguardmod.com: every public page, account pages, error pages and the three admin panels; desktop (1280 px), full-page and phone (390 px) shots, EN + DE |
| `gifs/` | Short animated GIFs of all topics (Config Builder, website, …); topic = file-name prefix, own `INDEX.md` |
| `tools/` | Asset guide for model, texture and sound makers, plus our check scripts `md3check.py`, `tgacheck.py`, `wavcheck.py` (MIT); see below |

## Conventions

- File names: `<topic>-<detail>[-de].png`, lowercase, hyphens
  (e.g. `hitboxes-prone-side.png`, `config-builder-identity-de.png`).
  `-de` marks a German-UI variant; images without text have no suffix.
- GIFs: `gifs/<topic>-<detail>[-de].gif`, 3–8 s, max 800 px wide,
  < 1.5 MB, ≤128 colours, demo data only; each GIF has a still frame
  `<name>-still.png` next to it (used by the manual's PDF and as the
  poster image on the website).
- PNG, 1280x720 for in-game shots unless a crop is clearer.
- Every image has a line in the folder's `INDEX.md`: file, what it shows,
  mod version, map, relevant cvars, date — so a shot can be reproduced
  when the mod changes.
- No player names other than test bots / `VGTester`, no IP addresses,
  no GUIDs in any image.
  Exception for website shots: they are taken on a local copy of the site
  with an invented demo data set (made-up player/clan names,
  `@example.com` accounts, documentation IPs 203.0.113.x / 198.51.100.x,
  fake ban ids and GUID hashes) — never real accounts or real data; see
  `website/INDEX.md`.

## Making assets (models, textures, sounds)

New 3D models, textures and sounds for the mod (first job: the Venom
rotary gun) follow [`tools/ASSET-GUIDE.md`](tools/ASSET-GUIDE.md): which
tools to use (linked to their official pages, licence and platform noted),
what ET: Legacy expects from MD3, TGA and WAV files, the Venom checklist,
and the rules on origin and licence. The check scripts next to it test an
asset before it goes into the mod pk3.

**Deutsch:** Neue Modelle, Texturen und Sounds für die Mod (erster Auftrag:
die Rotationskanone Venom) richten sich nach
[`tools/ASSET-GUIDE.de.md`](tools/ASSET-GUIDE.de.md): welche Werkzeuge
(verlinkt auf die offiziellen Seiten, mit Lizenz und Plattform), was
ET: Legacy von MD3-, TGA- und WAV-Dateien erwartet, die Venom-Checkliste und
die Regeln zu Herkunft und Lizenz. Die Prüfskripte daneben testen ein Asset,
bevor es ins Mod-pk3 kommt.

This repository never contains third-party programs, add-ons or game
assets; the guide only links to the official sources.

## Contributing and changes

- What changed: [`CHANGELOG.md`](CHANGELOG.md).
- How to add or replace a screenshot: [`CONTRIBUTING.md`](CONTRIBUTING.md)
  (Deutsch: [`CONTRIBUTING.de.md`](CONTRIBUTING.de.md)); general rules for
  all VanguardMod repositories: the
  [organisation guide](https://github.com/vanguardmod/.github/blob/main/CONTRIBUTING.md).

## Project repositories

<!-- Keep this table identical in every public VanguardMod README
     (vanguard, docs, server-tools, media, pterodactyl, org profile);
     only public repositories, the website and the manual. -->

| Repo | What |
|---|---|
| [vanguardmod/vanguard](https://github.com/vanguardmod/vanguard) | The mod. GPL-3.0-or-later. Releases: <https://github.com/vanguardmod/vanguard/releases> |
| [vanguardmod/docs](https://github.com/vanguardmod/docs) | The manual, English and German (AsciiDoc → PDF/HTML). Releases: <https://github.com/vanguardmod/docs/releases> |
| [vanguardmod/server-tools](https://github.com/vanguardmod/server-tools) | Tools for server operators: the config builder (GUI + CLI for `server.cfg`), the updater `vanguard-update`, the stats-shipper (finished matches to vanguardmod.com) and the configuration of the official servers |
| [vanguardmod/pterodactyl](https://github.com/vanguardmod/pterodactyl) | Pterodactyl egg and Docker image (`ghcr.io/vanguardmod/gameserver`) for VanguardMod game servers. MIT |
| [vanguardmod/media](https://github.com/vanguardmod/media) | Screenshots and GIFs used by the manual, the website and these READMEs, plus the asset guide and check scripts for model, texture and sound makers (this repository). All rights reserved (check scripts: MIT) |
| [vanguardmod.com](https://vanguardmod.com) | Website. Downloads, online manual, public server list and WolfGuard ban list are being rolled out (the live site still shows "coming soon") |

## Copyright

Copyright © VanguardMod. All rights reserved.

The screenshots and media in this repository belong to the VanguardMod
project. They are **not** covered by the GPL of the mod or the manual.
VanguardMod's own manual ([vanguardmod/docs](https://github.com/vanguardmod/docs))
and website use them with the project's permission. Anyone else (press,
reviews, community sites) needs permission first; ask on the
[VanguardMod Discord](https://discord.gg/umnM8wVrth) or, once the site is
live, via the issue tracker on [vanguardmod.com](https://vanguardmod.com).

Exception: the scripts in [`tools/`](tools/) (`*.py`, including the tests)
are our own code under the MIT licence (header in each file). The asset
guide itself is part of the media and covered by the notice above.

Game content visible in the screenshots (maps, models, textures, fonts)
remains the property of its respective owners (id Software / Splash Damage,
ET: Legacy contributors); this notice claims no rights to it.
