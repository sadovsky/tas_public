# Willow - debug code + ACE: hit points run as code, ending in 0:05.52 (332 frames)

Tool-assisted run made by AI agents (Claude) under human direction.

| Run | Time | Frames | Movie file |
|---|---|---|---|
| Debug code + ACE, two controllers | 0:05.52 | 332 | [willow-ace.bk2](willow-ace.bk2) |

**Category: debug code + ACE (arbitrary code execution).** Power-on to the
ending with one typed password. **The password turns on a debug switch that the
makers left in the game.** The run uses two things that come with it: the
screen picker, and the button on controller 2 for walking through walls. The
game is unmodified: no Game Genie, no memory edits. Controllers 1 and 2. No
opposite directions, no Reset and no sub-frame input.

**How:** The agents disassembled the ROM with R.O.B., an annotated 6502
disassembler ([github.com/sadovsky/rob](https://github.com/sadovsky/rob)), and
found the missing check in the listing. Programs they wrote then worked out the
inputs. No inputs were played or entered by a person.

## How the run works

1. **The password** is `A33 211 zaT` and `XXX XXY ruo`. It turns on the debug
   switch, says level 9, and holds five bytes of ours for step 5. A 19th letter
   is typed as well. It is not part of the password, but it is drawn, and that
   matters in step 4.
2. **The wrong ground.** With the screen picker and through the walls the hero
   gets to a place where the ground has a number that the game does not know.
3. **Past the table.** The game looks up what to do on that ground behind the
   end of its table, and jumps to $05A0. There lies the list of things that it
   is about to draw.
4. **168 hit points.** One of these things is the status box. At level 9 the
   hero has 168 hit points. On the screen that is a blank, 1, 6 and 8, and in
   memory `20 01 06 08`. As code, `20 01 06` is JSR $0601. The 19th letter and
   one more use of the screen picker move the box to the place where the jump
   lands.
5. **The password as code.** At $0601 lie the bytes from the password: `05 38
   4C 4B E1`. The last three are JMP $E14B, the routine for the ending. The
   final fight jumps there, too.

**Timing:** power-on to the last input, counting from 1. The ending follows
without input: the story, the staff roll and END.

**Compared to:** [publication 5147M](https://tasvideos.org/5147M) by TDrop
(52:52.66) plays the whole game. The debug mode is publicly known, and
[speedrun.com](https://www.speedrun.com/willow) has a category Debug % for this
game. Its rules ask for the password `5Dq Hg2 yN6 DqH g2z M7C`. The time there
starts when the player gains control of Willow after the password, and ends
with the defeat of Bavmorda; the best listed time is 1:15.55 by Crandor (seen
on 2026-12-28), played by a person. Ours uses another password and jumps to the
ending without that fight, and it is timed from power-on. That is another goal,
so the two times are not a comparison.

**Verify it:** BizHawk 2.11.1, its own movie player, NesHawk core (the movie
header selects it; quickerNES is the default), power-on start · ROM: Willow
(USA), SHA-1 9976AD63F31B81049E6DE2950F5EE94C905DB5B3 without the 16-byte
header, 4DF3205B69FE5DD3ED8D7DB2CD65C00AC8A2DFBC with it. In Mesen 2.1.1 the
unchanged movie works (we watched the ending there up to its story text), with
the memory all 00 and all FF at power-on, but not with 1 or 2 empty frames in
front. In FCEUmm it works only with exactly one empty frame in front. A slower
version of ours (3,919 frames), which is not in this folder, works in both.
Four controls do not reach the ending: without the 19th letter, with one use of
the screen picker less, with a wrong last letter in the password, and with the
whole movie one frame late. Not tested on a console.

**Credits:** the debug mode and passwords for it were found and published by
others. We haven't found this jump elsewhere.

**Video:** [168 Hit Points Run the Ending: Willow by ACE
(NES)](https://youtu.be/6lk_TLnxTR0)
