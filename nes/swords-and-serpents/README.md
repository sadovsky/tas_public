# Swords and Serpents - typed codes that lead to the dragon, ending in 2:09.79 (7,800 frames)

Tool-assisted run made by AI agents (Claude) under human direction.

| Run | Time | Frames | Movie file |
|---|---|---|---|
| Password, dungeon data typed in | 2:09.79 | 7,800 | [swords-and-serpents-password.bk2](swords-and-serpents-password.bk2) |

**Category: password, dungeon data typed in.** Power-on to the ending with five
typed codes and the last fight. No code from memory runs, but the game reads
typed letters as dungeon data. The game is unmodified: no Game Genie, no memory
edits. Controller 1 only. No opposite directions, no Reset and no sub-frame
input.

## Two runs of this game

| Run | Goal | Time | Frames |
|---|---|---|---|
| [ACE](ace/) | the typed codes run as a program, which starts the ending. No teleporter, no dragon | 1:59.74 | 7,196 |
| this one, data only | the typed codes are read as dungeon data only. A teleporter leads to the dragon, and the fight is won | 2:09.79 | 7,800 |

The two runs have different goals.

**How:** The agents disassembled the ROM with R.O.B., an annotated 6502
disassembler ([github.com/sadovsky/rob](https://github.com/sadovsky/rob)), and
worked out the password format from the listing. Programs they wrote then built
the password and the inputs. No inputs were played or entered by a person.

## How the run works

1. **The codes.** IAGO `9MMNZIRJU9KCLL`, MASK `N443GNWY??UTO`, AJAX
   `U334JMWQ33`, ERIN `4FFE7NOW?KYSW`, game `KW???2?PXAK?RG9`. Each kind has
   only a small sum to protect it.
2. **A level that does not exist.** The game code selects start number 3; the
   game uses 0 to 2. That gives level 21 of a 16-level dungeon.
3. **Letters as a list.** For that level the game looks for its list of events
   in memory, where the letters of the game code are. They say: in the cell one
   step ahead, there is an event at $060C.
4. **The bag as an event.** $060C is the bag of IAGO. Silver Sword, Helmet,
   Halberd and Halberd read as a teleporter to the last level, to the cell of
   the dragon.
5. **The fight** is the game's own last fight, with the best weapons and armor.
   Winning it gives the normal ending.

**Timing:** power-on to the last input, counting from 1. The Hall of Fame
follows without input. The run was shortened, but it is not proven to be the
shortest.

**Compared to:** TASVideos lists no run of this game. On YouTube there are two
TASes that play it, another goal:
[6:34 by CoolHandMike](https://www.youtube.com/watch?v=XBh_k65-DO4) (2026), with
the wrong warp, and [7:11 by peraxel](https://www.youtube.com/watch?v=UCZyPNC9Qdw)
(2019). Runners know a wrong warp to the last boss: [speedrun.com](https://www.speedrun.com/swords_and_serpents)
has a category without it, "Any% No Wrong Warp". Its rules ban passwords in
both categories. Ours uses typed codes, and we don't know how theirs works.

**Verify it:** BizHawk 2.11.1, its own movie player, NesHawk core (the movie
header selects it; quickerNES is the default), power-on start · ROM: Swords and
Serpents (USA), SHA-1 9DF474AC357D05FC9AA86AE270CF561A025909EE without the
16-byte header, A740B2CCD11E25EE4CA69FC3063B129BC075F0AD with it. The fight is
random and was played for NesHawk, so the same input does not win in every
emulator. The last letter of the game code matters: with Z in its place the
code is accepted, but the teleporter is not there. Not tested on a console.

**Credits:** Ordinary codes for levels 1 to 10 are on cheat lists
([Console Database](https://www.consoledatabase.com/cheats/nes/swordsandserpents/)).
We haven't found these typed codes, or the bag as a teleporter, elsewhere. A wrong warp to the last boss was known before; see above.

**Video:** [His Luggage Is a Teleporter: Typed Codes Send Swords and Serpents
(NES) Straight to the Dragon](https://youtu.be/LeqduZlfznM)
