# Pro Sport Hockey - three presses in the first match win the cup, ending in 0:32.55 (1,956 frames)

Tool-assisted runs made by AI agents (Claude) under human direction.

| Run | Time | Frames | Movie file |
|---|---|---|---|
| ACE, no password | 0:32.55 | 1,956 | [pro-sport-hockey-ace-no-password.bk2](pro-sport-hockey-ace-no-password.bk2) |
| Password + ACE, faster | 0:26.72 | 1,606 | [pro-sport-hockey-ace.bk2](pro-sport-hockey-ace.bk2) |
| Older password version, for Mesen 2.1.1 | 0:37.19 | 2,235 | [pro-sport-hockey-ace-slower.bk2](pro-sport-hockey-ace-slower.bk2) |

**Category: ACE (arbitrary code execution), no password;** and, as a category
of its own, password + ACE. Power-on to the last input before the game's own
ending. The run without a password starts a new Super Cup, plays only the first
match and scores one goal. The run with a password starts in the final. The
game is unmodified: no Game Genie, no memory edits. **Both need two controllers
and hold opposite directions: Up+Down (with Left) on controller 1.** Without a
password that is on six frames: 1,111-1,112, 1,293-1,294 and 1,336-1,337. With
the password it is on frames 1,134 and 1,135. A normal, intact controller
cannot do that. Controller 2 has no opposite directions. No Reset and no
sub-frame input.

