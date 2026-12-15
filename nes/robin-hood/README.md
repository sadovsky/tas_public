# Robin Hood: Prince of Thieves – debug-code runs in 1:51.77 and 0:14.99

Tool-assisted speedruns made by AI agents (Claude) under human direction.

**Category: debug code.** Both runs use a hidden title-screen code (A eight
times, then B eight times) that opens the game's password screen. No Game
Genie, RAM edits or emulator tricks. TASVideos does not accept this category
for publication.

| Run | Password | Time | Frames | What is played |
|---|---|---|---|---|
| [Last chapter](robin-hood-castlein.bk2) | CASTLEIN | 1:51.77 | 6,717 | the castle battle, the guardian and the Sheriff |
| [Straight to the ending](robin-hood-wedding.bk2) | WEDDING | 0:14.99 | 901 | nothing: only the code and the password |

CASTLEIN is the last password that still has to be played.

**How:** The agents disassembled the ROM with R.O.B., an annotated 6502
disassembler ([github.com/sadovsky/rob](https://github.com/sadovsky/rob)), and
found the code and the passwords. Programs they wrote searched for the walks,
the battle and the duel. No inputs were played or entered by a person.

## How the CASTLEIN run works

1. **Code and password:** done by frame 929.
2. **The Druid's dagger** comes out of Friar Tuck's bag into Robin's hand.
   Nothing else can hurt the guardian later.
3. **The battle:** 32 guards, at most eight at a time, with a new one every 24
   frames. The run keeps them coming on schedule.
4. **Two skipped talks:** the game checks one map event per frame, six in
   turn. The steps are timed so that Mortianna's two triggers are crossed
   between checks, and she never appears.
5. **The guardian** stays in front of Robin at Robin's own speed. The searches
   found no way past, so he falls to 12 stabs.
6. **The Sheriff:** 31 energy, one point a thrust, and he is safe for 24 frames
   after every hit. The duel takes 1,367 frames.
7. **Frame 6,717, the last input:** Robin's last words are too long for their
   box and wait for a button. The wedding and THE END then play by themselves.

The battle and the duel are the best the searches found, not proven minimums.

**Timing:** power-on to the last input (counting from 1).

**Compared to:** TASVideos has no published run of this game. The only
submission, [#1524 by Cardboard](https://tasvideos.org/1524S) (2007, cancelled),
plays the whole game without codes. None of its inputs are used here.

**Verify it:** BizHawk 2.11.1 (checked), quickerNES core (its default NES
core), default settings, power-on start, controller 1 · ROM: Robin Hood -
Prince of Thieves (USA), SHA-1 6F00BFE52A221BDD75FE80FF08A6EA5159E545BC (as
BizHawk shows it)
