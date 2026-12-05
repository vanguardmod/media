# Changelog

All notable changes to the **VanguardMod media** repository are
documented here.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/).
This repository has no releases; entries are grouped by date. Every
change (new, replaced or removed images, convention changes) adds a
line under `[Unreleased]`; when a batch is done, the section is renamed
to the date.

## [Unreleased]

### Added

- `website/`: German (`-de`) shots of the `/admin`, `/server-admin` and `/clan-admin` panels, the show-once API-key and invite-link modals, and the sign-in, registration, password-reset and 2FA pages (37 new PNGs), plus `website-admin-tracker-issues-full.png`. Since website staging 665c51b these follow the visitor's language.
- `website/`: screenshots of every page of vanguardmod.com (131 new PNGs): home, news, servers, bans + detail, appeal form + "My appeals", tracker (projects, list, issue, report form), leaderboards, player profile, clans (list, page, invite), online manual (index, chapter), downloads, features, imprint, privacy, sign-in, registration, password reset, 2FA step, account page, the branded error pages 403/404/419/429/500/503, and the `/admin`, `/server-admin` and `/clan-admin` panels incl. the show-once API-key and invite-link modals. Desktop 1280x800 plus full-page variants, phone shots (390 px at 2x) of home, features, bans, account and the open menu; EN and DE where the site has both. Local demo data only; `website/INDEX.md` rewritten with page, language, site commit, data source and how each shot was made.
- `gifs/website-*.gif` (13 GIFs + stills): language switch, phone menu, features page playing on scroll, appeal flow from the ban page, player link code, server-admin API key → show-once modal, admin ban search, manual search (EN/DE where it applies).

### Changed

- `website/`: every page and panel shot re-taken from website staging 665c51b (UI fix sweep: icon-only phone topbar, stacked ban/server tables on phones, sticky footer, panel dates as `Y-m-d H:i`, narrower panel tables, ban id as ban title, server-admin ban status, WolfGuard ban list page, tracker DE texts, downloads manual labels). The ban detail and appeal shots now use a ban id from the demo set (the old ban detail shot showed the 404 page). Coming-soon and error 403/419/429/500/503 shots are unchanged. `website/INDEX.md` updated.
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
