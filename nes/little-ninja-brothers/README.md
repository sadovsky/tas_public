# Little Ninja Brothers – debug code in 0:40.10 (2,410 frames)

A tool-assisted speedrun made by AI agents (Claude) under human direction.

**Category: debug code.** Power-on to the ending, using a developer password
the game itself offers (**ENDING**), typed on controller 1, then the
ending's text prompts. No Game Genie, RAM edits or emulator tricks.
TASVideos does not accept this category for publication.

**How:** The agents disassembled the ROM with R.O.B., an annotated 6502
disassembler ([github.com/sadovsky/rob](https://github.com/sadovsky/rob)), and
read the password check: before decoding a password it compares it with
three developer words, SOUND, FULL and ENDING, and ENDING starts the ending
scenes. A search program moved every menu and grid press to its earliest
frame that still reaches the ending. No inputs were played or entered by a
person.

## How the run works

1. **Title (frames 251, 281): Start, Start.** The first skips the intro,
   the second picks RPG.
2. **Menus (455-689).** START/PASSWORD: Down, A. Then 1PLAY, text speed
   FAST and difficulty HARD, each with A on the first entry. Every step
   waits for its dialogue to type out.
3. **The password grid (786-832).**
   - 10 columns x 5 rows (A-I DEL / J-R FWD / S-Z 2 END / 3-9 = + / three
     symbols); moves wrap per row and column.
   - The grid reads newly pressed buttons only, so a repeated direction
     needs a release frame, and typing a letter costs one more frame before
     the next move.
   - Path: Right x4, A (E); Down, A (N); Up, Left, A (D); Right x5, A (I);
     Left, Down, Left x3, A (N; the Down fills a release gap); Right, Up,
     Right, A (G); Right, Down, Right, Down, Right, A (END at column 9,
     row 2).
4. **`Password_Check`** ($03:b7bf) compares the buffer with SOUND, FULL and
   ENDING before decoding. ENDING returns 2 and the ending scenes start.
5. **Ending (1023-2409).** The dialogue ("JACK, RYU, YOU REALLLLLLLLLLLY
   DID WELL!!" ...) stops at 18 prompts that need A; each press is on the
   first frame its prompt takes it. After the last one the rest plays by
   itself: the thank-you scroll and the END picture at frame 7,546, which
   holds.

Why not the developer code? Holding Right+Start+Select+A at power-on sets
`DebugFlag` ($7c): Start then skips random battles and Select walks through
walls. It still needs the whole game, so ENDING is faster by about 38
minutes.

**Timing:** power-on to the last input (frame 2,410, counting from 1; the
frame numbers above count from 0).

**Compared to:** no debug-code run has been published or submitted. The
full game is [publication 6275M](https://tasvideos.org/6275M) by Acmlm,
33:24.55, with no passwords or debug code. speedrun.com's Any% record,
which allows the developer code, is 38:54.

**Verify it:** BizHawk 2.11.1 (checked), QuickNes core, default settings,
power-on start, controller 1 · ROM: Little Ninja Brothers, SHA-1
406AFF51E1856C398423283B11CC48BF817BA0F9 (as BizHawk shows it) ·
Movie file: [little-ninja-brothers-debug.bk2](little-ninja-brothers-debug.bk2)

**See also:** [ACE run with two controllers, 0:42.20](ace/).
