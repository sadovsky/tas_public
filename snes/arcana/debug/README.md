# Arcana (SNES) - stage select, then the shop glitch to the credits, 1:44.93 (6,306 frames)

Tool-assisted run made by AI agents (Claude) under human direction.

| Run | Time | Frames | Movie file |
|---|---|---|---|
| Debug code + ACE | 1:44.93 | 6,306 | [arcana-stage-select-v2.bk2](arcana-stage-select-v2.bk2) |

**Category: debug code + ACE (arbitrary code execution).** Power-on to the last
input before the staff roll. The run types the game's own stage-select code on
the title screen and starts in chapter 4. Then it uses the known shop glitch to
jump to the credits. **The last boss is not fought, and the story of the ending
is skipped.** No saved game, no Reset, no memory edits; the game is unmodified.

**It needs two gamepads, and pad 2 holds Up+Down together** on 21 single
frames. A normal, intact gamepad cannot do that.

**Neither the code nor the shop glitch is ours.** See Credits.

## How the run works

1. **The code,** on the title screen: Down, Select, Select, X, Y, Select,
   Select, L, R, Select, Select, Left, Right, Up. Then X for chapter 4.
2. **Chapter 4 brings what the glitch needs:** two Return Rings, 4,000 GP and
   three Null Cards. So the run does not have to buy cards first. Three Null
   Cards together do what the six Water Cards do in the [run without the
   code](../ace/): they stop the text.
3. **The money has to go.** The run buys a Magic Shield for 4,000 GP. Now it
   has nothing left, and the first trade fails, as it should.
4. **The rest is the same** as in the run without the code: the cursor leaves
   the list, a Return Ring is written to $104F, and the two pads make a program
   of 21 commands, on frames 5,666 to 6,306. That page explains it step by
   step.

**How:** The agents read the code of the game, with a published disassembly as
a guide. Programs they wrote searched for the presses. No inputs were played or
entered by a person.

**Other memory at power-on,** same presses, in our own copy of the bsnes core:
credits with the work memory all FF and with four random fills. No credits with
the work memory all 00, the save memory all 00 or the save memory random: the
presses lose step. The last trade reads its price from outside the price list,
at $1E0F, and that number has to be at least 200. Its low byte is left over
from power-on, but the game sets the high byte, and it was far above 200 in the
fills we looked at.

**Timing:** power-on to the last input, counting from 1, at 60.0988 frames a
second. The credits follow without input, up to "The End". We have not shown
that the run cannot be shorter.

**Compared to:** our [run without the code](../ace/), 13,330 frames, is another
category. [Publication 4841M](https://tasvideos.org/4841M) by Jiseed
(1:00:14.48) plays the whole game, which is another goal.

**Video:** [Arcana (SNES): Stage-Select Code + Shop Glitch to the Credits in
1:44.9 (Debug Code + ACE)](https://youtu.be/KpojHfssh14)

**Verify it:** BizHawk 2.11.1, its own movie player, BSNESv115+ core (the movie
header selects it), power-on start, a gamepad in both ports, empty save memory
· ROM: Arcana (USA), SHA-1 35D04611F815672D02104E174624F9610994B0B5 (without a
copier header). The movie file stops at the last press, and BizHawk may pause
there: unpause it to see the credits. Not tested on a console.

**Credits:** The stage-select code has been public for a long time, for example
in [Almar's
Guides](https://almarsguides.com/retro/walkthroughs/snes/games/arcana/). The
shop glitch was explained by SarahShinespark; the names and links, and what we
looked at, are on the page of the [run without the code](../ace/).
