# Evaluation: what Deepsweep is missing (28 December 2026)

This follows `2026-11-19-eval-deepsweep.md` and carries its open items forward.

## 1. Verdict

**GO, but stop building: the game is missing measured players, not features.** The game is live at https://dragonking85.itch.io/deepsweep, and no play numbers are recorded anywhere in this repo. Since the last report 12 commits added a companion, boss talk and a picture card. The score drops from 26 to 24, the lowest GO, because the last report missed the strongest competitor.

Sunk cost is not part of this verdict. Five more weeks of polish do not make the game more worth releasing, and they are not a reason to keep polishing.

## 2. Core loop

Tap a tile to flip it → a number shows how many buried tiles touch it → clear every safe tile, then choose whether to gamble on tiles that are a trap or a cache → spend coins in the shop and beat the boss floor → the run ends when your hearts run out.

## 3. Scorecard

| Criterion | Nov | Now | Reason |
|---|---|---|---|
| Simplicity | 5 | 5 | Built: one HTML file, no server, tests passing. |
| Content cost | 5 | 5 | Seeded generator checked by a solver. |
| Virality | 3 | 3 | The share card and The Jackpot Flip are built, but nobody has shared anything, and the card carries no link to the game (`dailyCard` in `src/meta.js`). No evidence for a 4. |
| Monetization | 2 | 2 | Still no ads, purchases or donation prompt. |
| Competition gap | 3 | 2 | Dragonsweeper is free, in the browser, and rated 4.9 from 1,469 ratings on itch.io. The itch.io tag page lists 29 games tagged Minesweeper and Roguelike, many playable in the browser (read December 2026). "Free and in the browser" is not a gap. |
| Trend timing | 3 | 2 | Past the peak. Infinity Sweeper gains only a few Steam reviews a month since July (Steambase, updated 30 November 2026). Dungeon Sweeper released in November 2026 and has 6 reviews. New entries keep arriving to a small audience. |
| Creator fit | 5 | 5 | Programming and automation; no backend needed. |
| **Total** | **26** | **24/35** | No score of 1. Hard gates pass: the trap-or-cache gamble is still a twist a short clip can show. |

- **Distance to shippable MVP:** 0 days. The game is released. Each update is one build and one upload of `dist/Deepsweep-itch.zip`.
- **Reusable parts if you pivoted:** the seeded generator and logic solver, the balance bot, the run state machine, the art sheets, the one-file build.

## 4. Comparables

| Title | Developer | Launch | Standing | Model | Top complaints |
|---|---|---|---|---|---|
| Dragonsweeper | Daniel Benmergui | Not found | itch.io 4.9 from 1,469 ratings, top of the browser Minesweeper tag | Free, browser | Not found |
| BroomSweeper | Not found | 19 January 2026 | Steam "Mostly Positive": 76% of 204 in one snapshot, 143 of 185 in another | Paid, PC. Price sources conflict ($13.74 to $24.99) | Visuals feel unpolished; art style |
| Infinity Sweeper | Longshot Studio, published by Yogscast Games | 7 May 2026 | Steam "Mixed", 161 of 272 positive (Steambase, 30 November 2026) | Paid, PC | Too easy; systems poorly explained; unbalanced randomness (from the November report) |
| Dungeon Sweeper | lpares12 | 11 or 16 November 2026 (sources differ) | 6 Steam reviews | Paid, PC | None found |
| Minesweeper but it's a roguelike | Not found | Not found | itch.io 4.6 from 113 ratings | Free, browser | Not found |
| MineSweeper.R | CLLC Studio | 18 March 2026 | 80% of 15 Steam reviews | Paid, PC | None found |

## 5. What you are missing

