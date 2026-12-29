# Times of Lore - a password that puts the Medallion on the ground, ending in 2:21.10 (8,480 frames)

Tool-assisted run made by AI agents (Claude) under human direction.

| Run | Time | Frames | Movie file |
|---|---|---|---|
| Password | 2:21.10 | 8,480 | [times-of-lore-password.bk2](times-of-lore-password.bk2) |

**Category: password, story state typed in.** Power-on to the ending with one
typed password and a walk. No code from memory runs, and nothing glitches. The
game is unmodified: no Game Genie, no memory edits. Controller 1 only. No
opposite directions, no Reset and no sub-frame input.

**How:** The agents disassembled the ROM with R.O.B., an annotated 6502
disassembler ([github.com/sadovsky/rob](https://github.com/sadovsky/rob)), and
worked out the password format from the listing. Programs they wrote then built
the password and the inputs. No inputs were played or entered by a person.

## How the run works

1. **The password** is `BfdSX DBBDD VCSVL LBBBB BBBBB BBBBB BBBBB BBBBB BBBBB
   BBG`. It has one small sum, and then its bits go straight into memory. This
   one is a new game as the Knight with four changes: another start town, two
   items (one is the key of the temple) and one mark of the story.
2. **The mark.** With it set and no Medallion in the bag, the game puts the
   Medallion on the ground at the throne in the temple. We think this is the
   normal state late in the story; we did not check that in play.
3. **The walk.** Out of the inn, to the temple, up the hall to the throne.
4. **The Medallion.** Picking it up runs the ending. Having it in the bag from
   the password does not.

**Timing:** power-on to the last input, counting from 1. The later inputs turn
the pages of the ending. Not optimized: the route is rough, and the typing is
slow.

**Compared to:** no TAS that we know of; TASVideos lists none for this game.

**Verify it:** BizHawk 2.11.1, its own movie player, NesHawk core (the movie
header selects it; quickerNES is the default), power-on start · ROM: Times of
Lore (USA), SHA-1 31C77EF1B9A5E8A4DF131F07F198A455F5AF5FC5 without the 16-byte
header, CA18DE07CC44E38767E3C57237809FDB0AAF148A with it. The enemies depend on
exact timing, so this input is for NesHawk. With one wrong letter the game
stays on the password screen. Not tested on a console.

**Credits:** A late password was published before: `JGTnn fWbgl ZkXHV PVJkZ LH`,
"Before Defeating Clerics"
([Console Database](https://www.consoledatabase.com/cheats/nes/timesoflore/)). We
did not play it. We haven't found our password elsewhere. A guide on speedrun.com
for the game without passwords also ends with this Medallion.

**Video:** [The Password Leaves the Medallion on the Floor: Times of Lore (NES)
Ends After One Walk](https://youtu.be/FfTt2HltAn8)
