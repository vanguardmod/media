# progress

XP save, prestige and skill rating (ETLegacy features that the VanguardMod
release builds carry since mod v0.15.0). Shot on the v0.15.0 release rig
(release/v0.15.0 CI build, Linux client, Xvfb 1280x720) with VGTester and
11 Omni-bots.

| File | Shows | Mod version | Map | Cvars | Date |
|---|---|---|---|---|---|
| progress-skill-rating.png | Scoreboard (TAB, switched with double-TAB to the "Skill Rating view"): column SR per player, each team's win probability in the header (percent after the team name) and the MAP BIAS of the side; Tags column because the dog tags are on | v0.15.0 release build (release/v0.15.0) | oasis | `g_skillRating 2`, `g_prestige 1`, `g_xpSaver 15`, `vg_fun 1`, `vg_fun_dogtags 1`; several finished maps so the bots have ratings; `cg_drawEnvAwareness 0`, console and notify lines cleared; checked (no console, chat/notify, cursor, debug overlay or non-bot name) | 2026-12-06 |
| progress-skill-rating-de.png | Same, German client (`cl_lang de`): "ACHSEN [29.7%]", "Konfiguration" (typo of the ETLegacy translation fixed in v0.15.0). The hint line at the bottom stays English (untranslated in ETLegacy) | v0.15.0 release build (release/v0.15.0 @ 4a46aa7) | oasis | as above, `cl_lang de` | 2026-12-06 |
| progress-prestige.png | Scoreboard "Prestige view" (double-TAB): column with the prestige icon; VGTester has 1 prestige point after collecting it in the intermission (`imcollectpr`) | v0.15.0 release build (release/v0.15.0) | oasis | as above | 2026-12-06 |
| progress-prestige-de.png | Same, German client | v0.15.0 release build (release/v0.15.0 @ 4a46aa7) | oasis | as above, `cl_lang de` | 2026-12-06 |
