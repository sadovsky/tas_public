# The Lone Ranger - a gun that does not exist, ending in 0:30.70 (1,845 frames)

Tool-assisted run made by AI agents (Claude) under human direction.

| Run | Time | Frames | Movie file |
|---|---|---|---|
| Password + ACE, NesHawk only | 0:30.70 | 1,845 | [lone-ranger-ace.bk2](lone-ranger-ace.bk2) |

**Category: password + ACE (arbitrary code execution).** Power-on to the ending
with one typed password. The game is unmodified: no Game Genie, no memory
edits. Controller 1 only. No opposite directions, no Reset and no sub-frame
input. **It works in BizHawk's NesHawk core only,** see below.

**How:** The agents disassembled the ROM with R.O.B., an annotated 6502
disassembler ([github.com/sadovsky/rob](https://github.com/sadovsky/rob)), and
found the missing check in the listing. Programs they wrote then worked out the
inputs. No inputs were played or entered by a person.

## How the run works

1. **The password `BMBD BBMB BBBB BLKT`** starts in level 8, the last one, with
   gun number 6. The game has guns 0 to 3. It checks only sums.
2. **The canyon.** The hero walks to the canyon near the start and draws the
   gun.
3. **The shot.** On frame 1,815 the gun is fired in the air. For that the game
   has a table with four guns. Number 6 reads past its end and gives $20C7: the
   registers of the picture chip.
4. **The registers as code.** The processor runs what those registers answer
   while the picture is drawn. Six times the answer is `FF FF FF`, an
   instruction that here adds 1 to $00B7. Then the answer is $40, which returns
   to the game. The picture stays broken until the next screen.
5. **The way out.** $00B7 is the mark for "level done", and any number but 0
   counts. The hero leaves the canyon to the left, level 8 is complete, and the
   game plays its ending.

**Timing:** power-on to the last input, counting from 1. The ending follows
without input: the rescue, the silver bullet, the credits and THE END. We do
not claim that this is the shortest.

**Compared to:** [submission 3345](https://tasvideos.org/3345S) by goofydylan8
(2011, cancelled), 49:31.16, plays the whole game with other glitches. From the
same password ordinary play cannot be faster: the last chapter would have to be
played in about two seconds after the canyon opens.

**Verify it:** BizHawk 2.11.1, its own movie player, NesHawk core (the movie
header selects it; quickerNES is the default), power-on start · ROM: Lone
Ranger, The (USA), SHA-1 ACEDC9D3936D17FB0F05B45A5B468F6B00E389FB without the
16-byte header, 08940C5A8C0C593C7EC008660E1EB64A5F68206B with it. **The run
depends on what NesHawk answers when the registers of the picture chip run as
code, and on its exact timing.** It fails in FCEUmm, Mesen 0.9.9 and Mesen
2.1.1, with different memory at power-on and with empty frames added in front:
the password and the walk work there, but the shot does something else. In
Mesen 2.1.1 the screen goes black (12 of 12 tries). It was not tested on a
console, and we do not expect it to work there with these buttons. With the
shot left out or one frame late, there is no ending.

**Credits:** in the TASVideos forum Aqfaq (2007) described a warp to the last
level with odd D-pad combinations. We haven't found the gun trick elsewhere.

**Video:** [The Gun That Does Not Exist: The Lone Ranger's Ending by ACE
(NES)](https://youtu.be/0qjwX8CXsMo)
