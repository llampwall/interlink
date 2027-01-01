<!-- DO: Rewrite freely. Keep under 30 lines. Current truth only. -->
<!-- DON'T: Add history, rationale, or speculation. No "we used to..." -->

# State

## Current Objective
Maintain a custom fork of Telegram Web A (telegram-t) focused on a single "Main" folder, kept in sync with upstream, with Fetch media extraction and Windows-compatible production serving.

## Active Work
- Main-only mode live: chat navigation, folder UI, and notifications (foreground + service worker) restricted to the "Main" Telegram folder, fail-closed if it's missing
- Weekly automated upstream sync (`sync-upstream.yml`) merges Ajaxy/telegram-tt, validates (check+test+build), and pushes only on success
- No code changes since 2026-08-24; the recent commits are gitignore and memory updates
- `serve.cjs` owner on 8445 is PID 26152 (`P:\software\bin\interlink.exe serve.cjs`, parent PM2 `ProcessContainerFork.js "node serve.cjs"` PID 24968, started 2026-12-31 02:00:14, about 100 s after an OS boot at 01:58:33; PID 446512 is gone)
- `logs/` is empty as of 2026-12-28 (it held 736 files on 2026-12-24; who cleared it is unknown, and the dir mtime still reads 2026-05-01). The on-disk restart history is gone, so the counts below come from earlier observations only
- A dev server (`vite --port 1236`, Vite 8.0.0) was run on 2026-12-25 14:47 and left untracked `.codex-vite-html.log` / `.err.log` in the repo root

## Blockers
None known

## Next Actions
- [ ] Fix the `CLAUDE.md` symlink corruption at the source - `strap map` appends the lookup hint with no symlink guard (`P:\software\_strap\modules\Commands\map.ps1:423`). It is a closed loop: committing memory triggers the re-index that re-breaks the link, so restoring here can never stick
- [ ] Investigate why `serve.cjs` restarts (15 on 2026-09-01, 13 on 2026-09-02, 4 on 2026-09-03, 2 on 2026-09-05, 2 on 2026-09-06, 4 on 2026-09-07, 3 on 2026-09-08, ≥1 unlogged 09-09..09-11, ≥2 on 2026-09-12, ≥1 unlogged by 09-13 04:18, ≥3 on 2026-09-14, ≥1 unlogged on 2026-09-15 17:53, 2 on 2026-09-19, ≥1 unlogged on 2026-09-20 23:47, ≥1 unlogged on 2026-09-21 16:14, ≥3 unlogged on 2026-09-23 at 08:33, 20:13 and 23:27, ≥1 unlogged on 2026-09-26 17:24, ≥1 unlogged on 2026-09-27 21:00, 2 on 2026-09-29 at 01:23 and 11:41, ≥1 unlogged on 2026-10-01 18:57, ≥1 unlogged on 2026-10-03 06:42, 2 on 2026-10-03 at 17:05 and 17:25, ≥1 unlogged on 2026-10-03 22:55, ≥2 unlogged on 2026-10-04 at 03:44 and 14:29, ≥2 unlogged on 2026-10-05 at 06:47 and 16:50, ≥1 unlogged on 2026-10-06 19:23, ≥1 unlogged on 2026-10-15 18:34, ≥1 unlogged on 2026-10-27 20:25, ≥1 unlogged on 2026-11-04 09:03, ≥1 unlogged on 2026-11-08 02:11, ≥1 unlogged on 2026-11-12 16:12, ≥1 unlogged on 2026-11-15 09:38, ≥1 unlogged on 2026-11-18 17:52, ≥1 unlogged on 2026-11-23 16:45, ≥1 unlogged on 2026-11-30 03:41, ≥1 unlogged on 2026-12-08 11:34, ≥1 unlogged on 2026-12-09 12:18, ≥1 unlogged on 2026-12-11 10:48, ≥1 unlogged on 2026-12-21 20:24, ≥1 unlogged on 2026-12-28 09:36, 1 on 2026-12-31 02:00 caused by an OS reboot) — every pair is zero-byte, so the trigger is outside the app; check each past date against the boot history (`Get-WinEvent` System log, event 6005/6009) before assuming PM2 or the app
- [ ] Identify the midnight log rotator (fired 2026-09-24 00:00:05, 2026-09-27 00:00:07, 2026-09-28 00:00:05 and 2026-10-02 00:00:00, on stale months-old files); mtime remains unreliable for restart detection in both directions
- [ ] Clean up stray untracked cruft: root file `8445`, `serve.js` duplicate, `.codex-vite-html*.log`, `.worktrees/loop-1783831370776-db43f9`
- [ ] Re-confirm Fetch extraction end-to-end through cloudflared tunnel post-Vite-migration

## Quick Reference
- Dev: `npm run dev`
- Build: `npm run build:production` (Vite; then `node serve.cjs` to serve)
- Test: `npm test` (Vitest)
- Entry point: `src/index.tsx`

## Out of Scope (for now)
- Tauri desktop build (scripts present but not active focus)
- Expo/React Native WebView wrapper (`app/`, untracked since 2026-04) loading https://interlink.unkndlabs.com

---
Last memory update: 2026-12-31
Commits covered through: 89fc0ce85d11c251c6cd1af11fcef04f7e68b097

<!-- chinvex:last-commit:89fc0ce85d11c251c6cd1af11fcef04f7e68b097 -->
