# Ultimate Air Combat - password NNNNNNN and four missiles, ending in 0:30.62 (1,840 frames)

Tool-assisted run made by AI agents (Claude) under human direction.

| Run | Time | Frames | Movie file |
|---|---|---|---|
| Password | 0:30.62 | 1,840 | [ultimate-air-combat-password.bk2](ultimate-air-combat-password.bk2) |

**Category: password, not ACE and not a debug code.** Power-on to the last
input before the game's own ending. The password goes to the end of the game,
and one fort is destroyed there. The game is unmodified: no Game Genie, no
memory edits. Controller 1 only. No opposite directions, no Reset and no
sub-frame input.

**How:** The agents disassembled the ROM with R.O.B., an annotated 6502
disassembler ([github.com/sadovsky/rob](https://github.com/sadovsky/rob)), and
read the password check and the test for the ending. Programs they wrote then
searched for the inputs. No inputs were played or entered by a person.

## How the run works

1. **The password `NNNNNNN`.** The game checks only a simple rule (parity) and
   accepts it. The first letter gives the mission number, and N gives 40. That
   is past the last mission of a normal game. It shows the briefing of the last
   mission.
2. **The weapons.** On the arming screen the run takes six Sparrow missiles.
3. **The air part.** No plane has to be shot down. This part ends by itself. We
   have seen that in play, and have not read the reason in the code.
4. **The ground part** starts at about frame 1,169. The game picks one of four
   maps at random, 36 to 39, and this run gets 39. One fort is the only target
   that it has to destroy.
5. **Four Sparrows.** They are really meant for planes. With no plane near, one
   glides ahead and comes down about ten cells away. Each hit gives the fort 70
   of 255 points of damage, a Rockeye bomb only 10. So four Sparrows are
   enough. They are fired on frames 1,825, 1,829, 1,833 and 1,839, and the fort
   is gone at about frame 1,920.
6. **The ending.** The mission is won, and its number is high enough. The game
   goes to its ending by itself.

**Can you do it yourself?** The password, yes: choose PASSWORD on the title
screen and type `NNNNNNN`. As far as we can tell from the code, that works on a
real cartridge, too, but we have not tested it on a console. The fort is the
hard part. You have to hit it by hand, and your map can be another one of the
four.

**Timing:** power-on to the last input, counting from 1. The ending follows
without input: the score screen with THE WORLD IS SAFE AGAIN, the speech, the
White House and the medal. We have not shown that the run cannot be shorter;
the steering is not tuned.

**Compared to:** TASVideos has no run of this game. On YouTube,
[Mad Punkerz](https://www.youtube.com/watch?v=qh-B7Wm4YGo) has a TAS of the whole
game, 1:23:16 (2019). That is another goal. By reading, this is the
game's only ending, and a normal game gets to it from the same place, by
winning the last mission. We have not played a normal game to compare.

**Verify it:** BizHawk 2.11.1, its own movie player, NesHawk core (the movie
header selects it; quickerNES is the default), power-on start · ROM: Ultimate
Air Combat (USA), SHA-1 7F1485F855165960C95562E19509A1E2380D13C8 without the
16-byte header, DFA348607D7A20067747B60EA7911FEA6D54D518 with it. **The movie
depends on single frames and on the memory at power-on.** It also reaches the
ending in FCEUmm. In Mesen 2.1.1 it does so in only 1 of 9 settings: with no
empty frame in front and the memory all FF. With the memory all 00 or random,
or with 1 or 2 empty frames, there is no ending; mostly the shots miss. With
one more Left the password is `MMMMMMM`. The game refuses that and stays on the
password screen. Not tested on a console.

**Credits:** The cheat screen of this game, S3CR3T, was known
([GameFAQs](https://gamefaqs.gamespot.com/nes/587742-ultimate-air-combat/cheats)).
It is not used here. Passwords for the levels are on cheat lists, too
([Console Database](https://www.consoledatabase.com/cheats/nes/ultimateaircombat/)).
We haven't found NNNNNNN elsewhere.
