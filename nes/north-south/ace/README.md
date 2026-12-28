# North & South - the buttons of two players call the ending, ending in 0:37.90 (2,278 frames)

Tool-assisted run made by AI agents (Claude) under human direction.

| Run | Time | Frames | Movie file |
|---|---|---|---|
| ACE, two players | 0:37.90 | 2,278 | [north-south-ace-2278.bk2](north-south-ace-2278.bk2) |
| ACE, two players, more of the first page readable | 0:38.72 | 2,327 | [north-south-ace-2327.bk2](north-south-ace-2327.bk2) |

**Category: ACE (arbitrary code execution), no password, two players working
together.** Power-on to the last input before the game's own ending. The war is
not over at that point. The game is unmodified: no Game Genie, no memory edits.
**It needs two controllers and holds opposite directions on both:** Left+Right
on controller 1 (frames 2,274-2,278) and Up+Down on controller 2 (frame 2,278);
the slower movie does so from frame 2,322 on. A normal, intact controller
cannot do that; the game does not stop it. No Reset and no sub-frame input.

**How:** A script of ours searched the listings of NES games for tables that
are chosen by the direction buttons without a check, and it listed this game.
The listings are made with R.O.B., an annotated 6502 disassembler
([github.com/sadovsky/rob](https://github.com/sadovsky/rob)). The agents read
the code and worked out the inputs with programs they wrote. No inputs were
played or entered by a person.

## How the run works

1. **To the fort.** Two players, the year 1861. The North leaves its fort, and
   the South walks in: a fort assault starts, in the fourth month of the war
   (frame 2,047). Controller 2 is the attacker.
2. **A direction that does not exist.** The soldier goes up the first ladder.
   There the game uses Up and Down to choose from a table with 3 entries, and
   it does not check the number. Up+Down reads behind the end and jumps to
   $00A9, in memory.
3. **The slide.** The memory there is almost all zeros. As a command, zero
   calls a routine that does nothing in this game and comes back, so the
   processor walks on to the buttons of the two controllers, at $F5.
4. **The program.** The game keeps the new buttons of both controllers there,
   then the held ones. Controller 1 adds Select to A+B+Down+Left+Right, and
   controller 2 presses B+Up+Down+Right. That makes the bytes `20 45 E7`: `JSR
   $E745`.
5. **The ending.** $E745 is in the middle of a command in the main loop.
   Entered there, the processor runs a few harmless commands (the bytes `8B FC`
   are an unofficial one, and the next command overwrites its result) and comes
   to $E74D, where it calls its own ending.

**Timing:** power-on to the last input, counting from 1. The ending plays
without input. We have not shown that the run cannot be shorter.

**Compared to:** [publication 3591M](https://tasvideos.org/3591M) by
fcxiaopengyou & MESHUGGAH (0:54.56, 3,279 frames) wins the war with one player
against the computer. That is another category: here both sides are played, and
they work together. So the two times are not a comparison. **The ending is the
normal one for a win by the North,** with the same two pages and texts,
although the South attacks. No winner is set, and the game takes that for the
North. **The first page is broken:** the split screen of the fort stays on, so
the lower part of the page is shifted, and only the start of each line can be
read. The second page flickers: it is drawn complete on every other frame, and
shifted in the same way, with parts of the fort, on the frames between. In the
slower movie, 2,327 frames, more of the first page can be read, and the second
page flickers, too. That movie runs `20 4D E7`, `JSR $E74D`.

**Verify it:** BizHawk 2.11.1, its own movie player, NesHawk core (the movie
header selects it; quickerNES is the default), power-on start · ROM: North &
South (USA), SHA-1 AF71701A85A22CFC330A60000E62CA188ECE73E3 without the 16-byte
header, A6EB07D7606BB7414F420244D14D7AA715A1B327 with it. **The faster movie
needs the exact frame, and which one depends on the emulator.** The memory at
power-on did not matter in our tries. The table shows how many tries reached
the ending.

| Movie | Emulator | 0 empty frames in front | 1 | 2 |
|---|---|---|---|---|
| 2,278 frames | Mesen 2.1.1 | 6 of 6 | 0 of 6 | 0 of 6 |
| 2,278 frames | FCEUmm | 0 of 4 | 3 of 3 | 0 of 3 |
| 2,327 frames | Mesen 2.1.1 | 1 of 1 (memory all 00) | not tested | not tested |
| 2,327 frames | FCEUmm | 4 of 4 | 3 of 3 | 3 of 3 |

The memory at power-on was all 00, all FF and random, in Mesen also BizHawk's
pattern (four bytes 00, four bytes FF). Without the last frame of input, or
with controller 2 released for the last 6 frames, the fort just goes on. Not
tested on a console.

**Credits:** A TASVideos submission by WinslowJosiah,
[3763S](https://tasvideos.org/3763S) from 2012, canceled, already says that
Left+Right crashes this game. That is a related mistake in another table, not
the one used here. We haven't found this trick elsewhere: not in the published
run, its submission and two forum topics, and not in one web search.

**Video:** [North & South (NES) ACE TAS: Up + Down on a Ladder Calls the
Ending](https://youtu.be/73ummDFGCiE)
