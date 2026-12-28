# Panic Restaurant - buttons on two frames of the title screen run as code, ending in 0:06.37 (383 frames)

Tool-assisted run made by AI agents (Claude) under human direction.

| Run | Time | Frames | Movie file |
|---|---|---|---|
| ACE | 0:06.37 | 383 | [panic-restaurant-ace-383.bk2](panic-restaurant-ace-383.bk2) |

**Category: ACE (arbitrary code execution), no password.** Power-on to the last
input before the game's own ending. No level is played. The game is unmodified:
no Game Genie, no memory edits. **It uses the Reset button once,** on the first
frame. **It needs a second controller, and controller 1 holds Up+Down together
on one frame,** the last one (383). A normal, intact controller cannot do that;
the game does not stop it. No sub-frame input.

**How:** A script of ours searched the code of many NES games for counters that
can go past the end of a list of addresses. It pointed to the title screen of
this game. The agents then read the code there, worked out which bytes can be
made from buttons, and tested the frames in emulators. No inputs were played or
entered by a person.

## How the run works

1. **One step too many.** The title screen has a counter for its steps, 0 to 8.
   Start sets it to 8, to skip the intro. On the frame when the title stops
   moving, the game also adds 1. Start on exactly that frame (382) makes 9,
   behind the end of the table.
2. **The jump.** The game takes the next bytes as an address and jumps to
   $01A9, in memory. It is almost all zeros there. As a command, zero calls a
   routine that comes back two bytes further on, so the processor walks through
   the memory.
3. **The buttons.** At $0808, which is the same memory as $0008, it finds the
   buttons of the two controllers: `8C 19 00 EE 19 00`. `8C` is what is new on
   controller 1 (A, Up, Down), `EE` is all that is held on it (everything but
   Start and Right), and `19` is controller 2 (Start, Up, Right). Some of the
   buttons of controller 1 are pressed one frame earlier, so that they are held
   but not new.
4. **The program.** `8C 19 00` stores the number $14 at $19, and `EE 19 00`
   adds 1. The byte at $19 is the mode of the game, and mode $15 loads the
   ending.
5. **The ending.** The processor comes to a return command, and the game goes
   on as if nothing had happened, now in the mode of the ending. THE END is
   there from about frame 458.

**Timing:** power-on to the last input, counting from 1. The ending follows
without input. We have not shown that the run cannot be shorter.

**Compared to:** [publication 4536M](https://tasvideos.org/4536M) by Riyan
(12:57.94) plays the whole game. That is another goal, so the two times are not
a comparison. **Two things are missing in our ending:** the falling scene
before THE END, and the picture of the restaurant behind it, because the run
goes straight to the last step. The last stage sets the same mode $15, so we
take this to be the game's own ending. That comes from reading the code; we did
not play the last boss to compare.

**Verify it:** BizHawk 2.11.1, its own movie player, NesHawk core (the movie
header selects it; quickerNES is the default), power-on start · ROM: Panic
Restaurant (USA), SHA-1 FA7DCADBFD76DE0320326EF3EE900D55020925E9 without the
16-byte header, 6BB496FE99658397F44AFC7A6ED9FF90A2323A2E with it. We played it
with Opposing directions (in Config, Controllers) set to **Allow**. **It
depends on the timing at power-on.** A flag of the processor decides whether it
gets through the memory, and that flag comes from the random numbers of the
game.

| Emulator | Start | Result |
|---|---|---|
| BizHawk 2.11.1, NesHawk | Reset on the first frame (this movie) | THE END |
| BizHawk 2.11.1, NesHawk | no Reset | the processor stops, the game freezes |
| Mesen 2.1.1, fixed alignment of processor and picture chip | no Reset | THE END |
| Mesen 2.1.1, fixed alignment | with a Reset, 8 different ones | THE END, 8 of 8 |
| Mesen 2.1.1, random alignment and random memory | 16 without and 48 with a Reset | THE END in 20 of 64, the others freeze |

In NesHawk the contents of the memory at power-on made no difference (8
patterns). With the same buttons one frame earlier, Start only skips the intro,
and the normal title screen stays. Not tested on a console. The random tries
suggest that some starts would work there and others would not.

**Credits:** We haven't found this elsewhere, after web searches in English and
Japanese, a look at TASVideos pages of this game (4536M, 7219S, 6483S and
1760S) and at the category rules on
[speedrun.com](https://www.speedrun.com/panic_restaurant). We did not read the
forum topics. In [submission 6483S](https://tasvideos.org/6483S) (2019) dart193
guesses that a glitched enemy in level 3-2 might lead to the credits. That is a
guess about another glitch.

**Video:** [From the Title Screen to THE END in 6.4 Seconds](https://youtu.be/IdmMv0W67-8)
