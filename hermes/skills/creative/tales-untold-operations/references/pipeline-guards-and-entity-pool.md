# Pipeline guards, entity pool, titles (depth for tales-untold-operations)

## Duplicate-run guard
- `arm_log.json` is written only AFTER a run ends (~7 min), so a log-based dedupe cannot stop an overlapping second
  trigger. `run_arm_slot.py` therefore holds a per-slot lock file (`data/.slot_lock_<slot>`, 30 min, removed at exit)
  and exits 6 when it exists. Any new entry point (cron, watchdog, manual rerun) must go through run_arm_slot.py.
- A second run that fails AFTER a first run succeeded logs `failed` even though the video shipped. Before treating a
  failed slot as lost: read `logs/pipeline_*` for "Done! ID", then list the channel (`yt-dlp --flat-playlist -J
  <channel>/shorts`) for same-title duplicates. Fix the log entry to `scheduled`, and set the extra copy to private via
  the OAuth token (reversible; do not delete).

## Duration gate
- Gate is 38-58s. Word count does NOT predict duration: TTS pacing varies run to run (a 102-word story ran 62s while
  a 128-word one ran 54s), so tightening the word cap alone cannot keep stories under the gate. `pipeline_v3.py`
  regenerates the voiceover up to 3 times when it lands over 58s before failing. Stories still target 100-120 words
  in `arm_schedule_refill.py`. Never raise MAX_DUR; shorten or drop the story. A dropped story's files go to
  `queue_dropped/` and its log entry gets a note.
- Rerunning a failed slot: `run_arm_slot.py` refuses while the slot has any log entry, so remove the `failed` entry
  from `data/arm_log.json` first. Heartbeat/watchdog failure counts must skip entries whose note says `dropped`.

## Entity pool
- Source: `data/folklore_cryptid_database.json` (205 entities). "Used" must be computed from EXACT entity stems
  (strip `_[ESHC]_YYYYMMDD` / `_YYYYMMDD`) across queue, queue_done, output, arm_log, arm_schedule and pool_state.
  The old first-token + substring match made the pool look empty (1 of 205) because `el_cadejo` -> `el` blocked
  every name containing `el`. Whenever the refill says "ran out of entities", recount with exact stems before
  believing it.
- Entity names become filenames: ascii-fold and strip punctuation (`_norm`), no parentheses or accents.
- Entities already in a live channel title are skipped (`score_entities.py` sets `on_channel`).
- Order unused entities by DEMAND (`score_demand.py`: median views of the top 10 YouTube results for
  "<name> explained"), stored in `data/entity_search_score.json`. Re-run both scripts when the DB grows. Exclusions
  live in `EXCLUDE_ENTITIES` (names whose search results are another franchise, e.g. movies).

## Titles
- Search is the main traffic source, so titles lead with the entity name in plain words:
  `<Entity> Explained: The Legend From <Region>` (internet entities: `... The Internet Horror Legend`; no region:
  `... The Folklore Behind the Legend`). Do not use the old templates ("The <Region> Case Nobody Closed",
  "Files They Redacted", "What the Report Still Hides"): low search value, imply a real cover-up, and the
  `Internet/Global` / `various` region values produced nonsense like "The various Case".
- Update titles in `data/arm_schedule.json` for slots that have not run; run_arm_slot.py reads the title at run time.

## Story quality
- `make_story` templates are generic filler (village-folklore opener even for internet creepypasta like a slasher
  character). Retention median is ~38% and viewers decide in the first second, so story openers must name the entity
  and lead with the strongest line, with separate templates for internet/creepypasta vs folklore. Check a generated
  sample for the entity type before letting a batch publish.
- Captions are Whisper-verbatim, so a mispronounced entity name shows up misspelled on screen. Spot-check names.

## Experiment status
- The 4-arm script-style test ended in a tie (best median only 1.27x the runner-up; rule needs 1.5x). Arm
  rotation still labels slots, but the live levers are titles, entity choice, hook/retention and delivery
  reliability, not script style.

## Delivery reliability
- Most failures were front-loaded (about 100 of the first ~140 slots); recent failure rate is low. Compute the rate
  for the recent window before declaring the pipeline broken.
- Every run still calls Buffer first, gets "Invalid option", then falls back to direct YouTube upload. Noisy but
  functional.
