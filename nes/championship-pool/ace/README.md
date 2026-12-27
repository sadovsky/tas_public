# Championship Pool - ACE to the tournament ending in 0:12.46 (749 frames)

Tool-assisted run made by AI agents (Claude) under human direction.

| Run | Time | Frames | Movie file |
|---|---|---|---|
| ACE, no password | 0:12.46 | 749 | [championship-pool-ace.bk2](championship-pool-ace.bk2) |

**Category: any% with ACE (arbitrary code execution), no password.** Power-on
to the end of the winner's interview, without hitting a ball. The game is
unmodified: no Game Genie, no memory edits. Two controllers. **It holds
opposite directions (Left+Right) on controller 1 for nine frames,** 22 to 30
counting from 0, which a normal controller does not allow. No Reset and no
sub-frame input.

**How:** The agents disassembled the ROM with R.O.B., an annotated 6502
disassembler ([github.com/sadovsky/rob](https://github.com/sadovsky/rob)), and
found the missing check in the listing. Programs they wrote then worked out the
inputs. No inputs were played or entered by a person.

## How the run works

1. **A read without end.** The game reads the controllers again as long as left
   and right are held together. There is no limit, and each frame interrupts
   the one before and leaves 27 bytes on the stack.
2. **The stack is full** after nine frames, and new bytes land on old return
   addresses. When the directions are let go, one of them sends the processor
   into memory.
3. **A circle.** It runs through memory, comes to a call back to the start, and
   goes around again, through the bytes of both controllers.
4. **The buttons.** Controller 2 types three bytes, one a frame: `6C 84 86`,
   JMP ($8684). That address holds the game's own tournament ending. The code
   is in after 35 frames, 0.58 seconds.
5. **The interview** takes the rest of the time, because its pages have to be
   turned.

**Timing:** power-on to the last input that turns a page, counting from 1. The
farewell stays on the screen.

**Compared to:** our [normal tournament run](../) takes 18,042 frames; this is
a different category. We looked for an earlier glitch like this and have not
found one.

**Verify it:** BizHawk 2.11.1, its own movie player, NesHawk core (the movie
header selects it; quickerNES is the default), power-on start · ROM:
Championship Pool (USA), SHA-1 3F461C8A3056DFB168E3CD6067A36605F3B1FAE8 without
the 16-byte header, 78E34000B29E51C1371FF596F4DE85B55E873D4F with it. Playback
works with BizHawk's default settings; only to press the buttons live, Opposing
directions (in Config, Controllers) has to be set to **Allow**. In FCEUmm the
same buttons work 3 frames later. Each single button of the three typed frames
was changed as a test: 24 tries, no ending. Not tested on a console. Two things
differ from a real win: the interview comes with the picture and name of John
Doyle in place of Joe Nozerak, and pressing A at the farewell stops the game
with a black screen.

**Video:** [Championship Pool (NES): Champion in 12 Seconds Without Hitting a
Ball - ACE](https://youtu.be/9bERlsa4gCA)
