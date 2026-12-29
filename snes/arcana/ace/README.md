# Arcana (SNES) - the known shop glitch turns two gamepads into a program, credits in 3:41.80 (13,330 frames)

Tool-assisted run made by AI agents (Claude) under human direction.

| Run | Time | Frames | Movie file |
|---|---|---|---|
| ACE, main run | 3:41.80 | 13,330 | [arcana-shop-glitch-v4.bk2](arcana-shop-glitch-v4.bk2) |
| ACE, faster but more fragile | 3:38.61 | 13,138 | [arcana-shop-glitch-v3.bk2](arcana-shop-glitch-v3.bk2) |

**Category: ACE (arbitrary code execution), credits warp.** Power-on to the
last input before the staff roll. **The last boss is not fought, and the story
of the ending is skipped:** the run jumps straight to the credits, up to "The
End". No cheat code, no password, no saved game, no Reset, no memory edits; the
game is unmodified.

**It needs two gamepads, and pad 2 holds Up+Down together** on 21 single frames
(15 in the faster run). A normal, intact gamepad cannot do that. We have no
version without it.

**The shop glitch is not ours.** Runners call it the "Greater Shop Glitch"; the
rules on [speedrun.com](https://www.speedrun.com/arcana) name it. See Credits.

**How:** The agents read the code of the game, with a published disassembly as
a guide (see Credits). Programs they wrote searched for the quickest shopping,
a way through the memory and a short program. No inputs were played or entered
by a person.

## How the run works

1. **A trade that fails.** After the opening the run goes shopping in the first
   town. It chooses the second item in the bag for a trade without enough
   money. The game then puts the cursor back at the wrong place. Now the cursor
   can go up, out of the list of items and into the memory in front of it. This
   is the known glitch.
2. **The cards stop the text.** Each step of the cursor reads two bytes of
   memory as an "item" and prints its text. Some of these texts take very long
   or freeze the game. The cards lie right next to the items, and six Water
   Cards together read as an item whose text waits for a button. From then on
   no text is printed, and the cursor moves on quickly.
3. **A trade that works.** The cursor stops on $104F, and the run buys a Return
   Ring there. The number of the bought item is written to the place of the
   "sold" one: a 1. The game uses the number at $104F on every frame to choose
   which piece of code to call. With a 1 it calls the bytes that hold the
   buttons of pad 1.
4. **Pad 1 waits.** Y+Select on pad 1 is the command "return", so the game goes
   on running.
5. **Two pads, one command.** Once in 32 frames the memory next to the buttons
   fits. On that frame pad 1 and pad 2 together make one command. There are 21
   of them. They build the number $9A1C at $1060, and the last one jumps there.
6. **The credits.** The code at $9A1C clears the list of the things that the
   game is busy with. The game takes that as the sign to go on to the credits.

## The program

Start+X+L on pad 1, and the buttons below on pad 2, for one frame each, every
32 frames from frame 12,690 to 13,330. All of them also hold Up+Down+A+X+L.

| Command | More buttons on pad 2 | What it does |
|---|---|---|
| `STY $1060` | B | stores a 2; first command only |
| `ASL $1060` | Left | doubles the number |
| `INC $1060` | B+Y+Select+Left | adds 1 |
| `DEC $1060` | B+Y+Left | takes 1 away |
| `JMP ($1060)` | Y+Select | jumps to the number; last command only |

The number at $1060 after each command, in hexadecimal: 2, 4, 5, A, 14, 13, 26,
4C, 4D, 9A, 134, 268, 4D0, 4D1, 9A2, 1344, 2688, 2687, 4D0E, 9A1C. Then the
jump.

## Why there are two runs

The faster run does not store a 2 first. It starts from what is at $1060
already, and the game never sets the low byte of that. The program only works
if this byte is 50 or D0 (hexadecimal) at power-on. BizHawk's core puts 50
there, Snes9x puts 55, so the run fails in Snes9x. The main run is 192 frames
longer and does not depend on this byte.

The last trade also reads its price from outside the price list, at $1DCB. That
number has to be at least 80. The game itself sets it to 256 early in the main
run, so it is no risk there.

| Test | Faster run | Main run |
|---|---|---|
| BizHawk's movie player (BSNESv115+) | credits | credits |
| work memory all 50 or all D0, same presses | credits | not tried |
| work memory at power-on all FF, same presses | program fails | credits |
| work memory random, same presses | program fails (2 of 2) | credits (4 of 4) |
| work memory or save memory all 00, same presses | no credits, the start takes another time | no credits, the presses lose step before the shop |
| work memory all 00, presses timed anew | not tried | credits, 13,332 frames |
| save memory all 00, presses timed anew | not tried | credits, 13,382 frames |
| save memory random, same presses | credits | credits |
| Snes9x, same presses | glitch works, program fails | credits, only with "allow opposite directions" on |

The tests with other memory ran in our own copy of the bsnes core. So the
presses in the movie files fit one timing of the start; with memory all 00 the
main run needs its presses timed anew. **Not tested on a console.**

**Controls, made with the faster run,** all without credits: the first command
changed; one command left out; all commands or only one of them a frame late;
the last jump left out; pad 2 never pressed; no program at all.

## Details

**Other places to jump to:** we tried every address from $8000 to $FFFF in bank
0 of the game. Only $9A1C started the credits (within 9 frames). Other banks
were not tried.

**Timing:** power-on to the last input, counting from 1, at 60.0988 frames a
second. The credits follow without input. We have not shown that the runs
cannot be shorter.

**Compared to:** nothing directly. On
[speedrun.com](https://www.speedrun.com/arcana) the time of Any% runs from New
Game to the last blow on the final boss. This run never fights that boss, so it
does not fit the category. [Publication 4841M](https://tasvideos.org/4841M) by
Jiseed (1:00:14.48) plays the whole game without the shop glitch, which is
another goal, too. With the game's own stage select there is a [shorter
run](../debug/) of ours.

**Verify it:** BizHawk 2.11.1, its own movie player, BSNESv115+ core (the movie
header selects it), power-on start, a gamepad in both ports, empty save memory
· ROM: Arcana (USA), SHA-1 35D04611F815672D02104E174624F9610994B0B5 (without a
copier header). The movie file stops at the last press, and BizHawk may pause
there: unpause it to see the credits. Only to press the buttons live, Opposing
directions (in Config, Controllers) has to be set to **Allow**.

**Credits:** The shop glitch was explained by SarahShinespark in the [TASVideos
forum topic 9870](https://tasvideos.org/Forum/Topics/9870). Iceplug gave the
Greater Shop Glitch its name. In the same topic Invariel wrote on 2024-12-28
that it is "probably ACE-able". The glitch is also discussed in the
[speedrun.com forum](https://www.speedrun.com/arcana/forums/xghqt). The rules
on [speedrun.com](https://www.speedrun.com/arcana) allow it in Any% and ban it
from Any% NMG. SarahShinespark's [disassembly of the
game](https://github.com/SarahShinespark/arcana-disassembly) helped our reading
a lot.

**Does the glitch work on a real console?** We don't know. In that topic
SarahShinespark first suspected a bug of the Snes9x emulator (July 2025), and
later did the glitch in BizHawk on the Japanese version (November 2025).

**What we looked at:** We haven't found this use of the glitch, running code
and going to the credits, elsewhere. We read the TASVideos topic and the rules
on speedrun.com and made a few web searches. We could not read the speedrun.com
forum thread about the glitch, so it may say more.

**Video:** [Arcana (SNES): A Failed Trade in the Shop Leads to the Credits in
3:41.8 (ACE)](https://youtu.be/CGP5uuBFsZY)
