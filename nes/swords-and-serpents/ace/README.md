# Swords and Serpents - the bags of four heroes are a program, ending in 1:59.74 (7,196 frames)

Tool-assisted run made by AI agents (Claude) under human direction.

| Run | Time | Frames | Movie file |
|---|---|---|---|
| Password + ACE | 1:59.74 | 7,196 | [swords-and-serpents-ace.bk2](swords-and-serpents-ace.bk2) |

**Category: password + ACE (arbitrary code execution).** Power-on to the Hall
of Fame with five typed codes and one step. The dragon is not fought. The game
is unmodified: no Game Genie, no memory edits. Controller 1 only. No opposite
directions, no Reset and no sub-frame input.

## Two runs of this game

| Run | Goal | Time | Frames |
|---|---|---|---|
| this one, ACE | the typed codes run as a program, which starts the ending. No teleporter, no dragon | 1:59.74 | 7,196 |
| [data only](..) | the typed codes are read as dungeon data only. A teleporter leads to the dragon, and the fight is won | 2:09.79 | 7,800 |

The two runs have different goals. Both start with codes for a level that does
not exist.

## The codes

| | Code |
|---|---|
| IAGO | `YMMNZGWLMY2SJC` |
| MASK | `J443H7AT2J6YIT` |
| AJAX | `9334H69G4FBUJT` |
| ERIN | `JFFE67ICBUXACU` |
| game | `TNOTS???32FURG9` |

`?` is a sign on the letter screen, too.

1. Press Start until the menu comes. Choose PLAYERS 1, then RESTORE AN OLD
   GAME.
2. FIRST CHARACTER NAME? already says IAGO. Do not change it. Go down to DONE
   and press A.
3. Type the code for IAGO, go to DONE and press A. Do the same for MASK, AJAX
   and ERIN, and keep their names.
4. Type the code for YOUR GAME, then DONE.
5. In the dungeon press Left once to turn left, and Up once for one step.
6. **The colors pulse for about 16 seconds.** Then press A on each of the four
   pages with a new code, and stop. The Hall of Fame comes.

**No exact timing is needed.** In the NesHawk core, 20 of 20 simulated players
reached the Hall of Fame, 4.8 to 9.7 minutes after power-on. They typed slowly,
with random pauses, and pressed again when a press was missed. They never
entered a wrong letter, so check each code before you choose DONE. All 20
started with the same memory. No person has tried this yet, and we have not
tested it on a console.

**How:** The agents read how the game decodes its codes in the listing of the
ROM, made with R.O.B., an annotated 6502 disassembler
([github.com/sadovsky/rob](https://github.com/sadovsky/rob)). The listing
showed that the game reads a bag as an event, and that the number of monsters
in a fight has no limit. A script then tried about 14,000 pairs of monster type
and number to find a jump that is of use. Programs that the agents wrote built
the codes and the inputs. No inputs were played or entered by a person.

## How the run works

1. **A level that does not exist.** The game code selects start number 3; the
   game uses 0 to 2. That gives level 21 of a 16-level dungeon. For that level
   the game looks for its list of events in memory, where the letters of the
   game code are. They say: in the cell one step ahead, there is an event at
   $060C.
2. **The bag as an event.** $060C is the bag of IAGO. The first items read as a
   fight against 43 monsters.
3. **Too many monsters.** The game copies 16 bytes for each monster and does
   not check the count. 43 of them do not fit. The copy runs past the end of
   the memory, starts again at the beginning, and writes over the game's own
   variables. One of them tells the interrupt routine what to do.
4. **The jump.** The interrupt now goes through a wrong address and ends up at
   $0E01. That is the same memory as $0601, the second letter of the name IAGO.
5. **Names and bags as code.** The names and numbers of the heroes do nothing
   that matters. The items in the four bags are the program. It repairs the
   interrupt, turns the picture on, and calls $F937, which starts the game's
   own ending.

**Timing:** power-on to the last input, counting from 1. The ending starts at
about frame 5,633 (1:33.73). It shows a new code for each of the four heroes,
and each page waits for A. The last input closes the fourth one, and the Hall
of Fame follows. **The gold and the experience in the Hall of Fame are
garbage,** because the copy of the monsters ran over those numbers. We have not
shown that the typing cannot be faster.

**Compared to:** TASVideos has no run of this game. On YouTube there are two TASes,
another goal: [6:34 by CoolHandMike](https://www.youtube.com/watch?v=XBh_k65-DO4)
(2026), with the wrong warp to the last boss, and
[7:11 by peraxel](https://www.youtube.com/watch?v=UCZyPNC9Qdw) (2019).

**Verify it:** BizHawk 2.11.1, its own movie player, NesHawk core (the movie
header selects it; quickerNES is the default), power-on start · ROM: Swords and
Serpents (USA), SHA-1 9DF474AC357D05FC9AA86AE270CF561A025909EE without the
16-byte header, A740B2CCD11E25EE4CA69FC3063B129BC075F0AD with it. In Mesen
2.1.1 the unchanged movie reaches the Hall of Fame with the memory all 00, all
FF and random at power-on, each with 0, 1 and 2 empty frames in front. **The
number of monsters matters** (tested in our own emulator core): with 1, 23, 39
or 40 there is no jump and no ending, and with 42 or 44 the game crashes. USA
version only. Not tested on a console.

**Credits:** We haven't found code execution by typed codes in this game
elsewhere, after two web searches. Runners know a wrong warp to the last boss
([speedrun.com](https://www.speedrun.com/swords_and_serpents) has a category
without it). We don't know how it works; in this run the last boss is not
fought.

**Video:** [Swords and Serpents (NES) ACE TAS: 43 Monsters Do Not Fit, and the
Heroes' Bags Become a Program](https://youtu.be/lNiOZEWbfg8)
