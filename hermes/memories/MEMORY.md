Andrew (name: Herby): visually meticulous, spots brand/graphics artifacts immediately. "Fix the issue" is a directive — act, don't deliberate. Templates/checklists, avoid em dashes, no emojis.
§
OBSIDIAN: Vault at ~/Documents/Obsidian Vault (Index, OptiRFP, TLC Rescue, Rival Productions, Brand Guidelines, daily notes). Use obsidian skill.
§
Andrew: explicit instructions (e.g. "publish to YouTube now") must be done exactly; if blocked, say so BEFORE reporting success; scheduled/private is not "published". Expects verification before assumptions
§
TALES UNTOLD: before ANY Tales task load skill tales-untold-operations + vault Agent-Shared/Tales Untold Operating Rules.md (canonical; beats older skills/plans). 4-arm test E/S/H/C, only C first person, Nov 7-25, 14/arm. Cron 7bb4ab80b2c2, watchdog d9cbff5d6e8a. Buffer 429-locked; direct YouTube upload fallback via ~/.config/youtube_credentials.json. Cedric voice only.
§
Tales analytics: Andrew wants live data before any 'working' claim. Public: yt-dlp. Private: OAuth token or Composio YOUTUBE_QUERY_ANALYTICS (--account youtube_trader-relink). No CTR/impressions. Open to creepypasta/non-folklore stories.
§
POYO Wan 3.0 Prime: IDs wan3.0-prime-{text,image,reference}-to-video. Client tales-untold/poyo_wan_client.py. 1000 credits=$5. Filter blocks broken-anatomy prompts; use keyframe+static i2v. Review videos go to Drive folder 'Wan Tests - The Chicken Legs'.
§
Skill install from GitHub: when `hermes skills install owner/repo/path` fails, prefer git clone + manual copy to ~/.hermes/skills/. BUT check for existing installations first (hermes skills list, ls ~/.hermes/skills/) to avoid version conflicts. Look for version strings in SKILL.md to determine which is newer.
§
LotSignal: dealers (Owner/GM). Docs in ~/.openclaw/workspace/lotsignal-*.md. Composio SDK v0.24 session-based; publishing held; no Buffer. Beta loop: mail to herberttodo@gmail.com label beta-feedback; crons intake 16185ddb0a21, triage d014cebd4a46, digest 16e57381de5a; config ~/.hermes/lotsignal-beta/config.json (repo pending). Claude Code fixes via PR, Andrew approves.