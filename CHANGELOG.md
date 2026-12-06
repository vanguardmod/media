# Changelog

All notable changes to the **VanguardMod media** repository are
documented here.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/).
This repository has no releases; entries are grouped by date. Every
change (new, replaced or removed images, convention changes) adds a
line under `[Unreleased]`; when a batch is done, the section is renamed
to the date.

## [Unreleased]

### Changed

- `fun-modes/fun-modes-trip-mine.png`, `fun-modes-trip-mine-hud{,-de}.png`, `gifs/fun-modes-trip-mine-switch{,-de}.gif` (+ stills): re-shot with the trip mine alignment fix (vanguard#120, planned mod v0.16.0): the mine now stands flush on the wall with its fuse pointing out and the wire leaving from the fuse (the old shots showed it lying sideways, half inside the wall). Same recipes; EN + DE; every frame checked (no console, chat/notify, cursor or non-bot name). The kill feed and limbo shots show no placed mine and stay.
- `menus/menus-esc-main{,-de}.png`, `menus-esc-player{,-de}.png`: re-shot with the published mod v0.15.0, so the version label under the logo reads v0.15.0 (it showed v0.14.0 / v0.13.1); `menus-esc-options-controls{,-de}.png`: re-shot with the fourth button VANGUARDMOD of the Controls page (the v0.12.0 shot had three). Every frame checked (no console, chat, cursor, HUD or player names).
- `README.md`: the shared project table names the stats-shipper and the official server configs under server-tools and this repo's asset guide; the intro says the project READMEs show images straight from here (the mod README and the org profile have a screenshot section since this sweep).

### Added

- `fun-modes/fun-modes-trip-mine-limbo{,-de}.png`, `fun-modes-trip-mine-hud{,-de}.png`, `gifs/fun-modes-trip-mine-switch{,-de}.gif` (+ stills): the trip mine for engineers only (planned mod v0.16.0, vanguard#118): the "+ TRIP MINE" / "+ STOLPERDRAHT-MINE" tag on the engineer's limbo weapon card, the trip mine in the HUD with its new count, and key 7 switching landmine -> trip mine, placing it, the wire arming and a bot tripping it; EN + DE, oasis, VGTester and Omni-bots, every frame checked (no console, chat/notify, cursor, env-awareness marker or non-bot name). Recipes in `fun-modes/INDEX.md` and `gifs/INDEX.md`.
- `fun-modes/fun-modes-hns-{hide,blind,radar-ping,round-end}{,-de}.png` and `gifs/fun-modes-hns-release{,-de}.gif` (+ stills): the new fun mode Hide 'n Seek (planned mod v0.16.0): hider's countdown, seeker's blindfold, radar ping after a taunt, round-end banner, and the moment the blindfold lifts; EN + DE, oasis, VGTester and Omni-bots, every frame checked (no console, chat/notify, cursor or non-bot name).
- `banners/banners-positions{-en,-de}.png`, `banners-console{-en,-de}.png` (new folder `banners/`, own `INDEX.md`): the rotating server banners of mod v0.16.0 in all five positions (top, popup, centre, chat at once; console) with the official fun-server banner file, EN + DE (German `text_de` picked by `cl_lang de`); real client, every image checked (no cursor, debug marker or non-bot name; console only in the console shots).
- `menus/menus-adminbanners-{en,de}.png`, `menus-adminlevels-{en,de}.png`: the new BANNERS and LEVELS pages of the admin menu (v0.16.0 candidate), genuine keyboard/relative-mouse run, cropped to the menu window; checked.
- `README.md`: `banners/` in the layout table.
- `progress/progress-skill-rating{,-de}.png`, `progress-prestige{,-de}.png` (new folder `progress/`, own `INDEX.md`): the scoreboard's Skill Rating view (SR column, win probability, map bias) and Prestige view for mod v0.15.0, whose release builds now carry XP save, prestige and skill rating; EN + DE, v0.15.0 release build, VGTester and Omni-bots, every image checked (no console, chat/notify, cursor, environment-awareness marker or non-bot name).
- `fun-modes/fun-modes-trip-mine-killfeed{,-de}.png`: a trip mine kill in the kill feed with the trip mine icon (mod v0.15.0), EN + DE, checked.
- `README.md`: `progress/` in the layout table.
- `fun-modes/fun-modes-trip-mine.png`: the fun-mode trip mine (vanguard#105, planned v0.15.0), armed on a wall with its wire, Axis (red rope) and Allied (blue rope) side by side; real client, no HUD/crosshair, checked. Recipe in `fun-modes/INDEX.md`.
- `menus/menus-controls-vanguardmod-{en,de}.png`, `menus-controls-vanguardmod-button-{en,de}.png`: the new key bindings page Options → Controls → VANGUARDMOD (mod v0.15.0 candidate, vanguard#99) with the manual's suggested keys bound, and the Controls menu with its new fourth button; real client, keyboard path only, cropped to the menu window; every image checked (no console, chat, cursor or non-bot name; only faint bot names behind the window).
- `fun-modes/fun-modes-dogtag-{scoreboard,stats,award}{,-de}.png`: dog tags in the ET player stats (vanguard#101, planned v0.15.0): scoreboard column Tags/Marken, +stats row Dog tags/Hundemarken, intermission award Soul Collector/Seelensammler; EN + DE, rig with Omni-bots and VGTester, every image checked (no console, chat/notify, cursor or non-bot name). Recipe in `fun-modes/INDEX.md`.
- `tools/ASSET-GUIDE.md` and `tools/ASSET-GUIDE.de.md`: guide for asset makers (EN + DE). Tools with licence, platform and status, linked only to their official pages (Blender and the RtCW:ET model tools add-on - built for Blender 2.80, no 4.x support - Maverick Model 3D, Q3 Model Tool, MD3View, Castle Model Viewer, Audacity, GIMP, Krita, NetRadiant-custom; no browser MD3 viewer found); what ET: Legacy expects (MD3 tags `tag_weapon`/`tag_barrel`/`tag_flash`/`tag_brass`, scale and units, polygon and texture budgets, TGA and WAV rules, shaders, pk3 paths), the Venom checklist matching asset wishlist §3.3, and the rules on origin and licence (no assets from RTCW, NoQuarter, Jaymod, ETPro or other games/mods).
- `tools/md3check.py`, `tools/tgacheck.py`, `tools/wavcheck.py` (MIT, Python 3.9+ standard library): inspect and check MD3 models (frames, tags, surfaces, triangle/vertex counts, shaders, bounds; `--require-tags`, `--venom` per file or for a whole folder/pk3), TGA textures (size, power of two, bit depth, alpha, RLE) and WAV sounds (PCM format, mono, rate, length, loop seam) against the ET: Legacy loaders and the Venom rules. Files can be read straight from a pk3 (`archive.pk3:path`). Tests in `tools/tests/` build synthetic files only; no game data is committed.
- `.github/workflows/tools.yml`: runs the tool tests on Linux and Windows with Python 3.9 and 3.13 when `tools/` changes.
- `README.md`: `tools/` folder, "Making assets" section (EN + DE) and the MIT exception for the scripts in the copyright notice.
- `.gitignore`: Python byte code, plus game asset formats (`*.pk3`, `*.md3`, `*.tga`, `*.wav`, …) as a safety net so no stock or third-party file is ever committed here.
- `config-builder/config-builder-admin-greeting{,-de}.png`: admin levels editor of Config Builder v0.10.2 with the greeting drawn in ET colours (Go GUI, Xvfb, EN and DE); checked: no cursor, caret, stray window or debug output.
- `gifs/fun-modes-weapon-war-{grenade,riflenade,flamethrower,poison,smoke,binoculars,pliers,mortar,smg,mg,pistol}.gif`, `fun-modes-missile-cam.gif`, `fun-modes-killer-cam.gif` (+ stills): the new v0.14.0 weapon wars, the rocket/mortar camera and the killer camera (vanguard#92), recorded on rig W with Omni-bots and VGTester; every frame checked (no menu, console, cursor, RECORD marker or non-bot name). Recipes in `gifs/INDEX.md`.
- `fun-modes/fun-modes-rocket-cam.png`, `fun-modes-mortar-cam.png`, `fun-modes-killer-cam.png`: stills of the three cameras.
- `menus/menus-adminfun-war-en.png`, `menus-adminfun-war-de.png`: the FUN panel with the WEAPON WAR and INSANITY rows (v0.14.0), EN and DE.
- `README.md`: "Project repositories" table shared by all public VanguardMod READMEs (mod, manual, server-tools, pterodactyl, media, website).
- `config-builder/config-builder-search{,-de}.png`, `-search-jump{,-de}.png`, `-admin-levels{,-de}.png`, `-validation{,-de}.png`: the Go config builder v0.10.0 (light theme, EN + DE): the always-visible search with the `tyranny` hits, the jump to `vg_fun_tyranny` with the yellow name flash and the greyed "needs vg_fun=1" rows, the admin levels page (Moderator), and the cup profile with `g_antilag` off and its validation warning. Taken on Xvfb from a build of server-tools `main` at 0.10.0; every shot checked (version 0.10.0 in the preview header, no cursor, menus, dialogs, console or stray windows). Recipe in `config-builder/INDEX.md`.
- `menus/menus-adminbots-en.png`, `menus-adminbots-de.png`: the new BOTS panel of the admin menu (mod v0.14.0, Omni-bot control: status, add/kick bots, min/max bots, difficulty, team modes), taken on the rig with Omni-bots and VGTester, keyboard path only, HUD hidden; every frame checked (no console, chat, popups or cursor).
- `fun-modes/fun-modes-clip-model.png`: VanguardMod's own magazine models for `/vg_drop clip` (by wahke), Axis and Allied clip lying in the world, two real in-game shots side by side (960x540).
- `gifs/fun-modes-clip-pickup.gif` (+ still): an Axis player ([BOT]Hans, second test client) drops a clip, VGTester walks over it and picks it up ("Picked up an Ammo Pack"); no bots on the server, every frame checked (no menu, console, chat/notify, cursor or non-bot name).
- `gifs/fun-modes-infinite-ammo.gif` (+ still) re-cut: the ammo-counter inset moved from the bottom right to the bottom left, because the features page's play/pause button sits on the bottom-right corner of every GIF card and hid the counter. Same recording, size and length.
- `gifs/fun-modes-infinite-ammo.gif`, `fun-modes-damage-xp.gif`, `fun-modes-shootable.gif` (+ stills): the last three v0.13.0 fun cards of the features page that had no media (infinite ammo, XP for damage, shootable projectiles), recorded with the v0.13.0 release on rig F (Omni-bots, VGTester); every frame checked (no menu, console, chat, RECORD marker, cursor or non-bot name). Recipes in `gifs/INDEX.md`.

### Changed

- `menus/menus-credits-{en,de}.png` re-shot for the v0.15.0 credits layout (vanguard#103): the v0.14.0 release check found ARTWORK / GRAFIK squeezed against BUILT ON. Now taken through the real path (main menu, hotkey D, keyboard only) instead of `show_menu` over the in-game ESC menu, so no side panel and no version label are in the picture. Every image checked (no console, chat, cursor, debug output or player name).
- `menus/menus-esc-main{,-de}.png` re-shot with the released mod v0.14.0 (version label v0.14.0 instead of v0.13.1); `menus/menus-credits-{en,de}.png` re-shot with v0.14.0 so they show the new ARTWORK / GRAFIK block (own dog tag and clip models, poison vignette by wahke). Every image checked (no console, chat, cursor or debug output).
- `README.md`: the pterodactyl row of the Project repositories table no longer says "in preparation" (egg released).
- `gifs/fun-modes-dog-tags.gif` (+ still): re-recorded with the v0.14.0 release branch and wahke's brightened allied dog tag (vanguard#95): an Allied and two Axis tags spin and bob on sand, VGTester collects the Allied one. HUD, popups and crosshair off (`cg_draw2D 0`), so the old "Kill confirmed" popup and XP line are gone; palette weighted on the tags so the team colours (light grey-green / blue badge, grey / red badge) survive the GIF. Every frame checked (no menu, console, chat, notify text, cursor or name). Recipe in `gifs/INDEX.md`.
- `gifs/fun-modes-killer-cam.gif` (+ still) and `fun-modes/fun-modes-killer-cam.png`: re-shot without kill feed, respawn text or HUD (`cg_draw2D 0`): VGTester is shot in the Axis spawn and the view follows the Axis bot that killed him for 4 s, then returns to the body; 25 frames at 200 ms (was 4 frames at 1 s with the banner, "Killed by" and the respawn lines). Every frame checked.
- `menus/menus-adminfun-war-en.png`, `menus-adminfun-war-de.png`: re-shot with the VENOM buttons (WEAPON WAR row: 17 modes + OFF; INSANITY row: 13 switches), same names and size (912x672), so the manual and README links stay valid.

- `config-builder/config-builder-identity{,-de}.png`: re-shot with Config Builder v0.10.2 (Go GUI) showing the new ET colour-code preview under sv_hostname, g_motd and the MOTD lines (was v0.5.0, Python GUI).
- `fun-modes/fun-modes-dog-tag-model.png`: re-shot with wahke's brightened allied dog tag texture (lighter, greyer olive plates for visibility in shadow, vanguard#95). Same size (960x540), Axis left, Allies right, sunlit floor on oasis (rig T), tag frames picked from a 0.05 s burst; checked (no HUD, crosshair, menu or name).
- `README.md`: permission requests go to the VanguardMod Discord until the website (and its issue tracker) is live; vanguardmod.com still shows "coming soon".
- `config-builder/config-builder-identity{,-de}.png` re-shot with the Go config builder v0.10.0 (start page with the cup profile, search field above the tab list); same file names, now 1320x860. The v0.7.0 config-builder GIFs in `gifs/` stay as a record of the former Python UI; the manual no longer uses them.
- `menus/menus-admin-en.png`, `menus-admin-de.png` re-shot for mod v0.14.0: the admin menu now has the BOTS ... button (MATCH column, hotkey B) and the MAP LIST moved down one row.
- `gifs/fun-modes-poison.gif` (+ still): re-recorded for the new poison vignette (vanguard feat/poison-vignette, artwork "Poison vignette: wahke"): the victim's view with the green screen edge fading in, pulsing under the red tick flashes and fading out when the poison wears off; full frame, HUD on, bots only (rig P); every frame checked (no menu, console, cursor, RECORD marker or non-bot name). Recipe in `gifs/INDEX.md`.
- `fun-modes/fun-modes-dog-tag-model.png`: re-shot with VanguardMod's own dog tag models (by wahke) instead of the stock mine marker: Axis and Allied tag side by side, upright, hovering (now 960x540).
- `gifs/fun-modes-dog-tags.gif` (+ still): re-recorded with the own dog tag model (hovering, spinning, bobbing) and the collect popup; now 640x360 like the other fun GIFs. Bots kicked after the kill, so no kill feed or chat; every frame checked.
- `gifs/fun-modes-drop-items.gif` (+ still): re-recorded; the dropped clip now shows the own Thompson-style magazine model instead of the field ops ammo pack. No bots on the server, every frame checked.

- `menus/menus-esc-main{,-de}.png`, `menus/menus-admin-{en,de}.png`, `menus/menus-admin-l1-{en,de}.png`: re-shot with the mod v0.13.1 release build (same filenames and sizes). The ESC menu shows the complete logo with the full "VANGUARDMOD" ribbon, no grey line above ADMIN, and an underlined A. The admin menus' LAST RESULTS strip wraps long answers instead of cutting them off. Keyboard and relative mouse moves only, cursor parked off screen, bots and VGTester only; every shot checked.

- `menus/menus-admin-{en,de}.png`, `menus/menus-adminfun{,-l3}-{en,de}.png`: genuine re-shoot with the v0.13.0 release build (same filenames and size 912x673): HUD off and the view on the sky, so no chat line, kill feed or name shows through the menu window; keyboard and relative mouse moves only, bots only, every frame checked.

- `fun-modes/fun-modes-dog-tag-model.png`: re-shot with the v0.13.0 QA fix (vanguard#82); the dog tag now stands upright instead of lying flat. Same filename and size (616x346).

### Added

- `menus/menus-esc-player{,-de}.png`: the ESC menu of a player without an admin level (no ADMIN row; logo and version label right under EXIT), mod v0.13.1 release build.
- `website/`: German (`-de`) shots of the `/admin`, `/server-admin` and `/clan-admin` panels, the show-once API-key and invite-link modals, and the sign-in, registration, password-reset and 2FA pages (37 new PNGs), plus `website-admin-tracker-issues-full.png`. Since website staging 665c51b these follow the visitor's language.
- `gifs/fun-modes-dog-tags.gif`, `-poison`, `-hurt-speed`, `-fear`, `-instant-spawn`, `-no-charge` (+ stills): the v0.13.0 fun features that had no media yet (dog tags, poison syringes, wounded players slower, fear, instant spawn, no charge cost), rig C, Omni-bots and VGTester only; every frame checked (no menu, console, debug text, cursor or real player name). Recipes in `gifs/INDEX.md`.
- `fun-modes/fun-modes-dog-tag-model.png`: the dog tag (stock mine marker) lying in the world, the first visual check of the tag model.
- `menus/menus-adminfun{,-l3}-{en,de}.png`: the v0.13.0 FUN panel of the admin menu (vanguard#76): all buttons live with "All players", and a level with only `pip pop` (others greyed, `all` off).
- `gifs/fun-modes-drop-items.gif`, `-pick-any-weapon`, `-pack-throw`, `-adrenaline-share`, `-class-takeover`, `-uniform-steal-alive` (+ stills): fun-mode group A "items & classes" of mod v0.13.0, rig C, bots only (test client named [BOT]Hans); every frame checked (no menu, console, debug lines, cursor or real player name).
- `menus/`: full v0.12.0 sweep from the release build, English and German (`-de`): main menu pages (PLAY with local source, HOST, REPLAYS, OPTIONS, PROFILE, EXIT), the ESC menu with the new ADMIN entry and its pages (VOTE + MISC/MAPS/PLAYERS, SERVER INFO, OPTIONS + GAME/VIEW/CONTROLS/SYSTEM, FAVORITE, DISCONNECT, EXIT), limbo (spectator and soldier), scoreboard, stats, top shots, quick chat, fireteam. Keyboard only; cursor parked; only bots and VGTester.
- `console/console-admin-help{,-de}.png`, `console/console-admin-finger{,-de}.png` and German variants of `console-wg-status` / `console-vg-funinfo-cup`.
- `gifs/fun-modes-play-dead.gif` (+ still): fun-mode group D of mod v0.13.0 (play dead), third-person view of the rig test client, no HUD; every frame checked (no menu, console, debug text, cursor or player name).
- `gifs/fun-modes-admin-fun.gif` (+ still): admin fun commands `!pop` and `!launch` (mod v0.13.0), bots only, every frame checked.

- `gifs/fun-modes-grenade-kick.gif`, `fun-modes-party-panzer.gif`, `fun-modes-guided-rocket.gif`, `fun-modes-dynamite-chain.gif` (+ stills): fun-mode group B of mod v0.13.0 (explosives & projectiles), recorded on rig D, no HUD; every frame checked (no menu, console, debug or player name).
- `gifs/fun-modes-{headshot-instagib,infinite-sprint,regeneration,knockback,fall-damage,fast-reload,map-gravity}.gif` (+ stills): the fun-mode pack features that had no media yet, recorded with the v0.11.1 release on rig B (Omni-bots, demo replay, freecam); every frame checked (no menu, console, debug, REPLAY/RECORD marker or non-bot name).
- `console/console-fun-join-map-gravity.png`: the join line naming a map-set value (`(map: gravity 150; ...)`).
- `gifs/fun-modes-kill-announcements.gif`, `fun-modes-killer-info.gif`, `fun-modes-crazy-gravity.gif` (+ stills): fun-mode group C of mod v0.13.0, recorded with Omni-bots on rig D; every frame checked (no menu, console, debug or non-bot name).

- `menus/menus-adminpanel-{results,bans,chat}-{en,de}.png`: the v0.12.0 admin panel (RESULTS, BANS with UNBAN, ADMIN CHAT), level 5, EN and DE.
- `website/`: screenshots of every page of vanguardmod.com (131 new PNGs): home, news, servers, bans + detail, appeal form + "My appeals", tracker (projects, list, issue, report form), leaderboards, player profile, clans (list, page, invite), online manual (index, chapter), downloads, features, imprint, privacy, sign-in, registration, password reset, 2FA step, account page, the branded error pages 403/404/419/429/500/503, and the `/admin`, `/server-admin` and `/clan-admin` panels incl. the show-once API-key and invite-link modals. Desktop 1280x800 plus full-page variants, phone shots (390 px at 2x) of home, features, bans, account and the open menu; EN and DE where the site has both. Local demo data only; `website/INDEX.md` rewritten with page, language, site commit, data source and how each shot was made.
- `gifs/website-*.gif` (13 GIFs + stills): language switch, phone menu, features page playing on scroll, appeal flow from the ban page, player link code, server-admin API key → show-once modal, admin ban search, manual search (EN/DE where it applies).

### Changed

- `website/`: every page and panel shot re-taken from website staging 665c51b (UI fix sweep: icon-only phone topbar, stacked ban/server tables on phones, sticky footer, panel dates as `Y-m-d H:i`, narrower panel tables, ban id as ban title, server-admin ban status, WolfGuard ban list page, tracker DE texts, downloads manual labels). The ban detail and appeal shots now use a ban id from the demo set (the old ban detail shot showed the 404 page). Coming-soon and error 403/419/429/500/503 shots are unchanged. `website/INDEX.md` updated.
- `menus/menus-adminfun{,-l3}-{en,de}.png` and `menus/menus-admin-{en,de}.png` cropped to the menu window (912x673): the originals showed a faint chat line ("... hat allen Funken unter die Füße gesprüht") under the window. Window content unchanged.
- `menus/menus-admin-{en,de}.png`: re-shot on a fun server with the v0.13.0 candidate: new FUN ... button in the player column.
- `gifs/hitboxes-moving-compare.gif` (+ still) re-cut to 16:9 (640x360), the aspect the website and manual layouts expect.
- `menus/menus-main.png`, `menus-mods.png`, `menus-changelog-newest.png`, `menus-credits-{en,de}.png`, `console/console-wg-status.png`, `console-vg-funinfo-cup.png`: re-shot with the v0.12.0 release build (German variants added).
- `hitboxes/hitboxes-{standing,crouching,prone}-{front,side}.png`, `hitboxes-legacy-aabb-front.png`, `hitboxes-bot-moving.png`, `gifs/hitboxes-moving-compare.gif` (+ still): re-shot with the v0.12.0 overlay (the old dev overlay ignored the upper-body rotation and drew torso/head regions off the model when crouching, prone or looking up/down; vanguard#65). `hitboxes-bullet-traces.png` is unchanged (standing target, pitch 0: not affected).
- `menus/menus-admin{,-l1}-{en,de}.png` re-shot for v0.12.0: INFO PANEL button, LAST RESULTS strip, hints moved to the second column.
- `website/website-features{,-de}.png` replaced by the 1280x800 viewport shot of the same page (the old 1280x1100 crop); the whole page is in the new `-full` files.
- README: website shots may show the invented demo data set (names, documentation IPs, fake GUID hashes); folder description updated.

### Changed

- `menus/menus-admin-{en,de}.png` replaced: admin menu after the v0.11.1 fixes (vanguard#63) at level 5, without the RECORD overlay and the spectator hints that showed through the old shots.

### Added

- `menus/menus-admin-l1-{en,de}.png`: the admin menu at level 1 with the greyed-out buttons; `menus/menus-changelog-ingame.png`: the in-game changelog window after the readability pass.

### Added

- `gifs/*-still.png`: the still frame of every GIF (16 files, copied from the docs repo's `images/`), so all media are in one place; README and `gifs/INDEX.md` describe the convention.

### Changed

- `gifs/fun-modes-drag-bodies.gif` re-recorded (closer camera; the first cut ended on main-menu frames) and `gifs/fun-modes-shove.gif` re-cut (the first cut showed an admin centre-print); every frame of all fun-mode GIFs re-checked.
- CONTRIBUTING (EN+DE): rules for community screenshots/GIFs — own work only, privacy, usage rights for VanguardMod, credit in INDEX.md.

### Added

- `website/website-features{,-de}.png`: the new features page on staging (`/en/features`, `/de/features`).
- `gifs/fun-modes-weapon-war-panzer.gif` and `gifs/hitboxes-moving-compare.gif` (stock boxes vs. multi-region hitboxes on a running bot).
- `gifs/hitboxes-helmet-pop.gif` (first head hit knocks the helmet off) and helmet stills in `hitboxes/`: model with/without helmet, victim HUD head icon with/without helmet.
- In-game fun-mode GIFs from test rig B (`gifs/fun-modes-{low-gravity,double-jump,throwing-knives,drag-bodies,goomba-stomp,shove}.gif`), only bots and the test name VGTester, rows in `gifs/INDEX.md`.
- EN/DE screenshot pairs from the rig: `menus/menus-admin-{en,de}.png`
  (in-game admin menu, vanguard#54), `menus/menus-credits-{en,de}.png`
  and `console/console-fun-join-{en,de}.png` (mod strings in English and
  German, vanguard#55).

- `gifs/` folder for animated GIFs (one flat folder, topic as file-name
  prefix, own `INDEX.md`; README layout, conventions and CONTRIBUTING
  EN+DE updated) with
  the first ten: Config Builder v0.7.0 profile → validation, language
  switch, admin levels editor, export (EN + DE each, the language switch
  once), and website staging downloads scroll (EN/DE) and docs
  language switch.
- `website/website-coming-soon.png` and `website-coming-soon-de.png`
  (coming-soon landing page in the current brand design, EN/DE, desktop).
- `fun-modes/fun-modes-shove.png` and `fun-modes/fun-modes-goomba.png`
  (shove and goomba stomp from the fun-mode feature pack, mod v0.10.0).
- `CONTRIBUTING.md` / `CONTRIBUTING.de.md` (how to add or replace a
  screenshot) and this changelog; README links both.

## 2026-12-05

### Added

- Folder layout and conventions (file names, 1280x720, one `INDEX.md`
  line per image, no player names / IPs / GUIDs).
- Copyright notice: the media belong to VanguardMod, all rights
  reserved (not covered by the GPL of mod and manual).
- Screenshots: multi-region hitboxes, fun-mode features, main /
  changelog / mods menus, server banner and status commands, Config
  Builder in English and German.
