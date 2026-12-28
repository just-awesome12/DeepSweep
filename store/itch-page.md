# Deepsweep: itch.io page kit

## Upload settings

- Kind of project: HTML
- Upload: `Deepsweep-itch.zip`, with "This file will be played in the browser" ticked
- Embed size: 480 x 860
- Options to turn on: mobile friendly, fullscreen button, scrollbars
- Pricing: no payments, or donations
- Cover image: `cover-630x500.png`
- Screenshots: `04-floor.png`, `07-boss-floor.png`, `05-shop.png`, `10-title-progress.png`, `02-guide.png`

## Before you upload

- `GAME_URL` in `src/meta.js` holds the address of this page: https://dragonking85.itch.io/deepsweep. The daily result card ends with it. Change it there if the page moves, then run `npm run build`.

## Title

Deepsweep

## Short description

A Minesweeper roguelike. Sweep three floors, gamble on buried caches, gear up, and beat the boss.

## Page text

**Deepsweep is Minesweeper with a run to survive.**

Every floor buries traps and caches under the same tiles. The numbers tell you how many buried tiles touch them. They do not tell you which ones pay.

- **It teaches you.** A short guide and a coached practice run cover the whole game in 7 steps.
- **It is fair.** The first floor never needs a guess. Every later floor tells you how many dead ends it holds before you start.
- **It plays on your phone.** One page in the browser. No account, no ads, no downloads.

**How a run goes**

- **Sweep.** Use the clues to open every safe tile.
- **Build a streak.** Safe flips in a row raise a multiplier, up to x5. Caches pay that many times over. One trap resets it.
- **Gamble.** Each floor names one row and one column that hold a cache. Once the floor is clear, the game shows what the next cache pays. Flip for it, or walk away with your coins.
- **Gear up.** Spend coins on 20 tools and gear pieces. Some protect you. Others change the rules.
- **Choose your way down.** At every fork, take the steady path, or the rich vein where caches pay double.
- **Beat the boss.** One of 7 bosses is shown at the start of each run. Each one breaks a rule you rely on. The Crusher buries tiles you already opened. The Jammer hides your clues. Every boss taunts you at its gate, and your character talks back.

**More to chase**

- 7 characters with their own rules and their own voice. Your pick stands under the board, blinks, and has something to say about every trap, cache and streak. Two are free. Earn the rest by winning in a certain way, or buy them with stars from your runs.
- 21 achievements that point at different ways to play.
- 5 depth levels. Each adds a rule and raises your score.
- A daily run on a seed everyone shares. It ends with a result card you can copy and post, and it keeps a day streak.
- Endless mode for score chasing.

Runs take about 10 minutes. Plays on phone and desktop. Progress saves in your browser.

## Controls

Tap or click a tile to flip it. Switch to Mark to flag a tile you believe is buried.

## Tags

minesweeper, roguelike, puzzle, logic, singleplayer, mobile, short, turn-based

## Credits

Font: Jersey 15 (SIL Open Font License 1.1).
