# gifs

Short animated GIFs (3–8 s, max 800 px wide, < 1.5 MB) for the manual,
the website and community posts. One flat folder for all topics; the
topic is the file-name prefix (`config-builder-`, `website-`,
`hitboxes-`, `fun-modes-`, `menus-`, `console-`), so
`<topic>-<detail>[-de].gif`. `-de` = German UI; a GIF that shows both
languages has no suffix. Only demo data (no real IPs, names or
passwords; placeholders like `changeme`).

The manual's PDF cannot animate: it uses a still frame of each GIF.
The still lies next to its GIF here as `<name>-still.png` (also used as
the website poster image); the docs repository keeps a copy in its
`images/` folder.

How the config-builder GIFs are made (reproducible): the release binary
runs on its own Xvfb display (1280x1000), window 1100x820 (admin page:
1100x880, left pane widened, cropped to 780x800), driven by `xdotool`;
each scripted step is captured with `xwd` and gets its own frame time,
a mouse cursor is drawn in (xwd does not capture it). Fresh settings
dir for every run; the working folder is shown as
`/srv/etlegacy/vanguard`. Frames are scaled to 800 px (LANCZOS) and
share one ≤128-colour palette. Start with `--lang en` or `--lang de`.

| File | Shows | Tool / version | Date | How reproduced |
|---|---|---|---|---|
| config-builder-profile-validation.gif | Click "Cup / Tournament" → preview fills; Network & Netcode → untick `g_antilag` → validation warning (sv_fps 40 without antilag), preview gains `seta g_antilag "0"` | Config Builder v0.7.0 (linux-x64) | 2026-12-05 | `--lang en`, fresh settings, defaults |
| config-builder-profile-validation-de.gif | Same, German UI | Config Builder v0.7.0 | 2026-12-05 | `--lang de` |
| config-builder-language-switch.gif | Menu "Language / Sprache" → Deutsch: the whole UI switches live, no restart | Config Builder v0.7.0 | 2026-12-05 | `--lang en`, Cup profile applied first |
| config-builder-admin-levels.gif | Admin levels file page: level 1 gets kick, mute, warn (letters update); Add → new level renumbered to 3 → red error "level number is used twice" | Config Builder v0.7.0 | 2026-12-05 | `--lang en`, default levels |
| config-builder-admin-levels-de.gif | Same, German UI | Config Builder v0.7.0 | 2026-12-05 | `--lang de` |
| config-builder-export.gif | Public Server profile → Export… → Save: server.cfg and vg_adminlevels.cfg written side by side, confirmation box | Config Builder v0.7.0 | 2026-12-05 | `--lang en`, "Also write it next to server.cfg" on (default) |
| config-builder-export-de.gif | Same, German UI | Config Builder v0.7.0 | 2026-12-05 | `--lang de` |
| website-downloads-scroll.gif | staging.vanguardmod.com/en/downloads scrolled from the top to the config-builder downloads | website staging (public page) | 2026-12-05 | headless Firefox, 1280 px wide full-page shot, scroll simulated by cropping (header is not sticky) |
| website-downloads-scroll-de.gif | Same, /de/downloads | website staging | 2026-12-05 | as above |
| website-docs-language-switch.gif | /en/docs → click "DE" in the header → /de/docs (Handbuch) | website staging | 2026-12-05 | headless Firefox, two 1280x800 shots, cursor drawn in |
| fun-modes-low-gravity.gif | Low gravity (`vg_fun_lowgrav 0.3`): two standing jumps float up and drift down slowly | VanguardMod main e66c00c (v0.10.0 release commit), oasis, rig B (Xvfb llvmpipe 1280x720) | 2026-12-05 | `vg_fun 1`, `vg_fun_lowgrav 0.3`; client demo recorded at `setviewpos 728 2184 -479 90`, played back from a fixed `freecam` (715 2390 -390, pitch 2, yaw 272) at timescale 0.5, xwd frames 10 fps, 128-colour shared palette |
| fun-modes-double-jump.gif | Double jump (`vg_fun_doublejump 1`): jump, then a second jump in mid-air, three times | VanguardMod main e66c00c (v0.10.0 release commit), oasis, rig B (Xvfb llvmpipe 1280x720) | 2026-12-05 | as low gravity, `vg_fun_lowgrav 1`, same spot and camera |
| fun-modes-throwing-knives.gif | Throwing knives (`vg_fun_throwknives 1`): three knives fly in an arc and stick in the sand | VanguardMod main e66c00c (v0.10.0 release commit), oasis, rig B (Xvfb llvmpipe 1280x720) | 2026-12-05 | `vg_throwknife` x3 from the low-gravity spot; freecam 790 2720 -500 (pitch 6, yaw 250); cropped to 800x450 |
| fun-modes-drag-bodies.gif | Medic drags a wounded team mate (`vg_fun_dragbodies 1`): hold +activate on the body and walk backwards | VanguardMod main e66c00c (v0.10.0 release commit), oasis, rig B (Xvfb llvmpipe 1280x720) | 2026-12-05 | re-recorded 2026-12-05 (the first cut ended on main-menu frames): allied bot frozen (`rcon freeze`), put into the wounded state (`rcon die`), VGTester (medic) holds +activate and walks back; demo replayed from a closer `freecam` 4790 7020 -445 (pitch 18, yaw 195), capture stops before the demo end, 1 s hold |
| fun-modes-goomba-stomp.gif | Goomba stomp (`vg_fun_goomba 1`): landing on an enemy's head kills him (MOD_CRUSH) | VanguardMod main e66c00c (v0.10.0 release commit), oasis, rig B (Xvfb llvmpipe 1280x720) | 2026-12-05 | `vg_fun_goomba_damage 3`; VGTester dropped 220 units onto an axis bot (server log `VG_Goomba speed=553 damage=165`); freecam beside the bot, cropped to 800x450, 1 s hold on the last frame |
| fun-modes-shove.gif | Shove (`vg_fun_shove 1`): +activate on an enemy's back pushes him through a doorway | VanguardMod main e66c00c (v0.10.0 release commit), oasis, rig B (Xvfb llvmpipe 1280x720) | 2026-12-05 | re-cut 2026-12-05 (the first cut showed the admin centre-print "is unfrozen"): `vg_fun_shove_strength 2000` (maximum, so the push is easy to see); axis bot unfrozen 55 units in front of VGTester, then +activate; first-person demo playback cropped to the doorway (800x450, no HUD), 1 s hold |
| hitboxes-helmet-pop.gif | Helmet: the first head hit knocks the helmet off (it flies and lands on the ground); the next shot (shoulder) shows the bareheaded bot | VanguardMod main e66c00c (v0.10.0 release commit), oasis, rig B (Xvfb llvmpipe 1280x720) | 2026-12-05 | `vanguard_hitbox_debug 1`; axis bot frozen with `g_speed 0`, VGTester (pistol) 100 units behind it at head height; `rcon unfreeze` + two shots 0.8 s apart; server: `VG_DIAG region=head mult=2.00 helmet=popped(first head hit)`, then `region=shoulder_l`; demo replayed from `freecam` 9375 3445 -362 (pitch 5, yaw 35), cropped to 800x450, 1.2 s hold. |
| fun-modes-weapon-war-panzer.gif | Weapon war (`vg_fun_weaponwar panzer`): everyone spawns with the Panzerfaust; one rocket into the temple pillars | VanguardMod main e66c00c (v0.10.0 release commit), oasis, rig B (Xvfb llvmpipe 1280x720) | 2026-12-05 | `vg_fun_weaponwar panzer`, `vg_fun_weaponwar_ammo_regen 10`; VGTester at `setviewpos 728 2184 -479` (yaw 10) fires once; demo replayed from `freecam` 600 2120 -430 (pitch 6, yaw 15), cropped, 720 px, 96 colours, 1.4 s hold |
| hitboxes-moving-compare.gif | A running bot with both dev overlays: the stock ETL boxes (yellow body box, red head box) stay rigid, the VanguardMod multi-region hitboxes (coloured spheres/capsules) follow the limbs | VanguardMod main e66c00c (v0.10.0 release commit), oasis, rig B (Xvfb llvmpipe 1280x720) | 2026-12-05 | `vanguard_dev 1` (test server only), client `cg_vanguardDevHitboxes 1`, `cg_vanguardDevMultibox 1`, `cg_vanguardDevAlpha 1`; spectator follow of an Omni-bot recorded as a demo, replayed from a static `freecam` 9480 4120 -410 (pitch 6, yaw 90) at timescale 0.5, 8 fps; palette keeps 16 fixed overlay colours |
| website-language-switch.gif | /en/bans → click "DE" in the header → /de/bans (Bannliste) | website staging 138076b, local demo data | 2026-12-05 | headless Firefox (Marionette) on the local demo site, real interaction captured frame by frame, 1280x800 scaled to 800 px, cursor drawn in |
| website-mobile-menu.gif | Phone (390 px): tap "MENU" → the topbar menu opens (pages, sign in, register) | website staging 138076b, local demo data | 2026-12-05 | 390 px iframe at 2x, scaled to 390x844, cursor drawn in |
| website-mobile-menu-de.gif | Same, /de ("MENÜ") | website staging 138076b, local demo data | 2026-12-05 | as above |
| website-features-scroll.gif | /en/features scrolled to the hitbox section; the page GIFs start playing once visible | website staging 138076b, local demo data | 2026-12-05 | real scroll in steps, page GIFs captured while playing, 96 colours |
| website-features-scroll-de.gif | Same, /de/features | website staging 138076b, local demo data | 2026-12-05 | as above |
| website-appeal-flow.gif | Signed in: ban detail /en/bans/WG-T9WK-0W99 → "Appeal this ban" → appeal form with the ban id pre-filled → statement typed | website staging 138076b, local demo data | 2026-12-05 | headless Firefox (Marionette) on the local demo site, real interaction captured frame by frame, 1280x800 scaled to 800 px, cursor drawn in |
| website-appeal-flow-de.gif | Same, German ("Einspruch einlegen") | website staging 138076b, local demo data | 2026-12-05 | as above |
| website-account-link-code.gif | /en/account → Linked player → "Get a link code" → the `/vg_link XXXX-XXXX` code box (demo code, expired) | website staging 138076b, local demo data | 2026-12-05 | headless Firefox (Marionette) on the local demo site, real interaction captured frame by frame, 1280x800 scaled to 800 px, cursor drawn in; still = code box |
| website-account-link-code-de.gif | Same, German ("Verknüpfungscode anfordern") | website staging 138076b, local demo data | 2026-12-05 | as above |
| website-server-admin-api-key.gif | /server-admin server edit → API keys → "Create key" → label + abilities → Submit → show-once modal with the new key (local throwaway key) | website staging 138076b, local demo data | 2026-12-05 | headless Firefox (Marionette) on the local demo site, real interaction captured frame by frame, 1280x800 scaled to 800 px, cursor drawn in; EN only (panel has no DE) |
| website-admin-ban-search.gif | /admin/bans → table search "WG-WT5C" → one matching ban | website staging 138076b, local demo data | 2026-12-05 | headless Firefox (Marionette) on the local demo site, real interaction captured frame by frame, 1280x800 scaled to 800 px, cursor drawn in; EN only |
| website-docs-search.gif | /en/docs → type "vg_fun" in the manual search → live results | website staging 138076b, local demo data | 2026-12-05 | headless Firefox (Marionette) on the local demo site, real interaction captured frame by frame, 1280x800 scaled to 800 px, cursor drawn in |
| website-docs-search-de.gif | Same, /de/docs (German manual edition) | website staging 138076b, local demo data | 2026-12-05 | as above |
| fun-modes-kill-announcements.gif | Kill announcements (`vg_fun_sprees 63`, centre print): first blood, killing spree (2 kills), triple kill by one bot | VanguardMod main 8a33fbd (PR #68, v0.13.0 fun group C) + fun group B branch (all off), oasis, rig D (Xvfb llvmpipe 1280x720) | 2026-12-05 | `vg_fun_sprees_step 2`, `vg_fun_sprees_print 1`; after `map_restart` three kills by one Omni-bot simulated with the sv_cheats test tool `vg_funtest hurt`; static rig player view, cropped to the centre-print band (640x240), 8 fps, 64 colours |
| fun-modes-killer-info.gif | Killer info on death (`vg_fun_killerhp 3`): "Killed by [BOT]Bullseye (110 HP, 125 m)" | VanguardMod main 8a33fbd (PR #68, v0.13.0 fun group C) + fun group B branch (all off), oasis, rig D (Xvfb llvmpipe 1280x720) | 2026-12-05 | rig player killed by an Omni-bot with `vg_funtest hurt`; death cam, cropped to the centre-print band (640x120), 6 fps, 64 colours |
| fun-modes-crazy-gravity.gif | Crazy gravity (`vg_fun_crazygravity 1`): the announced value jumps from 1000 to 200 while the player hops | VanguardMod main 8a33fbd (PR #68, v0.13.0 fun group C) + fun group B branch (all off), oasis, rig D (Xvfb llvmpipe 1280x720) | 2026-12-05 | `vg_fun_crazygravity_min 200`, `_max 1200`, `_interval 6`, `_warn 3`; `+moveup` held, cropped 640x320 around the crosshair and centre print, 8 fps, 64 colours |
