# Little League Baseball: Championship Series - a password for the final, ending in 0:03.11 (187 frames)

Tool-assisted run made by AI agents (Claude) under human direction.

| Run | Time | Frames | Movie file |
|---|---|---|---|
| Password | 0:03.11 | 187 | [little-league-championship-password.bk2](little-league-championship-password.bk2) |

**Category: password.** Power-on to the ending with one typed password. The
computer plays the final. No code from memory runs, and nothing glitches. The
game is unmodified: no Game Genie, no memory edits. Controller 1 only. No
opposite directions, no Reset and no sub-frame input.

**How:** The agents disassembled the ROM with R.O.B., an annotated 6502
disassembler ([github.com/sadovsky/rob](https://github.com/sadovsky/rob)), and
worked out the password format from the listing. Programs they wrote then built
the password and the inputs. No inputs were played or entered by a person.

## How the run works

1. **The password `BFRVFB BSDDXF S9C8V5 MHP1`** holds the final, game 14 of the
   bracket, with all 16 teams played by the computer. The game checks a sum and
   that the teams differ.
2. **The final** is not shown. A goes through the menus, and the game works out
   the result; here Hawaii wins 1-0.
3. **The ending** starts one frame after the last button: the flag and VICTORY,
   then the title.

**Timing:** power-on to the last input, counting from 1. The ending follows
without input. The movie has two empty frames at the end.

**Compared to:** TASVideos lists no run of this game. On YouTube,
[musickid43](https://www.youtube.com/watch?v=8fwteYy6czY) has a TAS that plays
around with the computer players (2018), another goal.

**Verify it:** BizHawk 2.11.1, its own movie player, NesHawk core (the movie
header selects it; quickerNES is the default), power-on start · ROM: Little
League Baseball - Championship Series (USA), SHA-1
89E72D6D1BD0F7B13DF664151C7EA0F65F81799D without the 16-byte header,
45564D865B65FABEA7687B3E6FE6512C1129A0AB with it. With a wrong last letter the
password is refused. A slower movie with the same password also reached the
ending in a second emulator core of ours with five kinds of memory at power-on.
Not tested on a console.

**Credits:** Passwords for rounds 1 and 2 were published before
([Console Database](https://www.consoledatabase.com/cheats/nes/littleleaguebaseballchampionshipseries/)).
We haven't found this one elsewhere, but we could not read every published
list, so a password for the final may be known.

**Video:** [The Computer Wins It for You: A Little League Baseball Password
Ends the Game in 3 Seconds (NES)](https://youtu.be/ZE3JLHt87s0)
