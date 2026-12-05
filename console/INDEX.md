# console

| File | Shows | Mod version | Map | Cvars | Date |
|---|---|---|---|---|---|
| console-server-banner.png | Dedicated server start: VanguardMod banner (WolfGuard state, mode, build mode), terminal crop 1017x722 | v0.9.0-12-g44f5027 | oasis | `com_ansiColor 1`, no bots | 2026-12-05 |
| console-vg-status-top.png | `rcon vg_status`: start of the VG_FUN STATE block (page up) | v0.9.0-12-g44f5027 | oasis | `vg_fun 0` | 2026-12-05 |
| console-vg-status-bottom.png | `rcon vg_status`: end of the block with "Active features: (none)" | v0.9.0-12-g44f5027 | oasis | `vg_fun 0` | 2026-12-05 |
| console-wg-status.png | `/wg_status` (client command): WolfGuard status without an agent | v0.9.0-12-g44f5027 | oasis | `wg_bridge` empty | 2026-12-05 |
| console-vg-funinfo-cup.png | `/vg_funinfo` on a cup server | v0.9.0-12-g44f5027 | oasis | `vg_fun 0` | 2026-12-05 |
| console-vg-link-refused.png | `/vg_link ABCD-1234` refused: "Account linking is disabled on this server." | v0.9.0-12-g44f5027 | oasis | `vg_link_enable 0` | 2026-12-05 |
| console-vg-link-sent.png | `/vg_link ABCD-1234` accepted on a local test server ("Link request sent ...") | v0.9.0-12-g44f5027 | oasis | `vg_link_enable 1` | 2026-12-05 |
| console-fun-join-en.png | Client console: fun-mode join line, `/vg_funinfo` and `/vg_link` usage, English | v0.10.0 + i18n (vanguard#55) | oasis | `vg_fun 1`, double jump, shove 300, `cl_lang en` | 2026-12-05 |
| console-fun-join-de.png | The same lines in German ("Spaßmodus: Doppelsprung, Schubsen (300) ...") | v0.10.0 + i18n (vanguard#55) | oasis | `vg_fun 1`, `cl_lang de` | 2026-12-05 |
| console-fun-join-map-gravity.png | Join line when the map sets a fun value: `Fun mode: gravity 150 (map: gravity 150; details: /vg_funinfo)`, English | v0.11.1 release | oasis | `vg_fun 1`, sidecar `maps/oasis.vgfun` with `vg_fun_gravity 150`, `cl_lang en` | 2026-12-05 |
