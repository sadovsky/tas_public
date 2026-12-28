# Goal! (Game Boy) - a dive with an impossible direction runs memory as code, champion screen in 0:39.53 (2,361 frames)

Tool-assisted run made by AI agents (Claude) under human direction.

| Run | Time | Frames | Movie file |
|---|---|---|---|
| ACE | 0:39.53 | 2,361 | [goal-ace-2361.bk2](goal-ace-2361.bk2) |

**Category: ACE (arbitrary code execution), no password.** Power-on to the last
input before the game's own champion screen. The run takes 11 button presses.
**No cup is played:** the ending says "SUPER CUP CHAMPION! GERMANY", but every
result in its list is 00 - 00. The game is unmodified: no Game Genie, no memory
edits. No Reset.

**The last press holds Left, Up and Down together,** with A, for one frame
(2,361). A normal, intact Game Boy cannot press Up and Down at the same time;
it takes a worn or modified one. The game does not stop it.

**The bytes are chosen by timing, not written freely.** The run makes one
useful call to the game's own code. It does not load a program of its own.

**How:** A script of ours searched Game Boy games for places where the
direction buttons pick an entry of a list without a check. The agents then read
the code of this game, and programs they wrote searched for the right moments.
No inputs were played or entered by a person.

## How the run works

1. **The demo sets two bytes.** The title screen starts a demo match. While it
   runs, the game changes its random numbers on every frame. A press on frame
   1,654 ends the demo, and two of these bytes stay as they are: `CD EC`, at
   $C0EC and $C0ED.
2. **Penalty kicks.** The run chooses this mode in the menus, because it leaves
   those two bytes alone. The next byte, at $C0EE, counts the frames of the
   screen.
3. **Our kick** (frame 1,944) is timed so that the shot of the computer comes
   at the right moment. Then we are the goalkeeper.
4. **The dive.** The game uses the four direction buttons as a number to look
   up the kind of dive. Its list has 11 entries. Left+Up+Down is number 14, so
   it reads behind the end. What it finds there leads it to a wrong place in a
   second list, and from there it jumps to $ADCD.
5. **Empty cartridge space.** At $ADCD there would be memory in the cartridge,
   but this cartridge has none. The processor runs through whatever it reads
   there, up to the memory of the Game Boy at $C000.
6. **The ball is code, too.** The first bytes at $C000 are the ball: its
   height, its position, its picture and its flags, `20 54 57 10`. As a
   command, `20 54` jumps over the `10`, which would stop the processor. So the
   ball has to be at exactly this spot.
7. **The call.** The processor runs on through harmless bytes to `CD EC 2C`,
   which means "call $2CEC". The `2C` is the frame counter from step 2; it is
   right once in 256 frames. The code there leads straight to the place where
   the game starts its champion screen.

**The ending** follows without input. The list of results shows Germany against
England, Canada and Uruguay, and then Germany against Germany in the 1st round,
the semifinal and the final. Every result is 00 - 00, because none of it was
played. After that come "CHAMPION!" with the flag of Germany and "PRESENTED BY
JALECO", which stays on the screen.

## Controls

Three movies with a small change. None of them reaches the ending:

| Movie file | Change | Result |
|---|---|---|
| [control_nodown.bk2](control_nodown.bk2) | last press without Down | a normal dive, the shootout goes on |
| [control_late.bk2](control_late.bk2) | last press one frame later | the ball has another height, `1F` in place of `20`; the game hangs |
| [control_demo.bk2](control_demo.bk2) | everything one frame later, from the end of the demo on | `CD EF` in place of `CD EC`, and the ball is at another spot; the game hangs |

## The other impossible directions

We tried each of them for the dive, in our own copy of the Gambatte core:

| Directions held together | Number | Result |
|---|---|---|
| Left+Right | 3 | like no direction |
| Left+Right+Up | 7 | like no direction |
| Left+Right+Down | 11 | a wrong jump into the ROM, the game goes on |
| Up+Down | 12 | a wrong jump into the ROM, the game goes on |
| Right+Up+Down | 13 | a wrong jump into the ROM, the game goes on |
| Left+Up+Down | 14 | this run |
| all four | 15 | a wrong jump into the ROM, the game stops |

## Details

**Timing:** power-on, with the logo of the boot ROM, to the last input,
counting from 1, at 59.7275 frames a second. We have not shown that the run
cannot be shorter.

**Compared to:** TASVideos has no publication or submission for this game.
[speedrun.com](https://www.speedrun.com/goal_gb) has three categories: Super
Cup, Exhibition and Penalty Kick. The time of its Super Cup category starts
after the choice of the country, and the cup is really played there, so we
don't compare times.

**Verify it:** BizHawk 2.11.1, its own movie player, Gambatte core, power-on
start with the original Game Boy boot ROM (set it up under Firmware; it is not
in this repository) · ROM: Goal! (USA), SHA-1
9BB15769B2674D41075B45256DBFFFC18483FD84 (Game Boy files have no extra header).
The movie file stops at the last press, and BizHawk may pause there: unpause it
to see the ending. Only to press the buttons live, Opposing directions (in
Config, Controllers) has to be set to **Allow**.

**Other emulators:** the movie file as it is does not reach the ending in
SameBoy or GBHawk. With the same presses moved in time, because these emulators
start up and read the buttons at other moments, the ending comes in three more:

| Emulator | How the presses were moved |
|---|---|
| Mesen 2 | 20,000, 40,000 or 60,000 clock cycles later; with the memory at power-on all 00, all FF or random. Not moved, or 20,000 cycles earlier: no ending |
| SameBoy (in BizHawk) | 253 frames earlier, those in the shootout 254 |
| GBHawk (in BizHawk) | 6 frames earlier, those in the shootout 8 |

**Memory at power-on:** in our own copy of the Gambatte core the ending also
comes with the memory all 00, all FF, 00 and FF in turns, or random.

**Not tested on a console.** The run depends on what the processor reads at
$ADCD, where this cartridge has nothing. The emulators give different values
there (mostly FF, in GBHawk 00), but in all four the processor gets to $C000.
[Pan Docs](https://gbdev.io/pandocs/MBC1.html), a technical reference for the
Game Boy, says that cartridge memory that is not switched on often reads as FF,
"but not guaranteed". It does not say what a cartridge without such memory
gives.

**Credits:** We haven't found this elsewhere. We checked one web search, the
category rules on speedrun.com and the comments of the runs listed there, and
TASVideos.

**Video:** [Goal! (Game Boy): One Impossible Dive Runs the Ball as Code, and We
Are Champions (ACE)](https://youtu.be/N3N9Hn6xKm0)
