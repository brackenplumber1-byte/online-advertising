# mondeorplumbingservices — Content Calendar

Tracks every blog post published to `mondeorplumbingservices.co.za`, so future
publishing runs never duplicate a topic already covered.

## Site specifics (as of 2026-12-06 setup)

- **No blog posts exist yet** — this is a greenfield content calendar. The
  theme (`websites/mondeorplumbingservices/mondeorplumbingservices/`) already
  has working blog infrastructure though: `single.php` renders `the_content()`
  correctly (verified — no repeat of the 247renovations missing-template
  bug), and `page-articles.php` (the live `/articles/` page) queries
  `post_type=post` ordered by date, so any new post appears there
  automatically with no extra wiring.
- Service area: **Mondeor and Johannesburg South** (not Midrand/Pretoria —
  that's 247plumbersgp's territory, and not Alberton/East Rand — that's
  brackendownsplumber's). 36 suburbs have a dedicated `gp_area` page already
  (Mondeor, Rosettenville, Kibler Park, Ormonde, Bassonia, Meredale, Village
  Main, Linmeyer, Forest Hill, Naturena, Aeroton, Mulbarton, Winchester Hills,
  and more — full list via `mcp__Ubersuggest` isn't needed, just
  `wp-json/wp/v2/gp_area` on the live site).
- 17 services have a dedicated `gp_service` page (geyser repair/replacement,
  burst pipes, drain specialists, leak detection, gutters, water filtration,
  heat pumps, grease trap cleaning, industrial plumbing, etc. — full list via
  `wp-json/wp/v2/gp_service`).
- Phone/WhatsApp CTA helpers already in `functions.php`: `gp_phone()`,
  `gp_phone_link()`, `gp_wa_link()`.

## Cadence

**2 posts/week, Tuesday and Friday**, via a recurring scheduled task (same
pattern as brackendownsplumber/247plumbersgp) — see that scheduled task's
stored prompt (`mcp__Claude_Code_Remote__list_triggers`) for the exact
publishing process.

## Before writing a new post

1. Read `calendar.csv` — do not write about a topic already covered (check
   `topic_tags`, not just the exact title).
2. Pick from the **topic backlog** below, or a genuinely new angle not listed
   here (log it with a new tag either way).
3. Append a row to `calendar.csv` the moment the post is published — don't
   batch this at the end of a session.
4. Before the *first* post, re-verify WordPress credentials work:
   `cd .claude/skills/wordpress-publishing && python3 scripts/wp_client.py --site mondeorplumbingservices whoami`.
   If that fails, stop and tell the user plainly what's needed (a fresh
   Application Password from wp-admin, same as the other sites).

## Topic backlog (untapped as of 2026-12-06)

General, evergreen topics first (no suburb posts yet — do those once a few
general posts establish the blog, per "Where to look next" below):

- Geyser repair vs. replacement — how to decide (there's already a page,
  `geyser-repair-vs-replacement-2`, covering this at a high level; a blog
  post can go deeper with cost ranges and a decision checklist)
- Burst pipe emergency: what to do in the first 10 minutes (shut-off valve
  location, insurance photos, when it's a DIY fix vs. call-out)
- Blocked drains: common causes in older Johannesburg South homes (tree
  roots, old ceramic pipes, foreign objects) and warning signs before a
  full blockage
- Leak detection without digging up the garden — modern methods (acoustic,
  thermal, pressure testing) vs. the old guess-and-dig approach
- Water filtration & purification — is it worth it in Johannesburg South
  given current water quality concerns
- Heat pumps vs. traditional geysers — running cost comparison for a
  typical SA household
- Gutters & downpipes — why Johannesburg South's older homes need regular
  maintenance (tree cover, older roof designs)
- Grease trap cleaning — compliance basics for the area's restaurants/food
  businesses (industrial/commercial angle, distinct from residential posts)
- Water backup tanks (JoJo-style) — sizing and installation for a
  Johannesburg South property
- Toilet repairs — common SA toilet problems (cistern issues, local parts
  availability) and when a repair isn't worth it vs. replacement
- Maintenance contracts — what they actually cover and who they make sense
  for (landlords, body corporates, larger properties)
- Industrial plumbing services — what counts as "industrial" vs.
  residential/commercial and why it needs different expertise
- Sectional title / body corporate plumbing responsibilities (who pays for
  what between owner and body corporate) — same angle as other sites,
  genuinely useful given Johannesburg South has a lot of complexes/flats

## Where to look next (once the list above is exhausted)

- Suburb-specific "common problems" posts, once a handful of general posts
  are live: bias toward suburbs with real tracked-keyword activity in
  `.claude/keyword-tracking/sites/mondeorplumbingservices/monthly-log.csv`
  (Kibler Park, Ormonde, Bassonia and the Village Main area page were
  specifically called out there as ones the site's recent indexing work
  targeted) rather than picking blind from the 36-suburb list.
- Check `.claude/keyword-tracking/sites/mondeorplumbingservices/README.md`
  and `monthly-log.csv` for striking-distance keywords a dedicated post
  could help push onto page 1.
- Seasonal refreshes once the backlog above is covered — don't duplicate a
  near-identical angle, find a genuinely new one.

## CSV columns

| Column | Meaning |
|---|---|
| `date_published` | Date the post went live |
| `title` | Post title |
| `url` | Live URL |
| `post_id` | WordPress post ID |
| `topic_tags` | Comma-free single tag/category for quick duplicate-checking |
| `status` | `published` (add `draft` if ever queued but not yet live) |
