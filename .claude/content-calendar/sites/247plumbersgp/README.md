# 247plumbersgp — Content Calendar

Tracks every blog post published to `247plumbersgp.co.za`, so future
publishing runs never duplicate a topic already covered. Mirrors the same
setup used for `brackendownsplumber` — see that site's README for the
general conventions; this file just tracks 247plumbersgp-specific state.

## Cadence

**2 posts/week, Tuesday and Friday**, via a recurring Routine bound to
this same Claude session (same mechanism as brackendownsplumber's — see
that trigger for the pattern; a matching one exists for this site too).

## Before writing a new post

1. Read `calendar.csv` — do not write about a topic already covered
   (check `topic_tags`, not just exact title wording).
2. Pick from the **topic backlog** below, or a genuinely new angle.
3. Append a row to `calendar.csv` the moment the post is published.

## Topic backlog — EXHAUSTED as of 2026-12-06

Every item that was ever listed here (the original shared backlog, the
gaps-vs-brackendownsplumber list, suburb-specific posts, and the water-
crisis angle) has now been published — confirmed by checking
`calendar.csv` directly, not just this file (this README itself had
drifted stale, still listing several already-published topics as
"untapped" as late as 2026-12-08). Posts since 2026-12-06 moved on to
suburb-specific coverage and a festive-season seasonal angle. For new
topics, see "Where to look next" below — check `calendar.csv` first,
this file second.

247plumbersgp serves Midrand/Johannesburg/Pretoria (Gauteng) — keep local
references to that area, not Alberton/East Rand (that's
brackendownsplumber's territory; don't mix the two brands' local copy).

## Where to look next

- **More suburb-specific "common problems" posts.** `functions.php`'s
  `gp_area_region()` (line ~122) groups served suburbs into three
  clusters. Covered so far: Sandton/Bryanston/Rivonia (589), Centurion/
  Pretoria (594). Not yet covered, by cluster:
  - Sandton cluster: Fourways, Rosebank, Sandown, Dainfern
  - Centurion cluster: Waterkloof, Menlyn, Montana, Moreleta Park,
    Pretoria North, Centurion East
  - Midrand cluster (the home-base region): Vorna Valley, Carlswald,
    Noordwyk, Halfway Gardens/House, Kyalami, Blue Hills, Erand
    Gardens, Randjiespark, Waterfall, Sunninghill, Woodmead, Midstream
- Check `.claude/keyword-tracking/sites/247plumbersgp/README.md` and
  `monthly-log.csv` for any keyword/traffic signal on specific suburbs
  — bias toward those over picking blind, same approach used for
  brackendownsplumber's suburb series.
- Seasonal refreshes: a festive-season checklist post (hosting/
  travelling) went up 2026-12-08 — don't duplicate that angle again
  this season, but a similar refresh next year, or a different
  seasonal angle (load shedding in winter, back-to-school water usage,
  etc.) is fair game when the time comes.
- Any genuinely useful practical topic not yet covered on either this
  site or brackendownsplumber — check both calendars before writing.

## CSV columns

Same schema as brackendownsplumber/calendar.csv:
`date_published,title,url,post_id,topic_tags,status`
