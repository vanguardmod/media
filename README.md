# VanguardMod media

Screenshots and other media of [VanguardMod](https://github.com/vanguardmod/vanguard)
for the manual ([vanguardmod/docs](https://github.com/vanguardmod/docs)), the
website and announcements. This repo is the single source of truth for images;
the manual copies the files it needs into its own `images/` folder at build time
so the book stays buildable from one repo.

## Layout

| Folder | Contents |
|---|---|
| `hitboxes/` | Hitbox visualisation (stand / crouch / prone, head / body / legs), bullet traces |
| `fun-modes/` | Fun-mode features (throwing knives, double jump, weapon wars, …) |
| `menus/` | In-game menus (main menu, changelog, admin menu, …) |
| `console/` | Console output (banner, `vg_status`, `wg_status`, …) |
| `config-builder/` | Config Builder GUI, English and German |
| `website/` | vanguardmod.com: every public page, account pages, error pages and the three admin panels; desktop (1280 px), full-page and phone (390 px) shots, EN + DE |
| `gifs/` | Short animated GIFs of all topics (Config Builder, website, …); topic = file-name prefix, own `INDEX.md` |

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
| [vanguardmod/server-tools](https://github.com/vanguardmod/server-tools) | Tools for server operators: the config builder (GUI + CLI for `server.cfg`) and the updater `vanguard-update` |
| [vanguardmod/pterodactyl](https://github.com/vanguardmod/pterodactyl) | Pterodactyl egg and Docker image (`ghcr.io/vanguardmod/gameserver`) for VanguardMod game servers (in preparation). MIT |
| [vanguardmod/media](https://github.com/vanguardmod/media) | Screenshots and GIFs used by the manual and the website (this repository). All rights reserved |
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

Game content visible in the screenshots (maps, models, textures, fonts)
remains the property of its respective owners (id Software / Splash Damage,
ET: Legacy contributors); this notice claims no rights to it.
