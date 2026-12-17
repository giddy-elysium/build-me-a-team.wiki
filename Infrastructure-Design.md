# Infrastructure Design

**Status:** proposed, for review. **Replaces:** slices M6b to M6e of [[Plan M6|Plan-M6-Grounds-and-Footprint]] (M6a, the stadium model, is [PR #21](https://github.com/giddy-elysium/build-me-a-team/pull/21)). **Builds on:** [[Club Grounds and Footprint|Club-Grounds-and-Footprint]], [[Architecture and Database|Architecture-and-Database]].

This page answers the infrastructure brief: turning the Stadium page into a long-term club infrastructure game covering the stadium, the land around it, training, the academy, construction, money and relocation. It covers the eight things the brief asks for before implementation: the existing implementation, architecture and data model, screens, roadmap, migration, balancing, testing, and risks.

---

## 1. The existing implementation

| Area | What exists (after M6a) | Keep or change |
|---|---|---|
| Stadium | Four stands and four corners (`Stand`: side, capacity, condition, status, closed seats, tiers, roof). Atmosphere per part and for the ground. | **Keep**, and break it down into sections (seated, terrace, boxes) in Phase 1. |
| Projects | `FacilityProject`: one stand, one kind of work (expand, tier, roof, corner), paid up front, finished on its end date by `Stadium.Daily`. One project at a time per club. | **Generalise** into a project with stages, staged payments and site locks (Phase 5). The one-at-a-time rule goes. |
| Board | Spending authority by division; above it the board decides, using cash reserve and confidence. | **Keep.** It becomes the "Board review" stage. |
| Money | `World.Post` puts dated postings in the finance ledger; `Ledger.Run(key)` makes each operation happen exactly once, even when replayed. Monthly maintenance is 2 a seat. | **Keep** both. Add categories for capital spending, depreciation, interest and infrastructure income. |
| AI clubs | Expand their smallest stand in June after selling out. | **Extend** to every kind of project (Phase 7). |
| Effects | Atmosphere feeds home edge and attendance. Youth intake uses the head of youth's quality; development uses the first-team coach's. | Facilities feed these same places through one **modifier** system (section 2.4). |
| Saves | SQLite, one table per entity, schema v1 (not frozen yet). Older saves are read with column checks. | Add **numbered migrations** now (section 5), ahead of M1c. |
| Determinism | Seeded random streams (`Rng.For(seed, purpose, id)`), a command journal, and a world hash over all saved state. | Every new system follows the same rules. |
| UI | Avalonia 12 MVVM, design tokens, sidebar groups, headless view tests that fail on binding warnings. | **Keep.** Pictures are drawn by custom Avalonia controls from the data, with no new graphics stack. |

What the brief asks for that doesn't exist yet: land, buildings, facility catalogues, contractors, planning, financing, deterioration (condition never changes today), compliance and relocation.

---

## 2. Architecture and data model

### 2.1 Principles

1. **Definitions are data, instances are state.** What a hotel *is* (footprint, cost, levels, effects) lives in a versioned catalogue file shipped with the game. What a club *has* (this hotel, level 2, 71% condition) lives in the save. Adding a building type is a catalogue entry, not code.
2. **Store changes, not the map.** A club's 50×50 estate is generated from the seed whenever it's needed. The save keeps only what differs from the generated map: plots bought, buildings placed, planning decisions. A club nobody has touched costs nothing to save.
3. **Run things when they're due, not every day.** Projects, inspections, planning decisions and maintenance are kept in a queue by date. The day loop takes what is due today; nothing scans 2,500 tiles or every facility daily.
4. **Every change of state is a command or a ledger operation.** Player actions are journalled commands. Scheduled steps run under `Ledger.Run("project:{id}:stage:{n}")` and similar keys, so they can't happen twice.
5. **Separate layers.** Rules in `Clubhouse.Core/Infrastructure`, money through the existing finance ledger, saving in `Clubhouse.Data`, view-models in `Clubhouse.App`, drawing in `Clubhouse.Desktop/Controls`.

### 2.2 Catalogue (shipped data)

`content/infrastructure.json`, embedded in Core and loaded once. Every entry has a stable string key, such as `"hotel"` or `"undersoil-heating"`.

| Definition | Fields |
|---|---|
| `FacilityDef` (stadium facilities, training and academy rooms) | key, category, levels[]: cost, days, upkeep a year, operating cost, staff needed, lifespan years, capacity, prerequisites (other keys and levels), effects[] |
| `BuildingDef` (estate developments) | key, category, footprint (w×h), allowed zoning and terrain, needs road access, levels[] as above, revenue model (section 6.3), planning difficulty |
| `StandSectionDef` | terrace, seated, safe standing, premium, boxes, accessible: seats per unit, cost per seat, atmosphere weight, income per seat |
| `ContractorDef` | key, price factor, speed factor, reliability, quality, delay risk, overrun risk, capacity (projects at once), the divisions they work in |
| `ComplianceRule` | competition tier, requirement (min capacity, all-seated, floodlight level, undersoil heating, media level, segregation, first aid), grace period, consequence |
| `Effect` | channel (section 2.4), amount, curve (linear or diminishing), scales by (condition, staffing, utilisation) |

The catalogue has a version number. The save records it, and a load with a newer catalogue maps old keys through an alias table.

### 2.3 Instances (saved state)

| Entity | Key fields | Notes |
|---|---|---|
| `Site` | id, club, kind (ground, training, new ground), origin on the regional grid, seed | A club starts with one site, its ground. Relocation and a separate training ground add sites. |
| `Stadium` (per ground site) | sections[], pitch (surface, drainage, heating, irrigation, lights), floodlights, screens, exterior level | Grows out of today's `Club.Stands`. A `Stand` becomes a group of `StandSection`s by tier. |
| `StandSection` | stand side, tier, kind (`StandSectionDef`), seats, condition, status | Capacity is the sum of open sections. |
| `TileDelta` | site, x, y, owner, planning status, building id, price paid | Only tiles that differ from the generated map. |
| `Building` | id, site, def key, level, x, y, rotation, condition, built date, quality, status | Covers the tiles of its footprint. |
| `Facility` | id, site, def key, level, condition, built date, quality | Stadium, training and academy facilities with no map footprint. |
| `Project` | id, club, site, target (section, building or facility), work, stage, contractor, budget, spent, payments[], start, planned end, forecast end, locks[] | Replaces `FacilityProject`; old rows migrate as finished or under-way stand projects. |
| `PlanningApplication` | id, project, submitted, decision date, outcome, conditions, appeal | Decided on its date by a seeded random draw. |
| `Financing` | id, club, kind (construction loan, naming rights, sponsor, grant, joint venture, third-party partner), principal, rate, term, schedule, linked project | Interest and repayments are monthly ledger postings. |
| `Asset` | building, facility or section id, book value, depreciation rate | The valuation shown on the overview. |
| `MaintenancePlan` | club, budget a year, delegated (yes or no), priority | The head of operations spends it. |
| `InfraHistory` | date, club, kind (milestone, completion, closure, inspection), text | Development records for the overview. |

Generated, never saved: the base map (terrain, zoning, roads, rail, existing houses and shops) from `Rng.For(seed, "estate", site)`, plus the club's location type (city, town, new town, rural), which follows its reputation and division at generation.

### 2.4 How facilities affect the game: modifiers

One small system answers the question "how much does this club's infrastructure add to X?"

- **Channels** (a fixed list, extendable): `training.development`, `training.injury`, `medical.recovery`, `youth.intake.quality`, `youth.intake.reach`, `youth.retention`, `attendance.demand`, `attendance.atmosphere`, `home.edge`, `commercial.matchday`, `commercial.retail`, `commercial.hospitality`, `commercial.nonmatchday`, `costs.operating`, `community.engagement`, `media.income`.
- **Value** = the sum of each facility's effect × condition × staffing ratio × utilisation, put through the channel's diminishing curve (for example 1 − e^(−k·x)), then capped. Ten gyms don't add ten times what one does.
- **Cached per club** and invalidated when anything that feeds it changes (a completion, a closure, a monthly condition update). Systems read it in O(1).
- The existing hooks call it:
  - player development reads `training.development`;
  - the March intake reads `youth.intake.*`;
  - `Economics.Attendance` reads `attendance.*`;
  - the engine's home edge reads `home.edge`;
  - monthly income reads `commercial.*`.

M2 later deepens training and academy themselves; the channels stay the same.

### 2.5 Detail levels (scale)

Following [[M3|Plan-M3-Scale-Foundations]]:
- **The player's club:** full map, sections and facilities.
- **AI clubs:** an aggregate. Infrastructure is a handful of numbers (capacity, average condition, facility score per channel, land owned, free land), plus a list of buildings without positions.
- **When the player opens an AI club's estate,** or the AI club becomes theirs, its map is generated and the buildings are placed by a deterministic layout.

Monthly ageing and money run on the aggregate.

### 2.6 Ground rules (as built in slice 2d)

Each division has ground rules. They are catalogue data (`groundRules` in `Content/infrastructure.json`, catalogue version 3), so a modder can change them without touching code. Each rule has:

| Field | Meaning |
|---|---|
| `key`, `tier`, `name` | Which division it applies to, and what it is called |
| `kind` | `capacity` (seats in built stands), `floodlights` (1 standard, 2 broadcast) or `facility` (with `facility`, a catalogue key) |
| `value` | The minimum for clubs in the division |
| `entry` | The minimum for promotion into the division, or 0 if promotion doesn't depend on it |
| `consequence` | `capacityCut`, `fine` or `groundShare` |
| `graceDays` | How long a club has to meet the rule once its ground fails it |

The catalogue checks refuse a facility rule that a new ground in its division wouldn't meet, so a new world starts with every ground meeting its rules.

**How it runs.**
- **Monthly check:** on the 1st of each month every ground is checked against its division's rules. A rule the ground fails becomes a `GroundIssue` on the club, with the date it started and a deadline (`graceDays` later). A rule the ground meets again is cleared.
- **Enforcement:** an issue is enforced when its deadline has passed and no work to fix it is under way. Work that fixes it means seats being built, floodlights, or the facility being upgraded or refurbished.
- **Worn-out facilities:** a worn-out facility (below 40% condition) counts as one level lower.

**Penalties.**
- **Capacity cut:** each enforced safety rule cuts the crowd the ground may hold by 15%, down to half at most.
- **Fine:** each enforced rule with this penalty costs a monthly fine of £250k, £50k or £10k by division, posted as its own finance line.
- **Ground share:** home matches are played elsewhere. The club pays 40% of the gate in rent, gets no match-day spending, and its home advantage falls to the base 1 point.

**Promotion.**
- At the season rollover, a club in the promotion places whose ground fails one of the higher division's `entry` minimums stays down, and the next club in the table goes up instead.
- Work under way counts towards the minimums.
- If too few clubs qualify, the best of the rest go up anyway.
- The player is warned on 1 March.

**Clubs the computer runs** fix their own issues and the entry minimums of the division above, one piece of work at a time. Each piece must fit within a quarter of the club's money, and within the manager's authority or with the board's approval.

**Pages.** The Ground rules page in the Grounds group shows each rule against the ground and the promotion minimums. The Overview recommends meeting any rule the ground misses.

**Not yet:** there is no all-seated rule, because terraces can't be converted to seats yet. It belongs with section conversion.

**Shipped rules.**
- **First division:** 15,000 seats (10,000 for promotion), broadcast floodlights, undersoil heating, a broadcast compound, a media centre, accessibility, a control room, segregation, stewarding and first aid.
- **Second division:** 7,000 seats (5,000 for promotion), floodlights (standard for promotion, broadcast to stay), frost protection, broadcasters' room, turnstiles, a control room, segregation, stewarding and first aid.
- **Third division:** 3,000 places, floodlights, stewarding, first aid and fire safety.

---

## 3. Screens

The sidebar's **Club** group loses "Stadium" and gains an **Infrastructure** group, which expands as the other groups do. Each page uses today's page header, view pills and right-hand detail panel. Pictures are drawn from the data by custom controls, never static images.

| Page | Main view | Detail panel | Views (pills) |
|---|---|---|---|
| **Overview** | Tiles: asset value, capacity and crowd, condition and atmosphere, training rating, academy rating, land (owned / undeveloped), maintenance a year, infrastructure income a year, capital committed, development budget, infrastructure debt. Lists of active projects, planning in progress, compliance warnings and recommendations. A 10-season trend chart (capacity, value, income). | The selected warning or recommendation, with "go there". | Summary · History (milestones timeline) |
| **Stadium** | The **stadium drawing** (section 3.1). Toggle: *Now / Proposed / Building*. Below it, a short table of stands with capacity by kind. | The selected stand, section or corner: what it is, condition, its facilities, and "what can be built here" with a preview, cost, capacity change, dates and effect on match days. | Ground · Facilities (by category, with levels and condition) · Compliance |
| **Club estate** | The **estate map** (section 3.2) with zoom and pan. | The selected tile or building: owner, value, zoning, planning. Buy, build, demolish. | Map · Land (owned and for sale, as a list) · Buildings |
| **Training centre** | A picture of the site (the same tile renderer, smaller), plus facility cards: pitches, gym, medical, analysis and the rest, each with level, condition, staffing and use. | The selected facility: upgrade, refurbish, effects, and the capacity used (players ÷ capacity). | Facilities · Capacity · Staffing |
| **Youth academy** | As above, for academy facilities, plus academy rating, recruitment reach on a regional map, intake history and compliance with the academy standard. | The selected facility or standard. | Facilities · Recruitment · Standards |
| **Construction and planning** | A timeline (Gantt-style) of projects by stage, with locks and dependencies. | The selected project: stage, contractor, budget and spent, payments, forecast, risks. Actions: suspend, cancel, change contractor (while tendering). | Projects · Planning · Contractors · Financing |

**Progressive disclosure.** Each page opens on the picture and a few numbers; details live in the panel and the pills. Nothing needs long scrolling at 1,280×800.

### 3.1 The stadium drawing

A custom control (`StadiumCanvas`) that draws the ground from above using Avalonia's `DrawingContext`. It works from a plain description built by the view-model, so tests can check that description without pixels.

- **The pitch** with its surface (grass stripes, hybrid, artificial) and the club's colours on the advertising boards.
- **Each stand** as layered bands from pitch to back: terrace (stepped lines), seated (rows), safe standing, premium and boxes (a glass strip), accessible platforms. Tiers stack outward.
  - Roof: shown as a translucent overlay, its shape by kind (cantilever, propped, partial).
  - Floodlights: pylons or roof-mounted.
  - Video screens: drawn on the stand they're mounted on.
- **Corners** are empty ground, a terrace or a curved infill.
- **Status:** scaffolding hatching for parts being built, grey for closed parts, a red outline for parts failing compliance.
- **Proposed view:** the finished project is drawn in a lighter shade, with the changed numbers beside it.
- **Scale:** a non-league ground of three thin terraces and an empty side looks small and patchy. A 60,000-seat bowl looks like one.
- **Clicking** a band selects that section; clicking a stand label selects the stand.

### 3.2 The estate map

- A custom control (`EstateMap`) that draws only the visible tiles, with zoom (fit, 1×, 2×, 4×) and pan by dragging or with the arrow keys.
- **Top-down first**, colour-coded by land use, with simple shapes for buildings and the stadium in the middle. Isometric is a later option; the data doesn't change.
- **Overlays:** ownership, for sale, zoning, value (heat), planning, road access.
- **Placing a building:** pick it from the catalogue, and a ghost footprint follows the pointer. It turns green or red with the reason ("needs road access", "2 tiles not owned", "protected land"). R rotates it.
- **Tooltips** on every tile: owner, value, zoning, terrain.
- **Keyboard:** every action has a keyboard path, for accessibility.

### 3.3 The estate (as built in phase 3)

- **3a, the map (4a8395c).** Each club has a generated 50×50 estate, rebuilt from the world seed, the club and its *setting* (City, Town, New town, Rural). Only the setting and the generator version are saved, in the `estate` table (save format 9). The ground is 10×8 in the middle, with a ring road, roads out to the edges, a street grid spaced by setting, sometimes a river or a railway, and plots of up to 4×4 squares. Each plot has a use (houses, shops, industry, open land, woodland, park), may be for sale, may be protected, and has a seller's reserve of 85–100%. The Estate page draws it with `EstateCanvas`: zoom ×1/×2/×4, drag or arrow keys to pan, click to pick, tooltips, and use, ownership and value overlays.
- **3d, land value (ea3b940).** A square is worth a division base (£120k, £50k, £20k, £10k) × setting × use × neighbours (±8%) × nearness to the ground (up to +60% next to it) × road access (×1.15 with, ×0.8 without) × the land market. The market is a seeded seven-year wave of ±15%. The asking price is value × 1.1; the least the seller takes is asking × reserve.
- **3b, buying land (861cc83).** Offer 100%, 95%, 90% or 85% of the asking price. Below the seller's least it's refused and the seller won't talk for 60 days. Above the manager's authority the board decides. Paid at once as a `Land` finance line; held in `land` and `land_talk` (save format 10). Command `buy-land`.
- **3c, buildings (f0b6375).** Eight buildings in catalogue version 4 (`buildings`): club shop, car park, fan zone and bar, hotel, offices to let, training pitch, academy centre, community pitch, each with a size, cost, days, upkeep and modifier effects. Placed with a ghost on the map (green or red with the reason, R turns it, Esc cancels). It must be on owned, unprotected plots, clear of roads and other buildings; some need a road next to them, and some must be within a few squares of the ground. Building is a project (`StadiumWork.Building`) that runs alongside ground work, paid at once with board approval above authority. When it opens its effects join the facilities' modifier channels and its upkeep is paid monthly. Demolition costs a tenth of the build cost. Saved in `estate_building` (save format 11). Commands `build-on-estate` and `demolish`.
- **Not yet:** AI clubs buying land or building (phase 7b), selling land, buildings wearing out, planning permission (phase 5c), and revenue models per building (phase 6a; for now buildings use flat modifiers).

### 3.4 Training centre and academy (as built in phase 4)

- **Curves and the reference club (`ChannelCurve`).** The player channels (`training.*`, `medical.recovery`, `youth.*`) go through `cap × (1 − e^(−sum/cap))` and are measured against a second-division ground with its starting facilities, fully staffed. A club like that plays exactly as before; better facilities gain, worse lose. Each channel's facilities need their department head (first-team coach, head physio, head of youth development); without one they give 40%.
- **4a, the training centre (12c7590).** Six facilities of ten levels in two new categories, training and medical: training pitches (which set how many players can train at once), coaching and analysis, the players' building, gym, training-ground medical, sports science. Development speed, injury chance in the match engine (`homeInjuryRisk`/`awayInjuryRisk`) and lay-offs read them, floored at half the usual. A squad bigger than the pitches' capacity gets that share of the development effect. Training centre page (the Facilities page without the drawing) and an Overview recommendation when training is crowded. Catalogue v5, save v12 (every club gets its division's starting levels).
- **4b, the youth academy (043b9e7).** Six facilities in two more categories, academy and recruitment: academy pitches, academy coaching, academy building, youth scouting, education and welfare, boarding. Quality adds levels to every prospect; reach adds a chance of an extra prospect and of an exceptional one; retention keeps the intake's best prospect (potential 14+), who may otherwise join the best-rated academy in a higher division. Academy grades (Category 1–4, `academyGrades` in the catalogue) by facility levels and a head of youth; higher grades add prospects and lift the intake. Youth academy page with rating, grade, scouting reach and what the next grade needs. Catalogue v6, save v13.
- **4c, the training ground (b31be2e).** Nine of the twelve facilities have a `siteLimit`: the highest level there's room for at the stadium. Higher levels need the club's own training ground: £8m / £3m / £1.2m by division, 300 days, board approval above authority, £120k a year upkeep. The top two divisions start with one; AI clubs in them buy one when they have three times its cost. Catalogue v7, save v14 (`training_ground`).
- **Not yet:** the training ground as a place on a map (a second site, phase 7a), per-facility staff numbers, and balancing with the benchmark (7c).

---

## 4. Roadmap

The brief's seven phases. Each phase is several pull requests ("slices"), each playable and tested on its own. Estimates are in slices of about the size of S3c or M6a.

| Phase | Slices (in order) | Playable result | Size |
|---|---|---|---|
| **1. Navigation, overview, stadium drawing** | 1a migrations framework, catalogue loader and the infrastructure change log (8F-1) · 1b stand sections (terrace, seated, premium, boxes, accessible) with migration from M6a stands · 1c Infrastructure group, Overview page (only figures that are real by then) · 1d `StadiumCanvas` with Now / Proposed / Building and preview before committing · 1e floodlights, screens, pitch surface, exterior · 1f player records per club and season, and founding history (8B-1, 8B-2) | A ground you can see grow, section by section, with its history recorded from day one | 6 |
| **2. Stadium facilities, maintenance, compliance** | 2a facility catalogue for the stadium (seven categories) and the Facilities view · 2b modifiers wired into attendance, home edge, match-day income, operating costs · 2c monthly deterioration, maintenance budget, repairs, refurbishment, delegation to a head of operations · 2d compliance rules by division, warnings, grace periods, consequences (capacity cut, promotion refused, ground share) | Facilities that cost money and staff and make a difference; grounds that age | 4 |
| **3. Estate, land, building placement** | 3a generated 50×50 map, tile deltas, lazy generation, `EstateMap` control · 3b buying land: availability, asking price, negotiation, board approval · 3c placing multi-tile buildings: rotation, adjacency, demolition, redevelopment · 3d land value model (location, neighbours, access, economy) | Buy the land around the ground and build on it | 4 |
| **4. Training centre and academy** | 4a training facilities and the Training centre page: capacity, staffing, use, feeding development and injuries · 4b academy facilities, academy rating, recruitment reach, the academy standard, feeding intake and retention · 4c a separate training site | Training and academy investments that change player outcomes, without guarantees | 3 |
| **5. Construction, planning, contractors** | 5a project stages (Proposed → … → Completed, plus delayed, suspended, rejected, cancelled) replacing `FacilityProject`, with concurrent projects and site locks · 5b contractors and tendering: price, speed, reliability, quality, delays, overruns · 5c planning applications and appeals · 5d staged payments, dependencies, the Construction and planning page | Run several projects with real risk | 4 |
| **6. Commerce, transport, financing, community** | 6a revenue models for shop, hotel, restaurant, bar, museum, conference, offices, car parks (section 6.3) · 6b transport: car parks, bus interchange, station as a council partnership, with effects on attendance and congestion · 6c financing: construction loans, interest, naming rights, sponsors, grants, joint ventures, property sales, depreciation, asset value · 6d community: centres and pitches, engagement, long-term supporter and youth effects | Buildings that pay (or don't), and ways to fund them | 4 |
| **7. Relocation, AI, balance, performance** | 7a new-ground masterplan on a second site, finance, planning, build while playing on, inspection, move-in, old site kept, sold or redeveloped, ground sharing, supporter sentiment · 7b AI clubs' infrastructure strategies on the aggregate model · 7c balancing with the 20- and 50-season benchmarks · 7d performance: 50-season run with 100+ clubs within budget | The whole system across decades | 4 |

**Progress (17 December 2026):** phases 1 to 4 are built on the `feature/infrastructure` branch, which isn't merged yet. Phase 2 ended at slice 2d (ce96f48). Phase 3 was built in the order 3a, 3d, 3b, 3c and ended at f0b6375 (section 3.3). Phase 4 ended at b31be2e (section 3.4); it was committed without a build or test run.

**About 28 slices in all.** That's much more than M6 was planned as. It touches M2 (training and academy depth) and M3 (detail levels), so the order needs care:

- **Phases 1 to 3 need nothing else.** Start there.
- **Phase 4 can run before M2,** using today's simple training and intake hooks through the modifier channels. M2 then deepens training and the academy behind the same channels.
- **Phase 7's AI work and performance** are much easier after M3. Phase 7d can run alongside M3.

---

## 5. Migrations

- **Pull the migration framework forward from M1c into slice 1a.** Saves get a `schema_version`. Each version step is one class (`V1toV2 : Migration`) that runs on load, in a transaction, on a copy; the original file is never changed. The column checks used so far (kits, M6a's tiers and roofs) become migration steps.
- **Golden saves:** a save from each version is kept in `tests/golden/` and loaded by every later build in CI, with the hash and key figures checked.
- **Defaults for existing saves:**
  - Stands become sections: an M6a stand with *n* seats becomes one seated section per tier, with capacity unchanged.
  - Every existing club gets an estate seed and owns the tiles under its ground; everything else is generated.
  - Facilities start at the level the club's division and reputation suggest, with the condition its stands have.
  - `FacilityProject` rows become `Project` rows at the Construction stage, or Completed, with their payments already made.
  - Compliance warnings that would apply from the start get a grace period of one season.
- **Catalogue changes** use key aliases. A removed key maps to its replacement, or is demolished with a refund note in the inbox.

---

## 6. Balance

### 6.1 Rules of thumb

- **Demand limits income.** Seats earn only when people fill them. Capacity above demand costs upkeep and earns nothing, so a bigger ground is a bet on growth.
- **Every benefit has a running cost.** Each facility has upkeep, operating cost and staff. Unstaffed or neglected facilities give a fraction of their effect.
- **Diminishing returns** on every channel. The best clubs differ by small margins.
- **Uncertainty:** returns are shown as a range ("£180k–£420k a year, estimate"), never as a promise. Occupancy, planning, delays and overruns use seeded random draws, so a replay gives the same outcome.

### 6.2 Strategies that should all work

Youth-led, commercial, stadium-led, community, prudent, and elite performance. The benchmark runs AI clubs with each strategy. Over 20 seasons, each should finish within a band of the others on a combined score (results, finances, reputation), with none ahead in every way.

### 6.3 Revenue model (commercial buildings)

Income per period = capacity × occupancy × price × the club's commercial modifier, where:
- **occupancy** depends on demand: local population (from the map's location type), reputation, attendance, transport access and the economy index, with saturation when the same kind of building is repeated;
- **price** scales by division.

Costs are upkeep + operating + staff. Hotels and conference centres earn outside match days too, so they suit big clubs in cities. Shops earn mostly on match days.

### 6.4 Calibration

Start from the placeholder figures on [[Club Grounds and Footprint|Club-Grounds-and-Footprint]]. Calibrate with the benchmark:
- payback times land in the stated ranges for an average club in each division;
- no club goes bankrupt from building;
- infrastructure spending becomes the money sink M1a needs ("clubs only get richer").

---

## 7. Testing

| Kind | What |
|---|---|
| Unit | Capacity from sections; modifier curves; land value; placement checks (ownership, footprint, rotation, adjacency, zoning, access); revenue model; deterioration; compliance rules. |
| Acceptance (Given/When/Then, new AC block) | Each phase adds criteria, for example "a facility without staff gives at most 40% of its effect" or "a cancelled project refunds only unspent stages". |
| Money | Every scheduled payment posts once (replay a day twice; the ledger refuses). Cancelling, suspending and overruns keep spent ≤ budget + agreed overrun. Balance and ledger always agree. |
| Saves | Round trip (hash plus field-by-field compare) with projects at every stage. Golden saves from every version. Migration from M6a and from pre-M6a saves. |
| Replay | A career with land purchases, concurrent projects and a cancellation replays to the same hash. |
| AI | 20 seasons: AI clubs build, none goes bankrupt from building, richer clubs have more, and every strategy is used. |
| Performance | The 20-season benchmark stays within budget. A new 50-season run with 100+ clubs. A tile-processing counter proves no daily full-map scans. |
| Views | Headless snapshots of every new page; the drawing description tested without pixels; binding warnings fail the build, as now. |
| Relocation | Build a new ground while playing at the old one; move in after inspection; the old site is sold or redeveloped; history keeps both grounds. |

Coverage minimums stay at 90% of lines and 85% of branches.

---

## 8. Risks and dependencies

| Risk | Mitigation |
|---|---|
| **Scope:** about 28 slices, larger than M1 to M5 put together. | Phases ship one at a time; each is worth playing on its own. Review the plan after Phase 3. |
| Overlap with M2 (training, academy) and M3 (detail levels). | Modifier channels decouple them; Phase 7 work can wait for M3. |
| Too much to manage (hundreds of facilities). | Delegation to a head of operations, automatic maintenance budgets, recommendations on the overview, and progressive disclosure. |
| Balance: one strategy dominates, or money runs away. | Strategy benchmark, diminishing returns, running costs on everything. |
| Save size and speed with 2,500 tiles per club. | Store only tile changes; aggregates for AI clubs; scheduled processing. The benchmark tracks save size per season. |
| Determinism with many random events (delays, planning, occupancy). | One named random stream per project, application and building; the world hash covers every new field. |
| Drawing performance in Avalonia. | Draw only visible tiles; cache static layers; redraw only what changed. |
| Catalogue changes breaking saves. | Versioned catalogue, key aliases, golden saves. |
| Real-world look-alikes (named contractors, real stadiums). | Everything is fictional and generated. |

### Decisions (settled 16 December 2026)

The product owner asked for the recommendations to be taken:

1. **Scope is agreed.** About 29 slices for Phases 1–7, then [[Phase 8|Heritage-and-Legacy-Design]]. Phases 1–3 come before M1's release work.
2. **The drawing is top-down first.** Isometric is a later option on the same data.
3. **The migration framework moves from M1c into slice 1a.**
4. **AI clubs keep an aggregate estate** until someone opens their map.
