# hitboxes

| File | Shows | Mod version | Map | Cvars | Date |
|---|---|---|---|---|---|
| hitboxes-standing-front.png | VanguardMod multi-region hitboxes on a standing player, front. Colours: head red, neck amber, chest yellow, gut orange, groin pink, shoulders/arms blue, knees green, lower legs cyan | v0.9.0-12-g44f5027 + PR #49 | oasis (devmap) | `vanguard_dev 1`, `cg_vanguardDevMultibox 1`, `cg_vanguardDevHitboxes 0`, `cg_vanguardDevAlpha 1`, `cg_thirdperson 2`, `cg_thirdPersonRange 70`, `cg_thirdPersonAngle 180`, `cg_draw2D 0`; `setviewpos 1000 2184 -479 0 180 0 0` | 2026-12-05 |
| hitboxes-standing-side.png | Same, right side | v0.9.0-12-g44f5027 + PR #49 | oasis (devmap) | as above, `cg_thirdPersonAngle 270` | 2026-12-05 |
| hitboxes-crouching-front.png | Multi-region hitboxes, crouching (`+movedown`), front | v0.9.0-12-g44f5027 + PR #49 | oasis (devmap) | as standing-front | 2026-12-05 |
| hitboxes-crouching-side.png | Crouching, right side | v0.9.0-12-g44f5027 + PR #49 | oasis (devmap) | as standing-front, `cg_thirdPersonAngle 270` | 2026-12-05 |
| hitboxes-prone-front.png | Prone (`+prone`), three-quarter front view | v0.9.0-12-g44f5027 + PR #49 | oasis (devmap) | as standing-front, `cg_thirdPersonRange 85`, `cg_thirdPersonAngle 200` | 2026-12-05 |
| hitboxes-prone-side.png | Prone, right side | v0.9.0-12-g44f5027 + PR #49 | oasis (devmap) | as standing-front, `cg_thirdPersonAngle 270` | 2026-12-05 |
| hitboxes-legacy-aabb-front.png | For comparison: the legacy ETL boxes (body box, head box) the server no longer uses for player hits | v0.9.0-12-g44f5027 + PR #49 | oasis (devmap) | as standing-front, `cg_vanguardDevMultibox 0`, `cg_vanguardDevHitboxes 1` | 2026-12-05 |
| hitboxes-bullet-traces.png | `cg_debugBullets` traces (three bursts at head, chest and legs height) ending in the regions of a standing bot | v0.9.0-12-g44f5027 + PR #49 | oasis (devmap) | `cg_debugBullets 1`, `cg_railTrailTime 15000`, `g_debugBullets 1`, `g_speed 0` (bot frozen at the Allied spawn); fired from `setviewpos 880 2184 -500 {0,6,14} 180 0 0`, then `cg_thirdperson 2`, `cg_thirdPersonRange 140`, `cg_thirdPersonAngle 300` | 2026-12-05 |
| hitboxes-bot-moving.png | Spectator follow of a running Omni-bot: the regions follow the animation | v0.9.0-12-g44f5027 + PR #49 | oasis (devmap) | `follow 1`, `cg_thirdperson 1`, `cg_thirdPersonRange 110`, `cg_thirdPersonAngle 30` | 2026-12-05 |
| hitboxes-model-helmet.png | Helmet on: axis bot just before the first head hit (still from `gifs/hitboxes-helmet-pop.gif`) | e66c00c (v0.10.0 release commit) | oasis (devmap) | `vanguard_hitbox_debug 1`; demo playback, `freecam` 9375 3445 -362 (pitch 5, yaw 35), `cg_draw2D 0` | 2026-12-05 |
| hitboxes-model-no-helmet.png | Helmet off: same bot right after the first head hit, the helmet lies on the ground | e66c00c (v0.10.0 release commit) | oasis (devmap) | as above | 2026-12-05 |
| hitboxes-hud-head-helmet.png | Victim HUD head icon with helmet (spectator follow of an unhit axis bot), HUD crop scaled 2x | e66c00c (v0.10.0 release commit) | oasis (devmap) | `follow 3` as spectator | 2026-12-05 |
| hitboxes-hud-head-no-helmet.png | Same HUD icon after the bot's first head hit (server: `VG_DIAG region=head helmet=popped(first head hit)`): the head is drawn without helmet | e66c00c (v0.10.0 release commit) | oasis (devmap) | `follow 3` right after the hit | 2026-12-05 |
