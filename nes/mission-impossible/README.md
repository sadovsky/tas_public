# Mission: Impossible – debug code in 0:49.04 (2,947 frames)

A tool-assisted speedrun made by AI agents (Claude) under human direction.

**Category: debug code.** Power-on to the ending, using a hidden password
the game itself offers, entered on the controllers. No Game Genie, RAM
edits, resets or emulator tricks. TASVideos does not accept this category
for publication.

**How:** The agents disassembled the ROM with R.O.B., an annotated 6502
disassembler ([github.com/sadovsky/rob](https://github.com/sadovsky/rob)), and
read the game's code to find the password YGKX, accepted only while
controller 2 holds A+B+Up. It jumps straight to the final terminal of stage
3, where the run types the game's own terminal code MTKN and picks the
MADELINETTE board game. Three drawn rounds make the computer play both
sides, and at twelve draws the game is won: the WarGames ending. The board
game was played by a search program the agents wrote. No inputs were played
or entered by a person.

## How the run works

1. **Title (frames 262-263).** Frame 262 is the first frame the title takes
   input (the copyright screen takes none). Select sets `Title_Choice`
   ($29) to PASSWORD and Start, on the next frame, leaves the title. The
   password screen opens at frame 507; no press shortens the wait.
2. **YGKX (frames 508-530).**
   - Letters start at B and run through 18 letters with no vowels. Up/Down
     change the letter, Left/Right move the cursor, one action per frame,
     and a button only counts if it was released the frame before.
   - A search over all press orders found 23 frames, using cursor moves as
     the gaps between repeated Up or Down presses.
3. **The code (frame 531).** A on pad 1 while pad 2 holds A+B+Up, the only
   frame pad 2 is used.
   - `Password_Check` (0d:bb08) finds YGKX as entry 6 of `PasswordTable`,
     accepted only when the pad-2 byte $fb is exactly $c8 (A+B+Up).
   - It sets `GameMode` ($20) to $12: the final terminal, normally reached
     at the end of the last stage (the published full-game TAS gets there
     at frame 81,929).
4. **The terminal (frames 646-1277).**
   - A ends the WELCOME text early. MTKN (entry 7, which only works in
     GameMode $12) takes 51 frames, A at 720.
   - A counter from 999 drops by 1 every 8 frames; at 000 the missile is
     launched and the game is lost.
   - In MAKE SELECTION, Up wraps the cursor to GAME (the other choices
     only print a message). Of POKER, CHESS, MADELINETTE and WORLD WAR
     III, Down twice and A pick MADELINETTE. A skips the GAME OBJECTIVE
     text (stalemate the computer).
5. **MADELINETTE (frames 1705-2946).**
   - Seven points, three pieces each, one empty point; a move slides a piece
     to the empty point, and a side that can't move loses.
   - The code (05:a46f) calls a round drawn when, after at least four
     moves, the centre is empty and points 0, 2 and 4 hold one colour (the
     start pattern again). Three draws set $b3, and from then on the
     computer plays both sides; at twelve draws the game is won.
   - The computer's move (05:a639) reads only the board, no random
     numbers, so its replies are the same on every emulator.
   - A breadth-first search (`madbfs.py`) found 9 moves to the third draw
     (draws at frames 2152, 2631 and 3062). On our turn any direction moves
     the selection to the next movable piece and A moves it.
6. **The ending.** Rounds 4-12 play themselves, faster each round. At frame
   4516: "DR. O, THIS GAME ISN'T FUN. CAN WE PLAY ANOTHER ONE?", then "YOU
   HAVE SUCCEEDED", the credits and THE END; the intro starts at frame
   8358.

**Timing:** power-on to the last input (frame 2,947, counting from 1). The
win text shows at frame 4,516.

**Compared to:** no debug-code or password run has been published or
submitted. The full game, a different category, is
[publication 3178M](https://tasvideos.org/3178M) by Zakem66, 23:27.52
(84,590 frames), which obsoleted
[publication 2747M](https://tasvideos.org/2747M) by Alyosha, 24:04.59.

**Verify it:** BizHawk 2.11.1 (checked), quickerNES core (its default NES
core), default settings, power-on start, controllers 1 and 2 · ROM:
Mission: Impossible (USA), SHA-1 EACD57547DF701791D3B73F6DF26B9F1B89452F1 (as BizHawk shows it) ·
Movie file: [mission-impossible-debug.bk2](mission-impossible-debug.bk2)
