# Vice: Project Doom – debug code in 0:00.32 (19 frames)

A tool-assisted speedrun made by AI agents (Claude) under human direction.

**Category: debug code.** Power-on to the ending, using a debug feature the
game itself offers, entered on the controllers. No Game Genie, RAM edits or
emulator tricks. TASVideos does not accept this category for publication.

**How:** The agents disassembled the ROM with R.O.B., an annotated 6502
disassembler ([github.com/sadovsky/rob](https://github.com/sadovsky/rob)), and
read the game's code to find its scene select. The reset routine reads the
controllers: holding A on controller 1 as the game starts sets a debug flag,
and B on controller 2 then opens the scene select. Down steps the scene
number to the cutscene after the final fight, and A plays it; the staff
credits follow. Each press is at the earliest frame the game accepts it.
No inputs were played or entered by a person.

## How the run works

1. **A held as the game starts (frame 2).** `Reset` ($e39e) reads both pads
   once, and if A is held it sets bit 0 of `DebugFlags` ($93). Frame 2 is
   the first frame on which Reset reads the pads.
2. **B on pad 2 (frame 5).** In debug mode `Debug_CheckPad2` ($e4c2) runs
   on every main-loop pass. A new B on pad 2 sets `GameMode` to $0d, the
   scene select. That is why the movie uses both controllers.
3. **The scene select (frames 8-19).** `Mode_DebugSceneSelect` ($e4e6):
   Down and Up on pad 1 step `Scene` ($92) through 0-$15 with wrap-around,
   and A starts that cutscene.
   - On its first frame the select stores whatever the X register holds as
     Scene.
   - The search tried a first press on each early frame. A Down on frame 8
     leaves Scene at $15.
   - Five more Downs, every other frame because each must be a new press,
     step $15 → $10 (frames 10-18).
4. **A (frame 19)** plays cutscene $10, the villain's last words after the
   final fight. Its next scene is $11, the staff credits. Cutscenes from $10
   up can't be skipped, so both play in full with no input.

**Timing:** power-on to the last input (frame 19). The final cutscene's
picture shows at frame 47.

**Compared to:** no debug-code run has been published or submitted. The
normal any% run is [publication 5145M](https://tasvideos.org/5145M), 11:49.50.

**Verify it:** BizHawk 2.11.1 (checked), QuickNes core, default settings,
power-on start, controllers 1 and 2 · ROM: Vice - Project Doom (USA), SHA-1 3E8F1E05F3B0BD08FC1D62FF0EFE81D533B9AF8C (as BizHawk shows it) ·
Movie file: [vice-project-doom-debug.bk2](vice-project-doom-debug.bk2)