1. **Evidence from players.** Every score above rests on desk research. The game is live, but no views, plays, ratings or comments are recorded here.
2. **Any measurement.** The game has no analytics and no `metrics/` log. Human win rates are "not measured" in the README. You cannot tell a good change from a bad one.
3. **The real competitor.** The November report compared Deepsweep with paid PC games and called "free, browser, phone" a gap. On itch.io that slot is taken, and by a game with close to 1,500 ratings. Play Dragonsweeper before you write another line of store text.
4. **A link in the share card.** The card named "Deepsweep daily" and a date, so a stranger who saw it had no way to reach the game. Fixed with this report: the card now ends with the game's address.
5. **A reason to pay or a place to pay.** Monetization has been 2 since November. itch.io donations cost one setting to turn on.
6. **A creator profile.** No `game-trend-profile.md` exists, so budget, goal (income or audience) and target platforms are still guesses.

## 6. Gaps to exploit

1. **Stated fairness.** No comparable found advertises a no-guess first floor and a counted number of dead ends. This still holds.
2. **Teaching.** Infinity Sweeper's reviewers say nothing is explained. Deepsweep has a guide and a coached practice run.
3. **Art.** BroomSweeper's main complaint is its look. Deepsweep has finished pixel art and animated portraits.

## 7. Sharpen

Upload the build that carries the share card address, and turn on donations. Stop adding features until 30 days of itch.io numbers exist.

## 8. Kill switch

No current benchmark for a free web puzzle game was found, so **thresholds are not verified**. Use your own first month as the baseline.

- **Carried forward from November:** read itch.io views, plays and ratings for 30 days.
- **Iterate:** if the play-to-view ratio is low, the page is the problem (cover, first screenshot, first line), not the game.
- **Stop adding features:** if plays do not grow in the second month.
- **Stop sooner:** if players call the game unfair or confusing, because that removes gaps 1 and 2.
- **New:** if no itch.io numbers are logged in `metrics/deepsweep.md` by 11 January 2027, treat the project as a hobby and score it as one. That is a fair choice, but it is a different goal.

Hand the first numbers to `tracking-game-metrics`.

## 9. Assumptions and unknowns

- **Assumed:** solo developer, near-zero budget, free web release, no server. Read from the repo, not stated by you.
- **Corrected after writing:** the first version of this report said the game was unreleased, because a web search did not find its page. You supplied the address. The release date and the page's numbers are not known here.
- **Not verified:** Dragonsweeper's launch date and complaints; BroomSweeper's current price; whether Tiled Gambit and Sweep Happens launched (the Steam listing for Tiled Gambit still shows a July 2026 date).
- **Not verified:** web portal revenue shares. Sources still conflict. CrazyGames' own docs accept portrait games "especially if they are mobile friendly" (read December 2026); Poki's layout rules were not found.
- **Rating snapshots carry no dates** on the itch.io tag pages.
- I have not played any comparable.

## Sources

- itch.io, top-rated browser games tagged Minesweeper: https://itch.io/games/top-rated/html5/tag-minesweeper
- itch.io, games tagged Minesweeper and Roguelike: https://itch.io/games/tag-minesweeper/tag-roguelike
- Infinity Sweeper reviews, Steambase: https://steambase.io/games/infinity-sweeper/reviews
- Infinity Sweeper on Steam: https://store.steampowered.com/app/3161400
- BroomSweeper on Steam: https://store.steampowered.com/app/3473250/BroomSweeper/
- BroomSweeper reviews, Steambase: https://steambase.io/games/broomsweeper/reviews
- BroomSweeper summary, GameBrain: https://gamebrain.co/game/broomsweeper
- Dungeon Sweeper on Steam: https://store.steampowered.com/app/3282820/Dungeon_Sweeper/
- MineSweeper.R on Steam: https://store.steampowered.com/app/4368600/MineSweeperR/
- Tiled Gambit on Steam: https://store.steampowered.com/app/4799630/Tiled_Gambit/
- CrazyGames technical requirements: https://docs.crazygames.com/requirements/technical/
- CrazyGames FAQ: https://docs.crazygames.com/faq/
- Poki SDK site: https://sdk.poki.com/