**How:** A scanner of ours plays games with random buttons and reports when the
processor runs something that is not known as code
([github.com/sadovsky/ace-ventura-nes-detective](https://github.com/sadovsky/ace-ventura-nes-detective)).
It found the wrong jump in this game. The listing of the ROM, made with R.O.B.,
an annotated 6502 disassembler
([github.com/sadovsky/rob](https://github.com/sadovsky/rob)), then showed the
missing check behind it. Programs that the agents wrote worked out the password
and the inputs. No inputs were played or entered by a person.

## The bug

1. **A direction that does not exist.** During play, controller 1 presses
   Up+Down+Left. The game has no such direction. It reads behind the end of a
   table and jumps to $00E9, in memory.
2. **The slide.** The processor runs through data of the game until it reaches
   the buttons of the two controllers. This works only at the right moment.
3. **The program.** The game keeps the buttons of both controllers there twice,
   as newly pressed and as held. They are read as commands that change one
   byte, and the match goes on.

## Without a password: three presses and one goal

The match is Chicago's first one in a new Super Cup, against Philadelphia.

| Press | Frames | Controller 1 | Controller 2 | Command | What it changes |
|---|---|---|---|---|---|
| 1 | 1,111-1,112 | Select+Up+Down+Left | A+Select+Up+Right | `ASL $A9`, then `ROL $A9` | the period, $80 to $00 to $01 |
| 2 | 1,293-1,294 | B+Select+Up+Down+Left | A+B+Select+Start+Left | `ROR $04F2` | the round of the cup, $00 to $80 |
| 3 | 1,336-1,337 | Select+Up+Down+Left | A+Select+Up+Right | `ROL $A9` | the period, $01 to $03: overtime |

**The pause between presses 1 and 2 does part of the work.** After a pause the
game decides anew who plays which side, and it takes that from the period.
Press 1 has changed the period, so now controller 1 plays the side that press 2
needs, and the computer plays the other. An older version of the run needed a
fourth press for that. The pause has a second use: press 2 has Start in it,
which would pause the game. Controller 2 pauses early and keeps Start held, and
controller 1 ends the pause.

In overtime the next goal ends the match. It is scored in play, at about frame
1,653: 1-0. After the match the game looks at the round. The cup has 7 matches,
and $80 is more than that, so the game goes to its ending by itself. Start is
pressed four times for the results.

## With a password: one press and one goal

1. **The final.** The password `??10B1 11Q26J 000000 000000` starts the last
   match of the Super Cup, St. Louis against Minnesota. Only the first 12 signs
   are typed; the zeros are there already. No password goes past the final.
2. **The press.** Controller 1 holds Select+Up+Down+Left, and controller 2
   holds A+Select+Up+Right. That is `ROL $A9`, and it runs twice. The period
   goes from $80 to $03, and that is overtime.
3. **One goal.** After the press, controller 2 steers the other team, and a
   goal in the lower net counts for St. Louis. So the run scores with
   controller 2, at about frame 1,315.
4. **The ending.** Start is pressed three times for the results and the
   tournament tree. The final is won, and the game goes to its ending by
   itself.

**Timing:** power-on to the last input, counting from 1. The ending follows
without input, up to the picture with "Fin.". We have not shown that the runs
cannot be shorter.

**Compared to:** TASVideos has no run of this game. Without ACE, with a
password for the final and one period of 2 minutes, we needed 11,021 frames
(3:03.38). That was measured once and is not optimized. A whole cup without
ACE, 7 matches, was not measured. **The ending is the same as after that normal
win:** the same scenes on the same frames, and the music matches. Only the name
of the team and the color of the jersey differ.

**Verify it:** BizHawk 2.11.1, its own movie player, NesHawk core (the movie
header selects it; quickerNES is the default), power-on start · ROM: Pro Sport
Hockey (USA), SHA-1 82BE2D76A4EE8C391D673977A27180C4283E55B1 without the
16-byte header, 023855829D60DA990D5B9ECA775D2B5012D52FB6 with it.

**The run without a password depends on the emulator and on the memory at
power-on.** In BizHawk it reaches the ending as it is. In Mesen 2.1.1 it does
so only with two empty frames in front and with the right memory. In FCEUmm it
freezes.

| Emulator | Empty frames in front | Memory at power-on | Result |
|---|---|---|---|
| BizHawk 2.11.1, NesHawk | 0 | its own | reaches "Fin." |
| Mesen 2.1.1 | 2 | all FF, or BizHawk's pattern (four bytes 00, four bytes FF) | reaches "Fin." |
| Mesen 2.1.1 | 2 | all 00 | freezes |
| Mesen 2.1.1 | 2 | random | freezes, 6 of 6 |
| Mesen 2.1.1 | 1 | all FF, BizHawk's pattern, all 00, one random | freezes at the first press |
| Mesen 2.1.1 | 3 | all FF, BizHawk's pattern, all 00 | freezes at the first press |
| Mesen 2.1.1 | 0 | all FF, BizHawk's pattern, all 00, one random | ends up in the setup menu |
| FCEUmm | 0, 1 and 2 | not recorded | freezes at the first press |

With any one of the three presses left out, the score stays 0-0 and there is no
ending. With the last press one frame later, the other team scores, and there
is no ending. With a real goal but no press at all, the match just goes on.

**The movie with 1,606 frames works in NesHawk only, as far as we know.** In
Mesen 2.1.1, with 1 or 2 empty frames in front, it plays the menus and starts
the final, but the game freezes at the press. In FCEUmm, with 0, 1 and 2 empty
frames, it freezes at the press, too. **The older movie, 2,235 frames, reaches
the ending in Mesen 2.1.1, too, but only with one empty frame added in front
and with the right memory at power-on:** it works with all FF and with
BizHawk's pattern (four bytes 00, four bytes FF), and the game freezes with all
00 and with six of six random patterns. It does not reach the ending in FCEUmm.
It wins with New York and presses Up+Down as well, on frames 1,722 and 1,723.
With another button byte on controller 2 (`A8`), without the press, or with the
press one frame later, there is no overtime and no goal.

None of the movies was tested on a console.

**Credits:** We haven't found this elsewhere, after one web search.

**Video of the run without a password:** [Pro Sport Hockey (NES) ACE TAS:
Champions After One Goal in 32 Seconds, No
Password](https://youtu.be/8gFPqG0Bdkw)

**Video of the run with a password:** [Pro Sport Hockey (NES) ACE TAS: One
Button Press Makes It Overtime, and the Next Goal Wins the
Cup](https://youtu.be/MR6ezgyb9TA)
