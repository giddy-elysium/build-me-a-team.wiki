# Grounds and Calendar 2.0: design and plan

This page answers the brief *Major Game Enhancement: Football Club Infrastructure, Estate Development and Calendar 2.0* (December 2026). The brief asks for the Grounds screens (Overview, Stadium, Facilities, Training centre, Youth academy, Estate, Ground rules, History) and the Calendar to become illustrated, interactive places rather than tables and cards. All of the simulation underneath must keep working.

It covers the brief's Phase 1:
- an audit of what exists, what can be reused and what is wrong today;
- the architecture for the shared renderer, campuses, town and calendar;
- how the work fits the existing roadmap ([[Infrastructure Design|Infrastructure-Design]] Phases 5–7 and [[Heritage and Legacy Design|Heritage-and-Legacy-Design]] Phase 8);
- the plan in slices, with acceptance criteria;
- the decisions that need the owner.

Status: **proposed, not yet agreed.** Nothing on this page has been built.

---

## 1. Audit

State of the branch `feature/infrastructure` at commit bcffb49: infrastructure Phases 1–4 built, 330 tests passing, saves at format 14, catalogue version 7.

### 1.1 What exists and is kept

| Area | What is there | Kept as |
|---|---|---|
| **Stadium art** | `StadiumPainter` (about 1,800 lines, Desktop). A procedural 2.5D painter that draws stands, tiers, roofs, corners, floodlights, screens, exterior, pitch, surroundings and facility details into a cached bitmap (`StadiumCanvas`). It has four looks (Tycoon, Architect's model, Heritage, Matchday), hit-testing on the drawn outlines, and pins. | The visual benchmark. Its drawing primitives become the shared kit (section 2.1). Its output doesn't change. |
| **Stadium rules** | Stands with sections from the catalogue, capacity, atmosphere, quotes, board approval and spending authority, projects with end dates, monthly upkeep, the `InfraChange` log and `Stadium.AsOf` for past states. | Unchanged. The new project lifecycle (section 2.5) wraps `FacilityProject`; it doesn't replace it. |
| **Facilities** | 52 facilities, each with 10 levels, in 11 categories: the 7 stadium categories, training, medical, academy and recruitment. Per level: cost, days, upkeep, staff, lifespan, capacity, prerequisites and effects. Also wear, repair, refurbishment, care levels and AI upgrades. | Unchanged. The visual stages are derived from these levels; there is no second progression. |
| **Effects** | `FacilityEffects` and `ChannelCurve`: modifier channels with diminishing returns, measured against a second-division reference club, with a staffing factor. Training feeds development, injuries and recovery; the academy feeds intake quality, reach and retention. | Unchanged. New buildings feed the same channels. |
| **Training ground** | The club's own training ground (4c): a date, a site limit per facility, and its cost and upkeep. | Becomes the *senior campus site* (section 2.3). |
| **Estate** | A generated 50×50 map (seed, club, setting), plots with use, for-sale, protected and reserve; land value and market; buying land with the board's approval; 8 buildings placed with a ghost, with rotation, demolition and upkeep. | The land model, value and market are kept. Its rendering is replaced (section 2.4), and the building catalogue grows. |
| **Ground rules** | 24 rules by division, monthly checks, grace periods, capacity cuts, fines, ground sharing, refused promotion. | Kept. Their texts become generated (section 1.2, D3). |
| **History** | The Overview's History tab: season rows (capacity, crowd, gate) and milestones from `InfraChange` and `HeritageItem`. | The data is kept and extended with season snapshots (section 2.6). |
| **Calendar** | `CalendarEvents.Between`: a computed (never stored) list of matches, decisions, project ends and fixed season dates, shown as a weekly list. | The idea of events computed from game state is kept. The model gains categories, links and views (section 2.7). |
| **Saves** | SQLite with numbered migrations (v1 to v14), golden saves in tests, a world hash, and a reflection-based world comparer. | Every new state gets a migration. Old saves keep loading. |

### 1.2 Defects found

These are fixed in slice G0 before anything new is built.

| # | Where | What's wrong |
|---|---|---|
| D1 | Estate page | `EstateCanvas` sizes the map to the **smaller** of its width and height, and the map sits in a card beside a 340-pixel panel. So it's a small square with empty space around it, as the brief says. |
| D2 | Calendar | Every project that isn't a facility is listed as "{side} Stand expansion finishes", with "N new seats". A roof, floodlights, a screen or an exterior shows "0 new seats". Estate buildings and the training ground are titled "Facility work finishes". |
| D3 | Ground rules | The capacity rules for divisions 1 and 2 say "At least 15,000 seats" and "7,000 seats", but enforcement counts **every place, terraces included**. The rule titles are hand-written and can drift from their numbers. For example, "Accessible seating and access" is met by an accessibility level called "Audio commentary". |
| D4 | Facilities page | The same stadium drawing heads every category, including categories with nothing visible in it (the brief's point in section 8). |
| D5 | Training centre and Youth academy | They are the Facilities page without its drawing: lists only. |
| D6 | Calendar | It shows a week at a time; there are no month, season or agenda views, no filters and no links. |
| D7 | Balance | The 20-season benchmark: no club goes into debt, the lowest balance grows to about £18m, and top-division first-team ability rises from 14.6 to 16.8. Infrastructure isn't yet the money sink it should be. (This is for the balancing phase; it's noted here because the brief warns against "unlimited money-generation exploits".) |

### 1.3 Gaps between the brief and today

| Brief asks for | Today | Gap |
|---|---|---|
| Training and academy campuses with plots, pitches you can see, and buildings that change with level | Levels, effects and a training-ground flag; no layout | New: campus layouts, plots, building sprites by stage, construction stages |
| Estate as an illustrated town, filling the screen, with minimap, overlays and multi-plot selection | Top-down coloured squares, 3 overlays, single-plot selection | New renderer and interaction. The land model stays. |
| About 40 estate building types, upgrades and revenue models | 8 types, flat effects | Catalogue growth, upgrade chains, a revenue model (this is Infrastructure 6a/6b) |
| A unified project lifecycle, scheduling and a portfolio | Projects are in progress, complete or rejected; they start at once | This is Infrastructure 5a and 5d |
| Interiors and cutaways, facility cards | None | New art and a new card view |
| History with a trophy cabinet, legends and charts | Season rows and milestones | Partly Heritage 8B and 8F |
| Calendar 2.0 | A weekly list | New |
| Board meetings, sponsorship, season tickets, youth and reserve fixtures, international fixtures | **These systems don't exist** | The calendar shows only what exists. New systems come with their own milestones (M2, M4, Heritage 8C), not with the calendar. |

---

## 2. Architecture

### 2.1 One illustration kit: `Iso` (Desktop)

All new art is drawn the way the stadium is: **procedural vector drawing** into cached bitmaps.

- No sprite sheets or image files. Everything stays sharp at any zoom, and club colours and condition can be applied when drawing.
- The stadium painter is split into a shared kit, `Clubhouse.Desktop.Iso`, with:
  - **Projection:** 2:1 isometric, one tile is 64×32 pixels at zoom 1, matching the stadium's angle and light direction.
  - **Primitives:** boxes, gable, hip and flat roofs, windows, doors, awnings, glazing, fences, hedges, trees (three kinds, in season colours), lamp posts, cars, vans, buses, people, pitches (with markings, all-weather, indoor), scaffolding, cranes, hoardings and foundations.
  - **Palette and look:** the four stadium looks apply to everything (Tycoon, Architect's model, Heritage, Matchday). Club colours are applied to roofs, signs and seats.
  - **Painter's-order sorting:** by tile depth, with selection outlines and hit-testing reused from `StadiumCanvas`.
- A building is a **`BuildingArt` definition** (App, data only): footprint, a list of stages, and for each stage the parts that make it up. Examples: "brick box 3×2, two floors, hip roof, glazing on the front, sign" or "prefab cabin with a flat roof". It also says how it draws while under construction (foundations, then frame with scaffolding, then cladding) and how condition shows (worn: faded paint and patched roofs).
- Art definitions live in a JSON file next to the catalogue (`Content/art.json`), checked like the catalogue, so adding a building doesn't mean new drawing code.
- **Performance:** the town map is drawn in 8×8-tile chunks, each cached as a bitmap per zoom level and redrawn only when something in it changes. Only visible chunks are drawn. Budget: under 8 ms a frame when panning at 1080p, and under 150 ms to redraw a chunk.

### 2.2 Visual stages derived from levels

Every facility already has 10 levels. Each level is assigned to a visual stage in the art definition, for example:

| Levels | Stage | Example: gym |
|---|---|---|
| 1–2 | Makeshift | Weights in a prefab cabin |
| 3–4 | Basic | Small brick gym |
| 5–6 | Established | Two-storey conditioning centre |
| 7–8 | Professional | Glazed performance gym with a running track |
| 9–10 | Elite | A wing of the multi-storey performance centre |

A stage change alters the outside of the building. A level change within a stage changes details (equipment seen through glass, signs, landscaping, extensions). This is the brief's "minor upgrades change details, major upgrades change the building".

### 2.3 Campuses: sites, plots and pitches

- A **site** is a place where the club has buildings: the stadium (exists), the **senior campus**, and the **academy campus**.
  - A campus is either **at the stadium** (on the club's estate land; space shared with the estate and limited by the site limits from 4c) or **its own ground** (the training ground from 4c, which becomes a site with its own layout).
  - The two campuses may share one site. The brief's "shared location shows in land and space": they then split the site's plots.
- A campus has a **layout template** by size: small (one pitch and a clubhouse), standard, or large (up to **8 full-size pitches**, plus small-sided areas for the academy). Each template is a fixed set of named **plots**: building plots, pitch plots, a car park plot, and landscaping. Plots are typed (building or pitch) and sized (small, medium or large).
- A facility is **placed on a plot** when it is first built. The player picks the plot from those that suit it, and a preview shows it there before they commit.
  - Placement is saved as a new table, `campus_plot(club, site, plot, facility)`.
  - Facilities that existed before (every club in an old save) are placed automatically by a fixed rule, in the migration.
- **Pitches you can see:** the number of pitches drawn comes from the pitch facility's level, using its existing capacity: for example 1 pitch at level 1 up to 8 at level 10. The rule is in the art data; the facility level is the only state.
- The **construction stages** of a building come from its project's progress (start to end date). Nothing new is stored.

### 2.4 The estate as a town

- The 50×50 land model stays the authority: uses, plots, ownership, value and market. The renderer turns each plot's use into buildings: terraces and semis, flats, shop rows, sheds and works, parks, woods, water, roads with markings and junctions, rail with a station.
  - A use's buildings are chosen by a seeded stream per plot, so the town is the same every time it's drawn and needs nothing saved.
- New landmark kinds join the generator: schools, a station, bus stops. Existing saves get them by regenerating (map generator version 2, migration v15 records it).
- **The stadium on the map** is the club's real ground, drawn by the stadium painter at map scale. The campuses and the club's buildings are drawn from their art definitions.
- **Interaction:**
  - The map fills the page.
  - Smooth zoom (wheel, pinch, + and −) from district level to street level.
  - Drag to pan, recentre on the ground, a full-screen mode, and a minimap.
  - A grid that can be shown or hidden.
  - Select several adjacent plots (shift-click or drag).
  - Search and filter.
  - Rotation and placement previews, from 3c.
- **Overlays:** the illustrated view is the default. Others: ownership, for sale, land value, building suitability, transport, commercial potential, match-day footfall, planning restrictions, and club infrastructure. Overlays that need new data, such as footfall, transport and planning, arrive with the slices that add that data.

### 2.5 One project lifecycle

This is Infrastructure 5a and 5d, brought forward because the campuses, the estate and the calendar all need it.

- **States:** Proposed → Awaiting approval → Approved → Scheduled → Under construction → Completed, plus Delayed and Cancelled.
- **Stored:** the existing `FacilityProject` gains a status, a planned start date and a stage. Old saves map *in progress* to *under construction* and *rejected* to *cancelled*.
- **Proposals cost nothing.** Money is committed at approval and paid in stages: a deposit, monthly stages, and the rest at completion. This is the money sink the benchmark lacks (D7).
- **Scheduling:** work can be set to start on a date, such as the close season.
- **Masterplan:** a set of proposals considered together, with their combined cost and the capacity lost during works.
- **Portfolio page:** every project across the stadium, campuses and estate.

### 2.6 History snapshots

- At each season's end, one row per club is stored in `season_snapshot`: capacity, average crowd, reputation, infrastructure value, training rating, academy rating, revenue, and the facility levels as a compact string.
- From these the History page draws its charts, and the stadium and campuses can be **drawn as they were** in any past season. This is Heritage 8F-1 and 8F-2.
- Size: one row per club per season, about 50 bytes.

### 2.7 Calendar 2.0

- `CalendarEvent` gains:
  - a **category**: match, transfer and contract, infrastructure, club and board, finance, medical, youth, or season;
  - a **link** to where it opens (the fixture, the decision, the project, the player);
  - an **urgency**, and whether it **stops play**.
- Events are still computed from game state, never stored. Each system contributes its own event provider:
  - fixtures;
  - decisions;
  - projects;
  - contracts and loans ending;
  - injury returns (from `InjuredUntil`);
  - transfer windows and deadline day;
  - the youth intake;
  - ground-rule deadlines;
  - academy grade reviews (yearly, when grades are checked);
  - monthly finance;
  - maintenance.
- **Views:**
  - month (the default; seven columns, Monday to Sunday);
  - week;
  - day;
  - season (one strip per month);
  - agenda;
  - a project timeline (Gantt).
- Filters and presets.
- A detail panel that opens the linked screen.
- **"Continue to this date"** runs the existing day loop up to the chosen date. It stops at decisions, matches and anything set as a stopping point. Unanswered decisions are listed first, and nothing that must be answered is skipped.

---

## 3. How this fits the roadmap

| Existing plan | What happens to it |
|---|---|
| Infrastructure **5a** (project stages) and **5d** (staged payments, the Construction page) | **Brought into this plan** as G2 and G9 (section 2.5). |
| Infrastructure **5b** (contractors) and **5c** (planning) | Stay where they are, after this plan. They plug into the lifecycle (*Awaiting approval* gains a planning step; tenders come before *Scheduled*). |
| Infrastructure **6a** (revenue models) and **6b** (transport) | **6a is brought in** with the estate's new buildings (G7). Commercial income needs demand and utilisation, as the brief asks, so there's no money exploit. 6b stays, with the transport overlay arriving when it does. |
| Infrastructure **6c** (financing), **6d** (community) and **7** (relocation, AI, balance, performance) | Unchanged, after this plan. |
| Heritage **8F** (change log, timeline) | **8F-1 and 8F-2 are brought in** as G10 (season snapshots, the history page, charts, drawing past states). 8F-3 (manager's legacy) and the rest of Phase 8 stay. |
| Heritage **8B** (legends, trophy cabinet) | The trophy cabinet uses honours that exist today. Legends wait for 8B. |
| M2 (department depth), M4 (cups, youth and reserve football) | The calendar shows youth, reserve and cup fixtures when those exist. None are invented here. |

---

## 4. Plan

Slices are about the size of the Phase 4 slices. Acceptance criteria are numbered from AC-120.

### G0 Fixes (1 slice)

Fix D1–D3:
- the estate map fills its space;
- calendar project events get the right titles;
- ground-rule texts are generated from the rule data and the counted quantity ("places", or "seats" if only seats count).

**AC-120** Given a roof under construction, its calendar event says "Roof on the West Stand finishes", with no seat count.
**AC-121** Given any ground rule, its displayed title states the same threshold and quantity that enforcement checks.

### G1 Art direction (1 slice, design only)

Concept boards on the design canvas, drawn by the same JS renderer the stadium came from, in the four looks:
- the senior campus at small, standard and elite stages;
- the academy campus at grades 4 and 1;
- a town district at two zooms;
- three facility cards and two interiors (press room at basic and elite);
- the calendar's month view.

**The owner picks before anything is ported.** This is how the stadium art was chosen.

### G2 The project lifecycle (2 slices)

- G2a: states, proposals, scheduled start, staged payments, cancelling (refunds only unspent stages), and migration v15.
- G2b: the Projects portfolio page, and construction stages derived from progress.

**AC-122** Given an approved £2m project with a deposit and monthly stages, the club's balance falls stage by stage, never by more than the project's cost, and the ledger refuses a stage posted twice.
**AC-123** Given a project scheduled for 1 June, nothing is paid and no capacity closes before 1 June.

### G3 The illustration kit (2 slices)

- G3a: split the `Iso` kit out of `StadiumPainter`. The stadium's output is unchanged (pixel-compared against the current painter at fixed seeds).
- G3b: `art.json` with its checks, building stages, construction stages, condition looks, club colours, and chunked caching.

**AC-124** Given the same ground and look, the stadium drawn through the kit matches the current painter pixel for pixel.

### G4 Senior campus (3 slices)

- G4a: sites, layout templates, plots, and placement (`campus_plot`, migration). Existing facilities are placed automatically.
- G4b: the Training centre page as a campus, with click-to-select buildings and plots, a side panel with everything the brief lists, previews, and construction drawn in stages.
- G4c: pitches by level (up to 8), and an all-weather pitch and indoor arena. The latter are new facilities or levels in the catalogue, with effects that use the existing channels.

**AC-125** Given a pitch facility at level 10, eight full-size pitches are drawn; at level 1, one.
**AC-126** Given a gym upgrade from level 4 to 5, the gym's outside changes (a new stage). From 5 to 6, it doesn't, but a detail does.

### G5 Academy campus (2 slices)

- G5a: an academy campus with its own layout, shared plots when on the same site, small-sided areas, and a mini-stadium at the top grade. Five visual stages, taken from the academy grade and levels.
- G5b: the grade roadmap. For the current and next grade: requirements met and missing, cost and time to close the gap, and benefits. A missing requirement links to its building.

**AC-127** Given a Category 3 academy two upgrades short of Category 2, the roadmap lists exactly those two, with their combined cost and the latest completion date, and clicking one selects that building.

### G6 The town (3 slices)

- G6a: the town renderer (generator version 2: schools, a station, bus stops), the club's ground and campuses on the map, and chunked drawing.
- G6b: interaction: full screen, minimap, smooth zoom, multi-plot selection, search and filters, recentring.
- G6c: the overlays (ownership, sale, value, suitability, commercial potential, club infrastructure) and the plot panel (what the brief lists).

**AC-128** Given a 50×50 estate with 300 buildings, panning at 1080p stays under 8 ms a frame after the first draw.
**AC-129** Given the same seed, the town draws the same buildings every time and on every machine.

### G7 Estate developments (3 slices)

- G7a: the catalogue grows to the brief's commercial, supporter and sustainability buildings, with upgrade chains (shop → megastore, car park → multi-storey, fan zone → village, hotel tiers), each with its own art.
- G7b: the revenue model (Infrastructure 6a):

  > income = capacity × occupancy × price × the commercial factor

  Occupancy depends on demand (reputation, crowds, setting, access), and repeating a building saturates it. Costs include operating costs and staff. A building can run at a loss, and the Overview says so.
- G7c: football-operations buildings on the estate (a campus placed on estate land, reserve ground, scouting HQ, accommodation). Transport buildings that need outside approval wait for 6b, apart from surface car parks.

**AC-130** Given ten club shops in one town, the tenth earns less than the first.
**AC-131** Given a hotel at a third-division club in a rural setting, it can run at a loss.

### G8 Stadium and facilities (3 slices)

- G8a: stadium overlays and labels, a before-and-after compare for any proposal, and construction stages drawn.
- G8b: facility cards (an illustration per facility and stage), a card or table view, sorting and filters, and current-against-proposed comparisons.
- G8c: interiors and cutaways for about 10 rooms in the stands, each in three stages.

### G9 Masterplan and timeline (1 slice)

Masterplan proposals considered together, and the project timeline (Gantt) with overlaps and capacity lost during works.

**AC-132** Given two proposals that close the same stand, the masterplan shows the overlap and the combined capacity lost by month.

### G10 Overview, history and compliance (3 slices)

- G10a: the Overview as a headquarters: illustrated panels, the financial summary, and recommendations that each say why and link to their screen.
- G10b: season snapshots (migration), the History page (timeline, trophy cabinet from honours, charts), and drawing past states.
- G10c: Ground rules as a licensing dashboard: now against the next division, inspection dates, actions and links.

**AC-133** Given 10 played seasons, the history charts show 10 points from saved snapshots, and the ground drawn for season 3 has that season's recorded capacity.

### G11 Calendar 2.0 (3 slices; independent of G2–G10 except the timeline)

- G11a: the event model, categories, providers for every existing system, and links.
- G11b: month, week, day, season and agenda views; filters and presets; the detail panel.
- G11c: Continue to a date, stopping points, and warnings for unresolved decisions.

**AC-134** Given a pending decision expiring on the 12th, continuing to the 20th stops on or before the 12th and names the decision.
**AC-135** Given every event shown, clicking it opens the screen its link names.

### G12 Integration, balance, performance (2 slices)

- Benchmarks for 20 and 50 seasons, with staged payments and revenue models in place.
- Infrastructure becomes a money sink, and no club goes bankrupt from building (D7).
- The frame budget is checked.
- A save from every format still loads.

### Size and order

**About 32 slices.** The order: G0 → G1 → G2 → G3 → G4 → G5 → G6 → G7 → G8 → G9 → G10 → G12, with **G11 (Calendar) able to run at any point after G0.** It doesn't need the art.

---

## 5. Decisions for the owner

| # | Decision | Recommendation |
|---|---|---|
| Q1 | Approve this plan as the next work, ahead of Infrastructure 5b/5c, 6c/6d and 7, with 5a/5d, 6a and 8F-1/8F-2 brought in as above? | Yes. |
| Q2 | Art: concept boards on the canvas first (G1), chosen before porting, as with the stadium? | Yes. Thirty slices of art built on an unchosen direction is the biggest risk here. |
| Q3 | Isometric town (matching the stadium) rather than an illustrated top-down town? | Isometric, as the brief asks. It costs more drawing work and needs chunked rendering (section 2.1). |
| Q4 | Calendar 2.0 first, or after the Grounds work? | First, straight after G0 while G1's art is chosen. It's useful at once, needs no art, and its timeline view waits for G2. |
| Q5 | Merge `feature/infrastructure` (Phases 1–4, about 20 slices, saves at v14) into `main` before starting? | Yes: open a pull request now. The branch is fully tested. This work is large enough to deserve a clean starting point. |
| Q6 | Events for systems that don't exist yet (board meetings, sponsorship, season tickets, youth and reserve fixtures)? | Leave them out until their systems exist, as the brief itself says ("only display events supported by existing simulation data"). |

---

## 6. Risks

| Risk | Mitigation |
|---|---|
| Art volume: about 40 building kinds × 5 stages × 4 looks. | Stages are made of shared parts (section 2.1). Looks are palettes, not redraws. Buildings come in batches, each batch choosable on the canvas. |
| Performance of a drawn town. | Chunk caching, drawing only what is visible, level of detail by zoom (blocks of colour at district level), and a frame budget in tests. |
| Save growth. | Campus placement is about 30 rows a club, and snapshots about 50 bytes a club a season. The town and building art are derived, never stored. |
| A money exploit from commercial buildings. | Saturation, demand-bound occupancy, operating costs, and the benchmark's bankruptcy and richness checks. |
| The redesign breaking existing screens or tests. | Every slice keeps the existing tests green, and the stadium's output is pixel-checked (AC-124). |
