# Heritage and Legacy Design (Phase 8)

**Status:** proposed. **Builds on:** [[Infrastructure Design|Infrastructure-Design]] (Phases 1–7). **Comes after:** Phases 1–7, and parts of M2, M4 and M5 (see section 3).

Phase 8 turns the infrastructure game into a club's identity and history: names and colours, naming rights, a museum, legends and statues, events and hosting bids, supporter culture and consultation, masterplans, a visual history, the manager's legacy, a property portfolio, the community, and a town that changes around the ground.

The brief asks for eight things before implementation. They are the sections of this page.

---

## 1. Audit: where Phases 1–7 stand

**Phases 1–7 are designed, not built.** Only the stadium model is in code (M6a, [PR #21](https://github.com/giddy-elysium/build-me-a-team/pull/21)). Phase 8 can't start until the phases it stands on exist, so this page plans Phase 8 against the *designed* Phases 1–7 and marks what each part waits for.

| Phase | State | What Phase 8 needs from it |
|---|---|---|
| 1 Stadium drawing, sections | Designed; M6a model built | The drawing (for colours, names, banners, history views); sections (for singing, family and away areas) |
| 2 Facilities, maintenance, compliance | Designed | Facility catalogue (museum, media, security levels for hosting bids) |
| 3 Estate, land, placement | Designed | The map (statues, gardens, plazas, masterplan blueprints, a changing town) |
| 4 Training, academy | Designed | Sites to name; academy graduates for legends |
| 5 Construction, planning, contractors | Designed | Project dependencies (masterplans); planning (consultation) |
| 6 Commerce, transport, financing, community | Designed | Revenue models (museum, events); financing (naming rights is a financing kind); community programmes |
| 7 Relocation, AI, balance | Designed | Relocation (consultation, history across grounds); the AI infrastructure model |

## 2. What exists today that Phase 8 reuses

| Need | Existing system | Gap |
|---|---|---|
| Trophies and titles | `World.Honours` (season, competition, club, kind) | Only league titles, promotion and relegation: **no cups** until M4, no continental trophies until M5 |
| Historic seasons | `World.SeasonRecords` (final table, top scorer) | Fine as it is |
| Managers' spells | `World.Stints` (manager, club, start, end, why it ended) | Needs results per spell: matches, wins, honours |
| Historic transfers | `World.Transfers` (date, player, from, to, fee) | Fine as it is |
| Historic matches | Fixtures with event streams | Old seasons' events move to cold storage in M3; "historic" matches need marking so they stay |
| Player records | `Player.Apps`, `Player.Goals` | **Season only, reset each summer.** Career totals per club aren't kept. No assists, clean sheets or captaincy in the engine. |
| Supporter mood | Board confidence; attendance demand by reputation | **No supporter model**, rivalries, weather or ticket pricing |
| News and inbox | `World.News`, the career inbox with categories and "stops time" | Needs rate limiting and grouping for Phase 8's many stories |
| Board review | Weekly confidence: results, finances, objectives | Add an infrastructure and supporters component |
| Pre-game history | None: worlds start in 2026 with no past | **Needs a generated founding history** (section 4.2) |
| Money | Finance ledger, `Ledger.Run` exactly-once | Fine as it is |

## 3. Dependencies and risks

**Dependencies outside the infrastructure phases:**
- **M4 (cups):** cup trophies, cup finals to host, and derbies in the cup.
- **M5 (multiple nations):** continental trophies and finals, international matches, international academy sites.
- **M2 (departments):** supporter-facing commercial work and board meetings, which consultation uses.
- **M3 (scale):** cold history for 50–100 seasons.

**Without them, 8B and 8C ship with league-only trophies and domestic events,** and widen when M4 and M5 land. The data model already allows every competition kind.

| Risk | Mitigation |
|---|---|
| **Scope.** Phase 8 alone is about 24 slices, on top of 28 for Phases 1–7. | Ship in the brief's order, 8A to 8H. Each slice is playable. Review after 8C. |
| **History growth over 100 seasons.** | Store changes, not snapshots (section 5.4). Compact per-season player rows. Cold storage from M3. A save-size budget per season in the benchmark. |
| **Notification spam.** | A news budget per week, grouping ("three naming deals signed"), and importance thresholds. Tested. |
| **Sentiment systems that feel arbitrary.** | Every supporter reaction names its reasons (the consultation screen shows the groups' scores and why). |
| **Atmosphere bonuses that unbalance matches.** | Keep the total home edge in today's 1–3 point band. Atmosphere moves within the band, never beyond it. |
| **Performance:** events, groups and properties for every club. | Aggregates for AI clubs; scheduled updates (monthly, at season end, on the event's date); lazy history views. |
| **Real-world names** (sponsors, venues, events). | All generated: sponsor names from word lists, fictional events and bodies. |

---

## 4. Plan by sub-phase

Each sub-phase lists its slices, which earlier phase it waits for, its data and its acceptance criteria (numbered from AC-100). Sizes are in slices of about M6a's size.

### 8A Stadium identity and naming rights (3 slices; needs Phases 1, 3, 6)

- **8A-1 Names.** Name and rename the ground, each stand, each corner and each site. An `IdentityName` has the name, kind (traditional or commercial), date given and heritage weight (it grows with years held). The history keeps every name.
- **8A-2 Appearance.** Seat and exterior colours (default: the club's kit), a crest in the seating (a pattern on a stand's seats), banners and flags, entrance style, exterior style (brick, steel and glass, modern bowl), lighting, and landscaping.
  - Each is an item with an install cost and upkeep, drawn by the stadium drawing.
  - A stand built in 1998 keeps its 1998 style until it's rebuilt, so grounds become a patchwork over time.
- **8A-3 Naming rights.** A `NamingDeal` has: asset (ground, stand, site, building), sponsor (generated), years, yearly fee, upfront fee, bonuses (promotion, a title, a cup run), exclusivity, renewal window, break cost and name format (commercial only, or "Sponsor Park at Old Lane").
  - **Sponsors' offers** depend on reputation, division, attendance, market size (the map's location type), television exposure (division) and the last five seasons.
  - **Supporter reaction** grows with the heritage weight of the name being replaced; a combined name softens it.
  - Payments go through the finance ledger.
  - AI clubs take deals by need and stature.

**AC-100** Given a ground with a 60-year name, when a commercial-only name replaces it, then supporter satisfaction falls by more than under a combined name, and the reason names the heritage.
**AC-101** Given a deal with a promotion bonus, when the club is promoted, then the bonus is paid once, and the deal ends on its expiry date unless renewed.
**AC-102** Given an exclusive stadium deal, when a second sponsor bids for the ground's name, then it is refused while the deal runs.

### 8B Heritage and legends (4 slices; needs Phases 1, 3; better with M4)

- **8B-1 Records.** At each season end, one compact row per player per club: appearances, goals, starts, minutes and honours won. Clean sheets come from goalkeepers' match events (the engine knows who played in goal). Assists and captaincy wait for an engine change (M2 or the M1b match report); until then they're left out, not faked.
  - Records per club: top scorer, most appearances, biggest win, record crowd and record fee in and out.
  - All are kept up to date at season end, never recomputed from scratch.
- **8B-2 Founding history (before the game).** At generation each club gets a founding year, a few historic honours, past grounds, and a short list of historic players and managers (generated names, marked *before the save began*). Deterministic from the seed. The museum shows the two kinds of history apart.
- **8B-3 Museum.** An estate building with levels, from a trophy room to a visitor attraction. Its exhibits are chosen automatically from honours, records, legends and stadium milestones.
  - Visitor income = level × the club's history score × reputation × tourism (location type, hotels nearby) × access (transport), with diminishing returns. Match days add visitors.
  - Upkeep and staff as in the catalogue.
- **8B-4 Legends and commemorations.** A legend score per person per club: years, appearances, goals, clean sheets, honours, promotions, academy graduate, loyalty (years without asking to leave), popularity (from supporter satisfaction in their seasons) and hard times (service in relegation-threatened seasons).
  - Above a threshold, a person is **eligible**.
  - Commemorations: statue, memorial garden, named stand, pitch or building, exhibition, retired number, testimonial (an event, in 8C), Hall of Fame.
  - Statues and gardens are placed on the estate map and drawn.
  - The board and supporter groups give a view on big ones (a statue, renaming a stand). The player is scored as a manager too.

**AC-103** Given 200 appearances and 80 goals over 10 seasons at one club, when the season ends, then the player is eligible as a legend at that club and not at the clubs he played for briefly.
**AC-104** Given a museum, then every honour it shows matches `World.Honours`, and pre-game honours are marked as such.
**AC-105** Given a statue placed on a tile not owned by the club, then placing it fails with the reason.

### 8C Events and hosting (4 slices; needs Phases 2, 3, 5, 6; finals need M4/M5)

- **8C-1 Event calendar.** Events are in the same calendar as fixtures: concerts, other sports, charity and testimonial matches, conferences, markets, festivals, tours and conventions. Each has a date, setup and teardown days, expected crowd, tickets, rent, hospitality, security, staff, insurance and transport need.
  - **Conflicts:** no event within the setup window of a fixture; the council's noise and transport limits apply.
- **8C-2 Pitch wear.** An event damages the pitch by its kind, minus pitch protection (a facility), and recovers by surface, grow lights and days. Pitch quality is a modifier on passing and injuries, inside today's bounds. A concert two days before a match hurts; with protection and a week to recover, it doesn't.
- **8C-3 Offers.** Promoters offer events, by stature, capacity and location. The player accepts, declines or negotiates the rent. Risks include a low turnout, cancellation by weather (where weather exists), security incidents and supporter complaints.
- **8C-4 Hosting bids.** Governing bodies (generated) invite bids for cup semi-finals and finals, friendlies, youth tournaments and preseason tournaments; continental finals and international matches come with M5.
  - Each competition's requirements are configured.
  - Bids are scored on capacity, condition, pitch, security, media, hospitality, access, hotels nearby, transport, parking, reputation and experience. AI venues compete.
  - The player can commit to improvements to strengthen a bid. If they win, those become obligations with a deadline.
  - The decision arrives in the inbox.

**AC-106** Given a fixture on Saturday, when an event needing three setup days is offered for Thursday, then it can't be booked, and the reason names the fixture.
**AC-107** Given a concert two days before a match on grass without protection, then pitch quality on match day is lower than with protection and a seven-day gap.
**AC-108** Given two bids for a cup final, then the venue with the better score wins, the loser is told why, and the winner's obligations are recorded.

### 8D Supporter culture (3 slices; needs Phases 1, 2; better with M4 rivalries)

- **8D-1 Supporter groups.** Groups such as traditionalists, families, ultras and singing section, corporate, local community and away travellers. Each has a size, satisfaction and priorities: affordability, tradition, atmosphere, ambition, access and success.
  - Season-ticket holders and a waiting list.
  - Ticket prices become a club setting, with limits by division.
  - Away allocation and family, singing and safe-standing sections are tied to stand sections.
- **8D-2 Dynamic atmosphere.** Atmosphere is computed per match from the stand design (M6a), how full the ground is, closeness to the pitch (section kind), match importance, rivalry (a rivalry table: derbies by distance, plus rivalries that grow from repeated big matches), recent form, ticket prices, group satisfaction, away fans and weather (once there is weather).
  - It stays in the 1–3 point home-edge band.
  - The engine gets one small extra input: pressure on the away side's composure, bounded and tested.
- **8D-3 Consultation.** For relocation, renaming, demolishing historic stands, removing standing, big price rises, allocation changes, commercial redevelopment and heritage decisions.
  - Each group scores the proposal with reasons.
  - The player can proceed if authorised. Consequences: satisfaction, attendance demand, protests (news), board confidence, and lower takings for a while.

**AC-109** Given a derby with a full ground, then atmosphere is higher than in a mid-table match at the same ground, and the home edge never exceeds the band's cap.
**AC-110** Given a consultation on removing a terrace, then the traditionalist and singing groups oppose it with reasons, and going ahead lowers their satisfaction for at least a season.

### 8E Masterplans (2 slices; needs Phases 3, 5)

- **8E-1 Plan.** A `Masterplan` (5, 10, 15 or 20 years) holds land reservations, proposed buildings and stadium work with target years, phases and dependencies, and a cost estimate in today's money with a range.
  - Planning commits nothing.
  - Validation: ownership or a planned purchase, footprints, dependencies, and overlaps with existing or other planned work.
- **8E-2 Views and the board.** The estate map and the stadium drawing switch between *Now · Approved · Building · Masterplan · Projected finished*; planned buildings are drawn as blueprints.
  - Presenting the plan to the board gives its view (affordability, ambition) and can become a board objective.
  - Revising the plan keeps a version history.

**AC-111** Given a masterplan, then the club's balance and projects are unchanged until a phase is started.
**AC-112** Given a planned building that depends on a car park in a later phase, then validation flags the dependency.

### 8F History and managerial legacy (3 slices; needs Phases 1, 3; uses 8A, 8B)

- **8F-1 Change log.** Every change to the ground or estate (built, expanded, roofed, renamed, demolished, bought, sold, relocated, hosted) is stored as a dated change record. The state at any past date is rebuilt by replaying changes backward from today. Nothing is stored as an image. Season-end summaries of the key figures (capacity, crowd, land, value, training, academy, income, spending to date, debt) give the charts.
- **8F-2 Timeline view.** Pick a season and see the ground and estate drawn as they were, with "then and now" side by side (the start of your career and today).
- **8F-3 Manager's legacy.** Each manager has a legacy: trophies, promotions, capacity added, projects started and finished, land bought, academy graduates, income growth, club value growth, supporter growth, community investment, events won and finances. Projects are marked *started by you*, *inherited* or *finished after you left*. The legacy stays with the club's history after you leave. AI managers get the same record.

**AC-113** Given the change log, when the ground is rebuilt for any past season, then its capacity equals that season's recorded capacity.
**AC-114** Given a stand started by the previous manager and finished under the player, then it counts as inherited and finished, not as started by the player.

### 8G Property and regional development (3 slices; needs Phases 3, 6, 7)

- **8G-1 Portfolio.** Multiple sites (ground, training complex, academy campus, recruitment centres, city shops, hotels, community centres; international academies come with M5). Each is owned, leased or held in a partnership.
  - Location, cost, value, income, costs, maintenance, debt, use, profit and importance on one dashboard.
  - Buy, lease, sell and redevelop.
  - Values move with the regional model, and can fall.
- **8G-2 Community.** Programmes (football in the community, schools, jobs, charity, cheap tickets, local business, accessible sport, environment), each with a yearly cost. They feed reputation, loyalty, local recruitment and council relations slowly, through the `community.engagement` channel, with no immediate rewards.
- **8G-3 The changing town.** Each year the region (not the club) decides on new housing, shops, business openings and closures, transport schemes, land value shifts, population and planning rules. Each decision is a seeded draw weighted by the economy and the club's effect on the area. It changes access, demand and the land for sale. It runs yearly per region, and on the map only when someone looks.

**AC-115** Given a hotel bought at the peak of a boom, when the economy falls, then its value and income can fall below the price paid.
**AC-116** Given 20 seasons, then the town around the ground has changed (new buildings, land values) without the club choosing it, and the same seed gives the same town.

### 8H Integration, AI, balance, performance (2 slices plus work spread through the others)

- AI clubs on the aggregate model:
  - naming deals by need;
  - a museum once they have enough history;
  - recognising legends;
  - events that fit their capacity;
  - masterplans as a list of target projects;
  - property only when rich;
  - community spending by board character;
  - reacting to supporters;
  - keeping historic stands unless very rich.
- **Board review** gains an infrastructure and supporters component.
- **News budget and grouping** across all of Phase 8.
- **Balance:** a 50-season benchmark with a small club managed by an AI "player" to check visible progress. Phase 8's income adds up to a minority of total revenue at every level.
- **Performance:** the 100-season run (section 7).

**AC-117** Given 50 seasons, then AI clubs have museums, legends, naming deals and masterplans in proportion to their stature, and none goes bankrupt through Phase 8 spending.
**AC-118** Given a small club managed for 30 seasons by a scripted manager, then its capacity, estate, legends and museum all grow, and the history view shows the path.

---

## 5. Data and migrations

### 5.1 New saved entities

| Entity | Key fields |
|---|---|
| `IdentityName` | asset (ground, stand, corner, site, building), name, kind, from, to, heritage weight |
| `IdentityItem` | asset, kind (seat colours, crest, banner, entrance, exterior, lighting, landscaping), value, installed, upkeep |
| `NamingDeal` | asset, sponsor, from, to, fee, upfront, bonuses[], exclusive, format, status |
| `Sponsor` | id, generated name, sector, size |
| `PlayerClubSeason` | player, club, season, apps, starts, minutes, goals, clean sheets, honours |
| `ClubRecord` | club, kind, value, holder, date |
| `HeritageItem` | club, kind (founding, past honour, past ground, past legend), year, text, pre-game flag |
| `Legend` | person, club, score, eligible from, commemorations[] |
| `Commemoration` | id, person, club, kind, asset or tile, date, cost |
| `VenueEvent` | id, site, kind, date, setup, teardown, crowd, money lines, status |
| `HostingBid` | id, event, club, score, commitments[], outcome |
| `SupporterGroup` | club, kind, size, satisfaction, priorities |
| `Consultation` | id, club, subject, responses[], outcome |
| `Rivalry` | club A, club B, intensity, origin |
| `Masterplan` | id, club, years, items[], version, board view |
| `InfraChange` | club, date, asset, kind, before, after (compact) |
| `SeasonInfraSummary` | club, season, key figures |
| `Legacy` | manager, club, figures, project attributions |
| `Property` | id, club, site, tenure, cost, value |
| `CommunityProgramme` | club, kind, yearly cost, since |
| `RegionEvent` | region, year, kind, tiles affected |

### 5.2 Migrations

Phase 8 uses the migration framework from slice 1a. Each sub-phase adds one schema step. Defaults:
- Names come from today's ground name, or a generated "Old Lane"-style name, and stand names come from their sides, all given at the save's start date.
- Founding history is generated on load from the seed, for saves made before 8B.
- Player-club-season rows start empty. Seasons played before the migration get rows rebuilt from season records where possible: top scorers only, marked partial.
- Supporter groups are generated from the club's size and history.
- No naming deals, events, plans or legends exist to start with. Board objectives are unchanged.

### 5.3 Catalogue additions

Identity items, event kinds, commemoration kinds, programme kinds, hosting requirements and sponsor sectors are all data in the infrastructure catalogue.

### 5.4 Keeping history small

- **Changes, not snapshots:** `InfraChange` rows are tens of bytes each. Past views are rebuilt by replaying.
- **One summary row per club per season.**
- **Player-club-season rows** only for players who played.
- **Match event streams** stay only for matches marked historic (finals, records, derbies with notable results).
- **The budget:** history adds no more than 0.05 MB per season to a save (checked by the benchmark).

---

## 6. Testing

Every AC above becomes a test. In addition:

| Kind | What |
|---|---|
| Money | Naming fees, bonuses, event income and costs, museum income, property sales, programme costs: each posted once, replay-safe |
| Saves | Round trip with every new entity; migration from each earlier schema step; golden saves |
| History | Reconstruction equals recorded figures for every past season in a 50-season run |
| Attribution | Started, inherited and finished-after-leaving, across a mid-project sacking |
| News | No more than N Phase 8 stories a week; grouped stories count as one |
| AI | Proportional uptake by stature; no bankruptcies from Phase 8 |
| Views | Snapshots of the identity, museum, legends, events, consultation, masterplan, timeline, legacy and portfolio pages; drawing descriptions tested without pixels |

## 7. Performance baseline and budget

Measured before 8A starts and after each sub-phase, on the reference machine. **Today's baseline** (20 seasons, seed 1, after M6a):
- match day 2.87 ms average;
- week 6.9 ms average;
- season 0.38 s average;
- save 940 ms in all (the game waits 203 ms);
- load 97 ms;
- save after 20 seasons 9.99 MB, growing 0.28 MB a season.

**Budgets for Phase 8 complete:**
- match day and week within +15% of the Phase 7 figures;
- season-end work within +25%;
- save size growth within +0.05 MB a season from history;
- a new **100-season** benchmark finishing, with load time under 2 s.

No daily work touches every tile, group, property or historical record. Updates are monthly, at season end, or on the scheduled date.

---

## 8. Order and size

| Sub-phase | Slices | Earliest start |
|---|---|---|
| 8A Identity and naming rights | 3 | after Phase 6 (8A-1 names and 8A-2 appearance can start after Phase 1) |
| 8B Heritage and legends | 4 | 8B-1 records and 8B-2 founding history can start any time; the museum after Phase 3 |
| 8C Events and hosting | 4 | after Phases 5 and 6 |
| 8D Supporter culture | 3 | after Phase 2 |
| 8E Masterplans | 2 | after Phase 5 |
| 8F History and legacy | 3 | 8F-1 change log can start with Phase 1 |
| 8G Property and region | 3 | after Phase 7 |
| 8H Integration | 2 | last |

**About 24 slices.** Some groundwork is cheap to do early, and saves rework if it starts with Phase 1:
- **8F-1 change log:** the history is complete from the first stand built.
- **8B-1 player records:** legends need years of data.
- **8B-2 founding history:** every museum has a past.

Those three are folded into the Phase 1 slices on [[Infrastructure Design|Infrastructure-Design]].
