# Over Horizon – debug code in 0:54.65 (2,733 frames)

A tool-assisted speedrun made by AI agents (Claude) under human direction.

**Category: debug code.** Power-on to the ending, using a stage-select secret
the game itself offers, entered on the controllers: A+B+Right on controller 2
at power-on, then Select on controller 1 with A on controller 2 to skip to the
next section. The final boss is then beaten in a real fight. The console Reset
button is pressed once, on frame 0 (see "Verify it"). No Game Genie, RAM edits
or emulator tricks. TASVideos does not accept this category for publication.

**How:** The agents disassembled the ROM (the European PAL cartridge) with
R.O.B., an annotated 6502 disassembler
([github.com/sadovsky/rob](https://github.com/sadovsky/rob)), and read the
power-on pad check, the stage-select routine and its section list, and the
final boss's damage rules. A beam search program the agents wrote played the
boss fight. No ship is lost. No inputs were played or entered by a person.

## How the run works

1. **The secret (frame 16).** `PowerOnButtonCheck` (`0e:d684`) reads both
   controllers once, on frame 16. A+B+Right on controller 2 sets
   `AltGraphics_Mode` ($e1) to 2, which arms the stage select. (A+B on
   controller 1 there instead turns the ship into a figure on foot.)
2. **Title (frame 182).** A cold boot finds no "Hot_P" signature in work RAM
   ($6c98), so the first title waits 150 frames; 182 is the first frame it
   takes Start.
3. **Stage select (frames 183-1363).** `StageSelectCheat` (`0e:da48`): with
   Select held on controller 1 and A held on controller 2, it adds 1 to
   `StageIndex` ($76) and loads `Level` ($74) from `StageOrder` (`0e:da77`).
   - It tests held buttons, so holding both steps once per section load.
   - 14 steps, 180 frames per stage card and 10 per boss room, put Level
     $11, the final boss, in at 1363.
   - One frame more would wrap back to stage 1 (the list ends in $ff).
4. **Speed (frames 1404, 1406).** Every load resets the weapon, so the ship
   meets the boss with the starting shot and no pods. Select twice raises the
   speed from 2 to 4 (3 pixels a frame).
5. **The fight (frames 1404-2732).** The core has 255 HP.
   - The damage routine gives the boss types exactly 1 per shot, whatever the
     weapon. A hit makes the core flash for 4 frames, during which shots fly
     through: 255 hits, at best one every 4 frames.
   - A is tapped every other frame: with no fire button held, a fresh press
     fires at once (holding fires only every 9 frames).
   - Three waves of eyes come out in front of the core and take the shots. A
     flashing eye lets the next shot through to the core, and the search kept
     the ship where that happened.
   - 237 of the 254 gaps between hits are the 4-frame minimum. With no ship
     lost, no fourth wave comes.
6. **The ending (frame 2734 on, no input).** The core dies at 2734, two
   frames after the last input. Then the score and bonus screen, the boss's
   collapse, the staff credits, and an epilogue in which the boss types "YOU
   HAVE WON THIS TIME BUT I WILL BE BACK.", complete at frame 13,150 and held
   for good.

**Timing:** power-on to the last input, the A press that fires the fatal shot
(frame 2,733, counting from 1; the frame numbers above count from 0), at the
PAL rate of 50.007 fps.

**Compared to:** nothing has been published or submitted for this game on
TASVideos. A [TAS by AZK-BAC](https://www.youtube.com/watch?v=R7sIhy4B4ho) plays the
whole Japanese version for points, about 34 minutes, another goal. The speedrun.com Any% record (Japanese NTSC
cartridge) is 26:47 by Darthclops (May 2024).

**Verify it:** BizHawk 2.11.1 (checked), NesHawk core with the region set to
PAL (NES > Sync settings > Region: PAL; the movie carries this setting too),
a standard controller in both ports, otherwise default settings, power-on
start, controllers 1 and 2 · ROM: Over Horizon (E) [!], SHA-1
1E68AC56F847B3520FF8959F2073EB2140C32A75 (as BizHawk shows it) · Movie file:
[over-horizon-debug.bk2](over-horizon-debug.bk2)

**Why the Reset on frame 0.** The run was searched on FCEUmm in PAL mode, not
on R.O.B. On NesHawk without the Reset, the game's first frame comes one frame
earlier than on FCEUmm, the game's frame counter runs one ahead for the whole
game, and the boss fight goes differently. With the Reset on frame 0 both
emulators start the game on the same frame; on FCEUmm the Reset changes
nothing.

No Game Genie is needed. quickerNES, BizHawk's default NES core, refuses this
PAL board, and BizHawk falls back to NesHawk. In BizHawk, after 3,049 frames
the core is destroyed and the 2 KB of RAM matches FCEUmm (PAL) in every byte
the game writes; the only differences are 109 bytes the game never writes,
which hold each emulator's power-on fill.
