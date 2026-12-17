# G.I. Joe: The Atlantis Factor – password run in 2:29.02 (8,956 frames)

Tool-assisted speedrun made by AI agents (Claude) under human direction.

| Run | Time | Frames | Movie file |
|---|---|---|---|
| Password to the last stages | 2:29.02 | 8,956 | [gi-joe-2-password.bk2](gi-joe-2-password.bk2) |

**Category: password.** Power-on to the ending, starting from a password built
from the game's own format. It passes the game's check, but the game can't print
it, because it says quest 3 and the game's own counter stops at 2. Controller 1
only. No Reset, Game Genie, RAM edits or opposite directions. TASVideos does not
accept this category for publication.

**How:** The agents disassembled the ROM with R.O.B., an annotated 6502
disassembler ([github.com/sadovsky/rob](https://github.com/sadovsky/rob)), and
read how the password, the map and the fights work. Programs they wrote then
searched for the inputs. No inputs were played or entered by a person.

## The password

`B9 H9 B7 B9 B7 B6 97 ©3 ©4 B2 91 B2 B1 C7`: each pair is a symbol and its place,
1 to 9, in the cell's 3x3 box.

## How the run works

| Frame | What |
|---|---|
| 849-918 | password typed |
| 997-1,262 | map: routes 1, 3, 7 and 11 walked over, route 13 chosen |
| 1,419-2,556 | route 13 |
| 2,812-5,064 | route 16 |
| 5,318-8,513 | base F, four minibosses |
| 8,735-8,956 | Cobra Commander |

1. **The password.** 14 cells hold weapon levels, energy and cleared stages; the
   last cell is both checksum and scrambling key. A search over all 256 keys found
   the one with the fewest presses: 35 taps in 70 frames.
2. **Why four stages are left.** The map always starts at its first place, and
   routes 13 to 16 are not stored. So no password opens base F or the Commander
   directly.
3. **Jump kicks.** Hawk walks at 1.25 pixels a frame and jump kicks at 2.0, so he
   kicks nearly everywhere.
4. **Minibosses.** Punches and kicks knock them back, and they can't be hurt until
   they land. Shots don't, so Hawk uses the laser, and Snake Eyes his third weapon
   and his dash.
5. **Saving bullets.** Ammunition carries over from stage to stage. The last
   miniboss is beaten bare-handed, which leaves 61 bullets for the Commander.
6. **Cobra Commander** has 127 hit points, and only shots fired from high up reach
   him. 61 bullets do 124 damage. Empty-handed, Snake Eyes' fists throw shots too,
   and two of those finish him.
7. **Frame 8,956, the last input.** The ending plays by itself and stops on "TO BE
   CONTINUED" at frame 17,208. Its staff list shows job titles without names: the
   game draws the names only on quest 2.

The stages were found by beam searches. That isn't a proof that nothing is faster.

**Timing:** power-on to the last input (counting from 1).

**Compared to:** none that we know of with a password. The published run of the
whole game is [publication 3017](https://tasvideos.org/3017M) by Alyosha, 26,160
frames (7:15.28). It plays these last stages with Hawk alone and weaker weapons, so
this run does not replace it.

**Credit:** Alyosha's movie showed the way through routes 13 and 16 and base F. No
inputs were copied.

**Verify it:** BizHawk 2.11.1 (checked), quickerNES core, default settings,
power-on start, controller 1. Let it run 8,300 frames past the end for the whole
ending · ROM: G.I. Joe: The Atlantis Factor (USA), SHA-1
AB57331556B5C5456C67A24A21DA91A6C1DECD73
