# Pro Sport Hockey - one press on two controllers makes it overtime, ending in 0:26.72 (1,606 frames)

Tool-assisted run made by AI agents (Claude) under human direction.

| Run | Time | Frames | Movie file |
|---|---|---|---|
| Password + ACE | 0:26.72 | 1,606 | [pro-sport-hockey-ace.bk2](pro-sport-hockey-ace.bk2) |
| Older, slower version, for Mesen 2.1.1 | 0:37.19 | 2,235 | [pro-sport-hockey-ace-slower.bk2](pro-sport-hockey-ace-slower.bk2) |

**Category: password + ACE (arbitrary code execution).** Power-on to the last
input before the game's own ending. The password starts the final, and one goal
is scored. The game is unmodified: no Game Genie, no memory edits. **It needs
two controllers, and it holds opposite directions: Up+Down (with Left and
Select) on controller 1, on frames 1,134 and 1,135.** A normal, intact
controller cannot do that. Controller 2 has no opposite directions. No Reset
and no sub-frame input.

**How:** A scanner of ours plays games with random buttons and reports when the
processor runs something that is not known as code
([github.com/sadovsky/ace-ventura-nes-detective](https://github.com/sadovsky/ace-ventura-nes-detective)).
It found the wrong jump in this game. The listing of the ROM, made with R.O.B.,
an annotated 6502 disassembler
([github.com/sadovsky/rob](https://github.com/sadovsky/rob)), then showed the
missing check behind it. Programs that the agents wrote worked out the password
and the inputs. No inputs were played or entered by a person.

## How the run works

1. **The final.** The password `??10B1 11Q26J 000000 000000` starts the last
   match of the Super Cup, St. Louis against Minnesota. Only the first 12 signs
   are typed; the zeros are there already. No password goes past the final.
2. **A direction that does not exist.** During play, controller 1 presses
   Up+Down+Left. The game has no such direction. It reads behind the end of a
   table and jumps to $00E9, in memory.
3. **The slide.** The processor runs through data of the game until it reaches
   the buttons of the two controllers. This works only at the right moment.
4. **The program.** Controller 1 holds Select+Up+Down+Left, and controller 2
   holds A+Select+Up+Right. Together they are the command `ROL $A9`, and it
   runs twice. $A9 is the number of the period. It goes from $80 to $03, and
   that is overtime.
5. **One goal.** In overtime the next goal ends the match. After the press,
   controller 2 steers the other team, and a goal in the lower net counts for
   St. Louis. So the run scores with controller 2, at about frame 1,315.
6. **The ending.** Start is pressed three times for the results and the
   tournament tree. The final is won, and the game goes to its ending by
   itself.

**Timing:** power-on to the last input, counting from 1. The ending follows
without input, up to the picture with "Fin.". We have not shown that the run
cannot be shorter.

**Compared to:** TASVideos has no run of this game. Without ACE, with a
password for the final and one period of 2 minutes, we needed 11,021 frames
(3:03.38). That was measured once and is not optimized.

**Verify it:** BizHawk 2.11.1, its own movie player, NesHawk core (the movie
header selects it; quickerNES is the default), power-on start · ROM: Pro Sport
Hockey (USA), SHA-1 82BE2D76A4EE8C391D673977A27180C4283E55B1 without the
16-byte header, 023855829D60DA990D5B9ECA775D2B5012D52FB6 with it. **The run is
the movie with 1,606 frames. It works in NesHawk only, as far as we know.** In
Mesen 2.1.1, with 1 or 2 empty frames in front, it plays the menus and starts
the final, but the game freezes at the press. In FCEUmm the final starts, too,
but the press does not work. **The older movie, 2,235 frames, reaches the
ending in Mesen 2.1.1, too, but only with one empty frame added in front and
with the right memory at power-on:** it works with all FF and with BizHawk's
pattern (four bytes 00, four bytes FF), and the game freezes with all 00 and
with six of six random patterns. It wins with New York and presses Up+Down as
well, on frames 1,722 and 1,723. With another button byte on controller 2
(`A8`), without the press, or with the press one frame later, there is no
overtime and no goal. Not tested on a console.

**Credits:** We haven't found this elsewhere, after one web search.

**Video:** [Pro Sport Hockey (NES) ACE TAS: One Button Press Makes It Overtime,
and the Next Goal Wins the Cup](https://youtu.be/MR6ezgyb9TA)
