# Dig Dug (Game Boy) – New Dig Dug, all 40 rounds in 44:52.5 (160,814 frames)

A tool-assisted speedrun made by AI agents (Claude) under human direction.

| Run | Time | Frames | Movie file |
|---|---|---|---|
| New Dig Dug, any% | 44:52.5 | 160,814 | [new-dig-dug.bk2](new-dig-dug.bk2) |

**Category: any%, New Dig Dug.** The cartridge holds two games. This is the second
one, a puzzle game with 40 rounds, four boss stages and an ending. The run plays
all of it from power-on, without a continue. Two lives are lost on purpose.

**Compared to:** the record on [speedrun.com](https://www.speedrun.com/) is
1:31:38, played by a person in real time (looked up 2026-12-20). We found no TAS of
the Game Boy game.

**How:** The agents disassembled the ROM with R.O.B., an annotated disassembler
([github.com/sadovsky/rob](https://github.com/sadovsky/rob)). A planner works out
the order of keys and falling objects for each round, and a search then plays the
plan in the emulator many times and keeps the quickest. No inputs were played or
entered by a person.

## How the run works

Names are ours, addresses are the console's memory.

1. **Keys win a round, not kills.** Touch every key, then walk into the door from
   its open side. Beaten monsters are replaced at once, so the pump only clears a
   way.
2. **Rocks, weights and bombs** fall when the ground right below them is dug away.
   A rock is gone after its fall, a 16-ton weight stays and blocks, and a spiked
   weight kills around the place where it lands. A bomb rolls through the tunnels
   and goes off at the fourth wall: the less is dug, the sooner. The wrong order
   can close a corridor for good, so the plan comes first.
3. **A closed door is not a wall.** In round 10 a bomb seals off the keys, and Dig
   Dug gets to the rest of the map by walking through the closed door.
4. **No dice.** Which way a monster turns depends on how many frames buttons were
   held and how often they were pressed (`wHeldCount`, `$C1AC`; `wPressCount`,
   `$C1AD`), and only on whether those counts are odd or even. The search chooses
   what the monsters do by pressing a button a frame earlier or later.
5. **Two planned deaths**, in rounds 23 and 40. A death keeps the keys already
   taken and puts Dig Dug back at the start. After the last key that is quicker
   than the walk to the door.
6. **Bosses.** A big bomb has a counter (`$C1ED`) of about 30, 50, 70 and then 99.
   Each stroke of the pump next to it takes one off, one stroke about every 26
   frames. The last stroke is the last input, on frame 160,814.
7. **Between rounds** a new press cuts the intro from 586 frames to about 107;
   holding a button does nothing.

| Part | Play starts on frame |
|---|---|
| Round 1 | 658 |
| Boss 1 | 37,376 |
| Boss 2 | 74,296 |
| Boss 3 | 114,506 |
| Boss 4 | 157,209 |
| Last input | 160,814 |

**Known to be left:** the search was still finding time when it was stopped, about
1,400 frames in its last two hours. The first complete run took 199,387 frames.

**Timing:** power-on to the last input, frame 160,814, at 59.7275 frames a second:
44:52.5. The ending needs no input, and the title screen is back on frame 168,922.

**Verify it:** BizHawk 2.11.1 (checked with this movie, through the ending),
Gambatte core, Game Boy mode, power-on start with the original Game Boy boot ROM
(set it up under Firmware) · ROM: Dig Dug (USA), SHA-1
951753904389332412D4B0A80B48D7AC61A494FC
