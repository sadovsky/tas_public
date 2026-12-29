# Casino Kid – debug code in 0:54.38 (3,268 frames)

A tool-assisted speedrun made by AI agents (Claude) under human direction.

**Category: debug code.** Power-on to the ending, using a password phrase the
game itself offers and the debug menu it unlocks, entered on controller 1. No
Game Genie, RAM edits or emulator tricks. TASVideos does not accept this
category for publication.

**How:** The agents disassembled the ROM with R.O.B., an annotated 6502
disassembler ([github.com/sadovsky/rob](https://github.com/sadovsky/rob)), and
read the password screen's four secret phrases. Only **I WANNA SEE THE KING**
goes straight to the King: with A+Start still held when the casino loads, it
turns the debug switch on and skips the floor and all 16 card players. At the
King's table, Start opens a debug menu whose WIN PLAYER ends the match won,
and the game's real ending follows. No inputs were played or entered by a
person.

## How the run works

1. **Title (frames 283-346).** Any button at 283, the first frame the SOFEL
   logo takes one, skips it. Down at 339 picks SAVED GAME, and Start at 346
   (the title menu reads every 7 frames) opens WHAT IS YOUR PASSWORD?, ready
   at 403.
2. **The phrase (frames 403-1234).**
   - Every menu debounces: a button counts only when it reads the same on two
     polls in a row (`07:d436`), and only the highest button held counts. So
     each button is held until the game acts on it.
   - The grid is 10 x 4 (A-J, K-T, U-Z, then REVERSE, FORWARD, END), wraps
     both ways and passes over empty cells in one move. A move costs 10
     frames and a letter 15. The text starts blank, so the four spaces are
     FORWARD presses.
   - A breadth-first search over the grid gives 54 moves and 21 presses; each
     letter's route is the fastest of its shortest routes.
3. **A+Start held (frame 1232).** A presses END (`Password_CheckSecret`,
   `06:87a6`, matches the phrase) and then the story screen.
   - The phrase only works if A+Start are still held when the casino loads
     (`CheckSecretPasswords`, `05:936b`).
   - It sets Money to $1,000,000 and `Debug_Enable` ($aa, at frame 1291) and
     jumps straight to `KingMatch`.
4. **The King's mansion (frames 1292-3027).** `KingIntro` (`06:906e`) is a
   fixed wait with lightning; no button shortens it. It is over half the run.
5. **The King's table (frames 3027-3267).**
   - The dealer's three lines each wait for A at a fixed text speed (3027,
     3102, 3173).
   - Start at PLACE AN ANTE (`Poker_AnteButtons`, `04:89d5`) opens the debug
     menu FIRST / ESCAPE / WIN COMPUTER / WIN PLAYER (3235). Up wraps to WIN
     PLAYER (3257).
   - A (3267, the last input) ends the match with `Match_Result` ($055c) = 3,
     and `KingMatch` runs the ending: the trophy, the staff credits, and the
     trophy with the SOFEL logo, which holds for good from about frame
     11,190. It is the same ending as after beating the King at poker.

**Timing:** power-on to the last input (frame 3,268, counting from 1; the
frame numbers above count from 0).

**Compared to:** nothing has been published or submitted for this game on
TASVideos. A [TAS by Arc](https://www.youtube.com/watch?v=YD2JN3ilKGo) (2026-12-28)
plays the whole game in 27:20.03, which is another goal. The speedrun.com Any% record is 35:03 by TascoDLX
(2015).

**Verify it:** BizHawk 2.11.1 (checked), quickerNES core (its default NES
core), default settings, power-on start, controller 1 · ROM: Casino Kid
(USA), SHA-1 3248834BC6B84FF12CDE0CCDCE1B3B8BF761CD5F (as BizHawk shows it) ·
Movie file: [casino-kid-debug.bk2](casino-kid-debug.bk2)
