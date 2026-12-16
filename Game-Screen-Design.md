# Game Screen Design

The options considered for the in-game screen (after **Start career**), what was decided, and why. The mockups live on the design canvas: [Clubhouse game screen layout ideas](https://claude.ai/artifact/UGavWDwwX2NoiwrMgd3sjW). This page keeps the options and reasons so they survive any change to the canvas.

**Status:** all decided (8 December 2026): the mix layout, Map 1 navigation with scouting, transfers and loans together, Line icons, area colours and club kit colours. The design system is written ([PR #14](https://github.com/giddy-elysium/build-me-a-team/pull/14)) and the shell is rebuilt to the mix ([PR #15](https://github.com/giddy-elysium/build-me-a-team/pull/15)). S3b builds its screens on it ([[Slice S3b: Club Screens|Slice-S3b-Club-Screens]]).

## Why this came first

The S3a window works, but it was laid out as a first pass: a green header, a plain list for navigation and three pages. S3b adds about a dozen screens. Fixing the frame first (navigation, top bar, icons and the look) means every new screen slots into a place that already exists, instead of each one inventing its own.

## Layouts considered

| Option | Layout | Strengths | Weaknesses |
|---|---|---|---|
| **A. Command centre** | Dark sidebar with labelled groups; top bar with crest, club, search, date, balance, Save and Continue; a Home dashboard | Room for 15+ pages, each one click away. Home answers "what needs me?" at a glance | Sidebar takes width on small screens |
| **B. Top tabs** | Club bar, 8 icon tabs, then a row of sub-tabs; content with a detail panel on the right | Full width for data-heavy screens. Sub-tabs keep related views together | Tabs run out of room as areas grow. No room for group labels |
| **C. Icon rail** | Slim icon rail; a week strip across the top (today, match day, deadlines); split views (list and detail) | Most game-like. Time is always visible. Compact | Icons alone are harder to learn. Rail labels are tiny |

### Decision: the mix

| Part | From | Why |
|---|---|---|
| Grouped sidebar with labels, collapsing to icons on small windows | A | Scales to every planned area; labels help new players; collapses to C's rail when space is short |
| A **Home** dashboard as the first page | A | One place that answers "what needs me before I press Continue?" |
| Sub-tabs (pills) under each page title | B | Keeps related views (Players, Contracts, Fitness, Stats, Loans) together without crowding the sidebar |
| A detail panel on the right when a row is picked | B, C | Actions live next to what they act on; no pop-ups |
| A week strip in the top bar, and Continue saying what it will stop for | C | The sense of time is the core of the game; the player always sees what's coming |

**Rules for the mix** (Map 4 on the canvas):

- A page is at most three clicks away: group, page, sub-tab.
- Continue and Save never move.
- Amber means "needs you" and is used nowhere else.
- Back and Forward work like a browser.
- Keyboard: Space continues, Ctrl+S saves, `/` searches, Alt+← → goes back and forward, 1–9 jump to sidebar pages.

## Navigation map options (decided)

All four keep the same pages; they differ in how the sidebar groups them.

| Map | Groups | Strengths | Weaknesses |
|---|---|---|---|
| 1. By area of the club | Today · Team · Club · Competition · You | Matches how managers think; short, literal labels; grows cleanly | Scouting (Team) and Transfers (Club) are split though used together |
| 2. Places at the club | The office · Training ground · Scouting network · Boardroom · Matchday | Atmosphere: the club feels like a place. Scouting, transfers and loans sit together. Medical room gets a page | Labels less literal; Stadium placement is debatable |
| 3. By how often you visit | Every day · Every match · Every window · Every month · Now and then | Most-used pages always on top; Contracts gets a page in windows | Time-based names scan less well; some pages fit two groups |
| 4. The mix, every level | Shows the six levels: top bar, groups, page, sub-tabs, content, detail panel | The spec for building the shell, whichever grouping wins | Not a grouping by itself |

**Decision:** Map 1's labels, with Map 2's idea of putting Scouting, Transfers and Loans together:

| Group | Pages |
|---|---|
| Today | Home · Inbox · Calendar |
| Team | Squad · Tactics · Staff |
| Club | Scouting · Transfers · Loans · Finances · Stadium · Board |
| Competition | Tables · Fixtures · Match centre |
| You | Career and jobs · Saves |

Why: literal labels that are easy to scan (Map 1), and finding, buying and loaning players in one place, as they are used together (Map 2).

## Iconography options (decided)

| Style | Description | Best for |
|---|---|---|
| Line | Thin 1.7 px outline, round caps and joins, 24 px grid | Calm, data-first screens (used in the mockups) |
| Duotone | Outline over a soft fill; amber fill when active | A friendlier feel without losing clarity |
| Bold line | 2.6 px stroke | Small sizes, large screens, accessibility |
| Tile | White icon on a coloured square, one colour per area | Fast scanning, with area colours |
| Crest | Icon inside a shield | Page headers; the most "football" |

In-game icons are separate and needed whatever the style:

- **Match events:** goal, assist, yellow card, red card, substitution, injury, player of the match, clean sheet.
- **Player status:** available, injured, suspended, on loan, transfer-listed, contract ending, unhappy, youth player.
- **Trends and money:** rising, falling, steady, income, spending, over budget, board pleased, board worried.
- **Inbox categories:** match, transfer, board, staff, medical, finance, career, stadium.
- **Chips:** positions (GK, DF, MF, FW), form (W, D, L) and table zones (promotion, play-offs, relegation).

Colour carries meaning in these icons, so each also has a distinct shape, so it still reads for colour-blind players.

**Decision:** Line for navigation, Bold line at small sizes, and Tile only for inbox categories. Why: Line keeps data-heavy screens calm, Bold line stays legible small, and Tile makes the inbox quick to scan.

## Colour per area (decided: yes)

| Area | Colour | Tint |
|---|---|---|
| Today | `#1F6B4A` green | `#E3EFE8` |
| Team | `#2F6FB0` blue | `#E5EEF9` |
| Club | `#8A5A14` brown | `#F6EBDA` |
| Competition | `#6B3FA0` purple | `#EFE7F8` |
| You | `#4A554F` slate | `#ECEEEA` |

Area colours appear only on icon tiles and page headers. **Club kit colours are also in:** the top bar takes the player's club colours, with text switching between white and dark to stay readable. That needs kit colours (primary and secondary) added to each club in the world. It is new saved state, so it comes with a world generator change and a save round-trip test.

## The look used in the mockups

The design system now defines these, with exact tokens, in [`docs/design-system`](https://github.com/giddy-elysium/build-me-a-team/tree/main/docs/design-system) (the brand book is its README). In summary:

- **Colours:** pitch green `#0E2A1F` (sidebar and bars), green `#1F6B4A` (primary), amber `#F2A93B` and `#B45309` (needs you only), paper `#F4F5F1` (background).
- **Type:** Inter for body text, Space Grotesk for headings.
- **Shapes:** 10–14 px corner radii; buttons and controls at least 44 px.

## Next steps

1. ~~Pick the navigation map, icon style and area colours~~ (done).
2. ~~Write the design system (colours, type, spacing, icons, components) and build it into the app as Avalonia styles and resources~~ ([PR #14](https://github.com/giddy-elysium/build-me-a-team/pull/14)).
3. ~~Rebuild the S3a shell to the mix~~ ([PR #15](https://github.com/giddy-elysium/build-me-a-team/pull/15)).
4. ~~S3b screens on top~~ ([[Slice S3b: Club Screens|Slice-S3b-Club-Screens]]).

## As built

![Home](images/shell/home.png)

| Part | How it was built |
|---|---|
| Top bar | The club's kit colour, with white or dark text, whichever reads better (WCAG contrast). A crest with the club's initials in its trim colour. A week strip: today and the next six days, each with its most important event (a match, a deadline, a decision lapsing). Continue shows how many decisions wait on you and the next match or deadline |
| Kit colours | New saved state: a shirt and a trim per club, from a random stream of their own (seed, club), so adding them changed nothing else. A save from before kits gets the kits its seed gives. The trim always has a contrast of at least 2.2 against the shirt |
| Sidebar | The five groups as decided. Below 1,180 pixels wide it becomes the icon rail; labels, counts and the menu button hide. The amber count on Inbox is the number of decisions waiting |
| Pages | Home, Inbox, Calendar, Squad, Tables, Fixtures and Saves came with the rebuild; S3b added the other nine. Only Match centre still says what it will hold (S3c) |
| Sub-tabs | Inbox: all, needs you, unread. Squad: everyone, each position, unavailable. Tables: one per division. Fixtures: yours, the latest round, the next round. Calendar: the next eight weeks, the rest of the season |
| Detail panels | Squad (the picked player, with list, renew and lend), Tables (the picked club), and in S3b Scouting, Staff and Stadium, each with its actions |
| History and keys | Back and Forward keep a browser-style history. Space continues, Ctrl+S saves, Alt+Left and Alt+Right go back and forward, 1 to 9 open the first nine pages; plain keys are ignored while typing |
| Search | `/` anywhere opens Scouting with the cursor in its search box (S3b) |

| | |
|---|---|
| ![Squad](images/shell/squad.png) | ![Inbox](images/shell/inbox.png) |
| ![Tables](images/shell/tables.png) | ![Calendar](images/shell/calendar.png) |
| ![Icon rail](images/shell/rail.png) | ![Start](images/shell/start.png) |
