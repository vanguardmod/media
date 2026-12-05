# gifs

Short animated GIFs (3–8 s, max 800 px wide, < 1.5 MB) for the manual,
the website and community posts. One flat folder for all topics; the
topic is the file-name prefix (`config-builder-`, `website-`,
`hitboxes-`, `fun-modes-`, `menus-`, `console-`), so
`<topic>-<detail>[-de].gif`. `-de` = German UI; a GIF that shows both
languages has no suffix. Only demo data (no real IPs, names or
passwords; placeholders like `changeme`).

The manual's PDF cannot animate: it uses a still frame of each GIF,
kept only in the docs repository.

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
