---
name: tales-untold-operations
description: Use for any Tales Untold task. Current rules.
version: 1.0.0
---

# Tales Untold Operations (load first, every time)

The canonical rules live in the Obsidian vault and are the source of truth. Older skills (spielberg, tales-untold-video-creator, tales-untold-horror-shorts) and old plan docs may be outdated. When they conflict with the vault doc, the vault doc wins.

## Step 1: read the canonical doc
`read_file "~/Documents/Obsidian Vault/Agent-Shared/Tales Untold Operating Rules.md"`

## Step 2: hard rules (summary, the doc has the detail)
1. Follow instructions literally. "Publish now" = PUBLIC now. Private + scheduled is not published. If you cannot do exactly what was asked, say so BEFORE reporting success, and ask before deviating.
2a. Template text lives in `story_templates.py` (FOLKLORE and INTERNET pools; internet = creepypasta/urban legend). Rules: entity name in sentence 1, no generic filler, 100-120 words for every entity length, no first person outside arm C. Re-run the word-count check across long and short names after any edit.
2. Stories come only from `make_story(arm, ...)` (arms E, S, H, C; only arm C is first person). The Nov 7-25 script-style test ended in a tie, so growth work now targets titles, entity choice, hooks/retention and delivery. Improve templates inside `make_story`; do not hand-write stories.
3. Stories are 100-120 words. Word count does NOT predict duration (102 words ran 62s, 128 ran 54s); pipeline_v3 regenerates the TTS up to 3 times when over 58s. Never lower pipeline gates (100 words, 38-58s, caption gate) to pass a bad story; shorten or drop it.
3a. Titles lead with the entity name (`<Entity> Explained: The Legend From <Region>`); search is the main traffic source. Entity pool, demand ranking, run lock and duplicate checks: `references/pipeline-guards-and-entity-pool.md`.
4. Production: cron 7bb4ab80b2c2 -> run_arm_slot.py -> pipeline_v3.py. Watchdog d9cbff5d6e8a. Refill 82dfb9b234c0.
5. Publishing: Buffer MCP rate-limited; pipeline falls back to direct YouTube upload (private + publishAt) via OAuth token `~/.config/youtube_credentials.json` (full `youtube` scope). Re-auth: `~/.hermes/scripts/youtube_oauth_device.py`. Verify every schedule by reading back privacyStatus + publishAt.
6. Cedric voice only. Gammell ink wash. No end overlay. No em dashes. Alert-only, no "all clear" messages.
7. Verify with live data before claiming anything works (API read-back, frame extraction, logs).
8. **Cron status can be misleading:** The cron wrapper runs an AI verification step after the pipeline finishes. If that step encounters an API error (e.g., `HTTP 400: Provider returned error`), the cron reports `last_status: error` even though the pipeline actually succeeded and the video was published. Always check `arm_log.json` and pipeline logs in `logs/pipeline_YYYYMMDD_HHMMSS.log` for ground truth before declaring failure.

9. A failed log entry is not proof the video is lost. Check pipeline logs for "Done! ID" and list the channel for same-title duplicates before acting; make a duplicate private, never delete.
10. Strategy or growth requests: pull live numbers first (load `content-performance-analysis`), and reconcile vault docs against them; several vault plans contain figures that do not match the channel.
11. Heartbeat and alert messages: silent when healthy; when action is needed, one plain-English message saying what is wrong and what Andrew should do.

12. run_arm_slot.py refuses a slot that already has a 'failed' arm_log entry; to rerun, remove that entry first. Mark intentional drops with a note containing 'dropped' so the heartbeat ignores them.
13. Verified per-entity scripts live in `story_templates.CUSTOM` (Jeff the Killer, Backrooms, Cartoon Cat, Slender Man, Smile Dog). Cite sources in decisions-log, skip single-source claims, leave out real victims and violence. The refill skips entities already on the channel.
14. Cron and heartbeat scripts: Hermes updates can drop dirs from PATH. Call tools by absolute path (gog = /home/linuxbrew/.linuxbrew/bin/gog).

## Step 3: after any change
Append what changed to `Agent-Shared/decisions-log.md` and update the canonical doc if a rule changed. Back up files before editing (`.bak_YYYYMMDD`).
