# Slice S3b: Club Screens

S3b fills in the pages of the [[game window|Game-Screen-Design]]. Every page in the sidebar now works except Match centre, which comes with the live match in S3c. S3 is split in three, each its own pull request:

| Part | Contents |
|---|---|
| [[S3a|Slice-S3a-Desktop-Shell]] | The app, start screen, shell, inbox, squad, tables, fixtures, saves |
| **S3b (this page)** | Tactics and line-up, staff and delegation, scouting, transfers, loans, finances, stadium, board, career and jobs, squad actions |
| [[S3c|Slice-S3c-Match-Centre]] | Live match commentary with substitutions and tactic changes; saving from a snapshot on a background thread |

**Status:** merged in [#19](https://github.com/giddy-elysium/build-me-a-team/pull/19).

## How the screens change the game

Reading a page never changes the world: a test opens every page and every sub-tab and checks the world hash is the same afterwards. Every change goes through a journalled `GameCommand` on the worker thread, the same way Continue does, so it is saved, replayed and recovered with everything else. Pages that act share one base (`ActionPage`): it runs the command, refreshes the window, and shows the answer in a coloured note (good, warning, bad), whether the game said yes or no.

One new command was needed: `renew` (`RenewContract`: player, weekly wage, years). Everything else uses the commands S1b, S1c and S2 already had.

## Pages

| Page | Sub-tabs | What you can do |
|---|---|---|
| Tactics | Tactic, Line-up | Formation, pressing, tempo and defensive line, each with a line on what it does. Take the assistant's pick or choose your own eleven and bench; a wrong sheet (not eleven, no keeper, two keepers) is caught before it is sent. The saved line-up is used until you clear it |
| Staff | Your staff, Candidates, Delegation | Each role's holder, quality, wage and contract, and what the role does. Dismiss (severance shown first), hire a candidate into a vacant role at a wage you choose, and set each department to Manual, Ask me or Automatic with an approval limit. The delegates' log sits beside it |
| Scouting | Everyone, each position, Free agents | Search every player not at your club by name or club (press `/` anywhere in the game), transfer-listed only, and a maximum age. The best 200 matches are shown, ranked by your chief scout's estimate, with how far out it may be. Bid, ask to borrow, or sign a free agent from the panel; when none is open, it says why |
| Transfers | Activity, Transfer list, History | The window, transfer budget, wage room and listed players. Decisions waiting on you (each opens in the inbox), the recruitment log, your listed players with an Unlist button, and the season's moves in and out |
| Loans | Borrowed, Lent out | Who, from or to which club, until when, and the share of the wage each club pays |
| Finances | This season, Transactions | Balance, transfer budget, wage bill against budget, expected revenue; the season's income and spending by category; the last 300 postings |
| Stadium | | The four stands and their state, crowds and sell-outs, building work. A live price for expanding a stand, and whether it is within your authority or the board decides (and what it would say) |
| Board | | Confidence and its three parts as of the board's last weekly review, what it expects, the objectives and how they are going, its character, any warnings, and the four dismissal rules |
| Career and jobs | Record, Vacancies, Offers | Your record at every club, vacancies (apply while out of work) and offers |
| Squad (panel) | | List or unlist a player, renew his contract (it shows the wage he wants), or lend him to a club, the division below by default |

The board page shows the stored scores and never calls the board's assessment, because that assessment updates objective statuses.

## Screenshots

| | |
|---|---|
| ![Tactics](images/s3b/tactics.png) | ![Line-up](images/s3b/lineup.png) |
| ![Staff](images/s3b/staff.png) | ![Delegation](images/s3b/delegation.png) |
| ![Scouting](images/s3b/scouting.png) | ![Transfers](images/s3b/transfers.png) |
| ![Finances](images/s3b/finances.png) | ![Stadium](images/s3b/stadium.png) |
| ![Board](images/s3b/board.png) | ![Career and jobs](images/s3b/career.png) |

The screenshots come from the headless view tests (`Clubhouse.Desktop.Tests`), which also fail on any binding warning.

## Tests

`ClubScreenTests` drives the screens the way the window does and checks the journal for every command sent:

| Test | Checks |
|---|---|
| Screens are read-only | Opening every page and sub-tab leaves the world hash unchanged |
| Tactics | Change and apply a tactic; assistant's pick follows the new formation; a second keeper is caught; the saved line-up is what the sheet shows next time |
| Staff | Dismiss, hire the cheapest candidate, a filled role can't be hired into, delegation with a limit |
| Scouting | Search by name and club, position and age filters, the scout's error, sign a free agent, ask to borrow |
| Squad actions | List and unlist, renew below and at his demand, lend to the division below |
| Club pages | Finances after a month end, a stand quote inside and outside your authority, a stand expansion, the board page |
| Transfers and career | Decisions waiting open in the inbox; your record; employed managers can't apply |
| Uncommon states | Debt, over budget, a stand being built and one closed, projects in every state, every objective state and warning, a past career that ended every way, sales and loan returns, an injured player, every staff role |
| Row helpers | Staff quality words, scouting status words, moves in and out |
| Out of work | Club pages say so; apply for a vacancy from Career and jobs |

The view tests visit every new page and sub-tab.

## Left for later

- Match centre: done in [[S3c|Slice-S3c-Match-Centre]].
- A player profile page, comparisons and a shortlist.
- Contract talks with an agent; renewals are take-it-or-leave-it at the asking wage or above.
- Sorting scouting by more than the visible columns, and saved searches.
