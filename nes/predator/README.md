# Predator – debug code in 1:18.54 (4,720 frames)

A tool-assisted speedrun made by AI agents (Claude) under human direction.

**Category: debug code.** Power-on to the ending, using two button
combinations the retail game still reads, entered on controller 1. No Game
Genie, RAM edits or emulator tricks. TASVideos does not accept this category
for publication.

**Note on input:** this run presses opposite directions together
(Left+Right, Up+Down). A standard NES pad can't press both at once. To
replay it, BizHawk must allow opposite directions: Config > Controllers,
"U+D/L+R" set to **Allow** (config.ini `"OpposingDirPolicy": 2`). With
BizHawk's default setting the run stays in stage 1.

**How:** The agents disassembled the ROM with R.O.B., an annotated 6502
disassembler ([github.com/sadovsky/rob](https://github.com/sadovsky/rob)), and
found two leftover checks: in a jungle stage, Stage_CheckExit takes the
stage's exit when Left, Right and A are held together; as a Big-mode stage
starts, Big_Enter counts it as won if the pad reads exactly Up, Down and A.
No inputs were played or entered by a person.

## How the run works

1. **Title and story:** Start, then A through seven story pages and the
   STAGE 1 card, each on the earliest frame it is accepted.
2. **19 jungle stages:** Left+Right+A held takes each exit. Every stage costs
   a fixed number of frames whichever exit is taken, so the run always uses
   exit 0.
3. **5 Big-mode stages:** Up+Down+A as each starts counts it as won.
4. **Frame 4,720:** the last stage's exit leads to the game's ending
   marker. The ending routine never returns, and its first page ("Removing
   his mask, the Predator reveals his hideous face to Schaefer.") appears
   with no further input. Dutch keeps all 4 lives throughout.

**Timing:** power-on to the last input (frame 4,720, counting from 1). The
ending's later text pages each wait for A; paging them as early as possible
would put the last input at frame 5,397 (1:29.80). This movie stops at the
point the game is in its ending for good.

**Compared to:** [publication 6861](https://tasvideos.org/6861M), 13:28.97,
plays the whole game normally; this run is in a different category and
does not replace it.

**Verify it:** BizHawk 2.11.1 (checked), quickerNES core (its default NES
core), opposite directions set to Allow (see above), otherwise default
settings, power-on start, controller 1 · ROM: Predator (USA), SHA-1
48E6610A4A3DB096AA9B5D386EAB7F359318086D (as BizHawk shows it) · Movie file:
[predator-debug.bk2](predator-debug.bk2)
