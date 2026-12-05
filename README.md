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
| `website/` | vanguardmod.com pages |

## Conventions

- File names: `<topic>-<detail>[-de].png`, lowercase, hyphens
  (e.g. `hitboxes-prone-side.png`, `config-builder-identity-de.png`).
  `-de` marks a German-UI variant; images without text have no suffix.
- PNG, 1280x720 for in-game shots unless a crop is clearer.
- Every image has a line in the folder's `INDEX.md`: file, what it shows,
  mod version, map, relevant cvars, date — so a shot can be reproduced
  when the mod changes.
- No player names other than test bots / `VGTester`, no IP addresses,
  no GUIDs in any image.

## Licence

TODO (owner): choose a licence for VanguardMod's own media. Game content
visible in screenshots (maps, models, textures) belongs to its respective
owners (id Software / Splash Damage, ET: Legacy contributors).
