# Tecmo Bowl - a team that doesn't exist wins the championship 3-0, 1:25.51 (5,139 frames)

Tool-assisted run made by AI agents (Claude) under human direction.

| Run | Time | Frames | Movie file |
|---|---|---|---|
| Password + ACE, two controllers | 1:25.51 | 5,139 | [tecmo-bowl-ace.bk2](tecmo-bowl-ace.bk2) |

**Category: password + ACE (arbitrary code execution).** Power-on to the
championship ending with one typed password. **The win is real, but only one
quarter is played.** The 3 points are a normal field goal, and the game itself
decides that the game is won 3-0. The quarter and the clock are changed by our
programs: they tell the game that quarter 1 is quarter 4, and take one minute
off the clock. The game is unmodified: no Game Genie, no memory edits. **It
needs two controllers and holds opposite directions:** Left+Right on controller
1 (23 frames) and controller 2 (2 frames), and Up+Down on controller 1 (8
frames). A normal controller does not allow that. No Reset and no sub-frame
input.

**How:** The agents disassembled the ROM with R.O.B., an annotated 6502
disassembler ([github.com/sadovsky/rob](https://github.com/sadovsky/rob)), and
found the missing check in the listing. Programs they wrote then worked out the
inputs. No inputs were played or entered by a person.

## How the run works

1. **The password `BC3FFF2D`** says week 10, team 15 against team 8, Dallas.
   The game has 12 teams, so the data of team 15 comes from other parts of the
   ROM and from memory. The run returns the opening kick to the Dallas 4-yard
   line with normal buttons.
2. **The wrong jump.** On downs 1 to 3 the run picks the play Left+A. The
   script of a player then holds a command past the end of the command table,
   and the game jumps to $0008.
3. **The buttons as code.** There the game keeps the buttons of both
   controllers, so the processor runs them. Each time they are a program that
   rotates one byte in memory, and then goes back into the game's own code.
4. **Down 1, frame 2,378.** The program changes $0092, so that a pointer leads
   to $01E1.
5. **Down 2, frame 2,848.** It changes $01E1, where the clock task keeps its
   return address. The clock now runs the code of quarter 4 and not of quarter
   1.
6. **Down 3, frame 3,236.** It changes the minutes of the clock from 1 to 0:
   1:16 becomes 0:16.
7. **Down 4** is a field goal with normal buttons, 3-0. The clock runs out
   while Dallas returns the kickoff. A win in week 10 is the championship, so
   the ending plays.

**What looks wrong in the ending.** The page with the CHAMPION text and the
picture of the team is garbled, because team 15 has no picture. The roster page
has a heading but no names. The scoreboard, the trophy, the staff roll and END
are clean.

**Timing:** power-on to the last input, counting from 1. The ending follows
without input, up to END. The run is not optimized.

**Compared to:** TASVideos has no run to this ending. Its only entry for the
game, [submission 524](https://tasvideos.org/524S) by addbball (rejected), is a
single game of the opening week, played without tools for a high score. On
YouTube, [The Rest](https://www.youtube.com/watch?v=iHOZ11eOwPw) has a TAS that
wins one game in 6:54.26 (2017).

**Verify it:** BizHawk 2.11.1, its own movie player, NesHawk core (the movie
header selects it; quickerNES is the default), power-on start · ROM: Tecmo Bowl
(USA), SHA-1 8DFCACBD919F821D1FDC035184C278DF77827B09 without the 16-byte
header, FB6E0B60E701C6F6387C5B213E338704C92D39F2 with it. It also works in
Mesen 2.1.1, with the memory filled with 00, FF and random at power-on, but not
with 1 or 2 empty frames in front. Playback works with BizHawk's default
settings; only to press the buttons live, Opposing directions (in Config,
Controllers) has to be set to **Allow**. Without the buttons of controller 2 in
any one of the three programs, with one button of controller 1 changed in any
of them, or without opposite directions, there was no ending within 3,000
frames. Not tested on a console.

**Credits:** glitch passwords for teams that don't exist, such as `397BFFA5`,
have been published for years, in the TASVideos forum and on cheat sites. We
found no name that we can credit for them. We haven't found this use of them
elsewhere.

**Video:** [Tecmo Bowl (NES) ACE TAS: A Team That Doesn't Exist Wins the
Championship 3-0](https://youtu.be/Y5RS2WRG520)
