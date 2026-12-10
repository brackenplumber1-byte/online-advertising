# 247renovations — Content Calendar

Tracks every blog post published to `247renovations.co.za`, so future
publishing runs never duplicate a topic already covered.

## Site specifics (as of 2026-12-10 setup)

- Only 1 post exists so far: the "Home Renovation Statistics You Need to
  Know in 2026" stats page (2026-11-12, post id 75), built via the
  qwoted-seo-backlinks statistics-page playbook as a linkable asset for
  off-page SEO. This calendar backfills that post and starts tracking from
  here.
- Theme: `websites/247renovations/247reno/`. `single.php` was missing
  entirely at first (the site fell back to the static homepage template
  for any blog post — fixed 2026-11-xx, confirmed working). Any new post
  will render correctly.
- Service area: Johannesburg/Gauteng, with dedicated `rn_area` pages for
  Sandton, Randburg, Fourways, Midrand, Roodepoort, Honeydew, Northcliff,
  Bryanston, Lonehill, Greenside, Parkhurst, Melville, Florida, Constantia
  Kloof, Krugersdorp, Weltevreden Park, Strubensvalley and more (full list:
  `RN_AREAS` in `functions.php`).
- 13 services have a dedicated `rn_service` page: kitchen renovations,
  bathroom renovations, home renovations, building extensions, roof
  repairs & waterproofing, painting & plastering, tiling & flooring,
  paving & driveways, palisade/security fencing, garage conversions,
  garden flats, general maintenance & repairs, granite/quartz/marble
  countertops (full list: `RN_SERVICES` in `functions.php`).
- This is a **different business type** from the 4 plumbing sites in this
  portfolio — a renovations/building contractor, not a plumber. Don't
  reuse plumbing-site topics or phrasing; content here is about
  renovation projects, building work, materials, permits/compliance for
  building work (not PIRB plumbing certificates), and project cost/
  planning guidance.

## Cadence

**1 post/month** (lower cadence than the plumbing sites — this is a
newer, smaller-content-volume business) via a recurring scheduled task.
See that trigger's stored prompt (`mcp__Claude_Code_Remote__list_triggers`)
for the exact publishing process.

## Before writing a new post

1. Read `calendar.csv` — do not write about a topic already covered
   (check `topic_tags`, not just exact title wording).
2. Pick from the **topic backlog** below, or a genuinely new angle not
   listed here (log it with a new tag either way).
3. Before publishing, verify WordPress credentials work:
   `cd .claude/skills/wordpress-publishing && python3 scripts/wp_client.py --site 247renovations whoami`.
   If that fails, stop and tell the user plainly what's needed (a fresh
   Application Password from wp-admin, same process as the other sites).
   If the site itself is down/in maintenance mode (503), note that and
   try again next cycle rather than treating it as a credentials problem.
4. Append a row to `calendar.csv` the moment the post is published.

## Topic backlog (untapped as of 2026-12-10)

General, evergreen renovation topics — practical, Johannesburg/Gauteng-
specific, no filler, no invented statistics (the site already has one
real, sourced stats page to link to internally where relevant:
https://www.247renovations.co.za/2026/11/12/home-renovation-statistics-2026/):

- Kitchen renovation cost breakdown: what actually drives the price
  (cabinetry, countertops, appliances, labour) for a Johannesburg reno
- Bathroom renovation planning: wet room vs. standard shower, what to
  decide before the contractor starts
- Building plan approval and compliance: when a renovation needs council
  sign-off in Johannesburg (extensions vs. cosmetic work)
- Garage conversion legality: what's allowed without plans vs. what needs
  approval, and the rental-income angle
- Roof repairs vs. full re-roof: how to tell which one you actually need
- Waterproofing a flat roof: torch-on vs. other methods, and why Joburg's
  summer storms make this urgent
- Painting and plastering: how to budget for interior vs. exterior work,
  and what drives cost differences
- Tiling and flooring options compared: cost/durability/maintenance for
  tile vs. laminate vs. vinyl vs. polished concrete in a SA home
- Paving and driveway options: concrete vs. brick paving, lifespan and
  cost differences
- Palisade and security fencing: compliance/HOA rules in security estates
  vs. freestanding homes
- Garden flats / granny flats: the rental-income and multi-generational
  living angle, plus what building compliance requires
- General building maintenance: a seasonal checklist (gutters, cracks,
  roof) before Johannesburg's rainy season
- Granite/quartz/marble countertops: how to choose between them for a
  kitchen renovation (cost, durability, maintenance)
- Renovating an older Johannesburg home: what's commonly hiding behind
  the walls (old wiring/plumbing interactions with building work — stay
  on the building/structural side, not plumbing specifics, that's the
  plumbing sites' territory)
- Hiring a renovation contractor: questions to ask, red flags, what a
  legitimate quote should include

## Where to look next (once the list above is exhausted)

- Area-specific posts once the general list is covered: bias toward
  areas with real signal in
  `.claude/keyword-tracking/sites/247renovations/monthly-log.csv` (check
  which `rn_area` pages get real GSC impressions/clicks) over picking
  blind from the full area list.
- Off-page SEO tie-ins: if a new outreach pitch lands a placement, a
  follow-up post referencing it (e.g., "as featured in...") can be a
  legitimate, non-filler topic.

## CSV columns

| Column | Meaning |
|---|---|
| `date_published` | Date the post went live |
| `title` | Post title |
| `url` | Live URL |
| `post_id` | WordPress post ID |
| `topic_tags` | Comma-free single tag/category for quick duplicate-checking |
| `status` | `published` (add `draft` if ever queued but not yet live) |
