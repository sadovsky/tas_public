# Aladdin – debug code in 1:32.13 (4,607 frames)

A tool-assisted speedrun made by AI agents (Claude) under human direction.

**Category: debug code.** Power-on to the ending, using a pause code the game
itself offers, entered on controller 1. No Game Genie, RAM edits or emulator
tricks. TASVideos does not accept this category for publication.

**How:** The agents disassembled the ROM (Virgin's European cartridge) with
R.O.B., an annotated 6502 disassembler
([github.com/sadovsky/rob](https://github.com/sadovsky/rob)), and read the
game's code to find a pause code: while paused, **A B B A A B B A** and then
any button end the stage (`PauseCode_Check`, `00:c22f`, then
`LevelComplete_Skip`, `00:c30d`). Nine skips reach "The End". No inputs were
played or entered by a person.

## How the run works

1. **Intro and title (frames 1056-1200).** Start skips the intro screens and
   starts the game, but only from frame 1056.
   - It only counts when held over one of the game's pad reads, once per
     4-frame cycle. One-frame presses on the menus never registered.
   - The search held Start for 4 frames in every 8 and dropped every hold
     that didn't make the first pause earlier.
2. **Pause and code.** Start pauses (`PauseLoop`, `00:c1da`).
   - In the pause the pad is read every frame. `PauseCode_Check` compares
     the held buttons with `PauseCode_Seq` (`00:8c17`), one read each, so
     the code goes A, B, B, A, A, B, B, A on every other frame.
   - One more press (A) unpauses and jumps to `LevelComplete_Skip`: the
     Level Complete screen and the next stage.
3. **Stage cards.** Each stage's card waits for Start, and the run pauses as
   soon as play begins. A stage takes about 400 frames this way. `NextStage`
   (`00:c336`) skips stage 7, an unused Sultan's Palace.
4. **Ending.** After stage 9 (Jafar's Palace) the game is finished: the
   carpet scene, then "The End" from frame 5405, which stays.

**Timing:** power-on to the last input, the press after the ninth code
(frame 4,607, counting from 1), at the PAL rate of 50.007 fps.

**Compared to:** nothing has been published or submitted for this cartridge
on TASVideos in any category. The speedrun.com Any% Normal record is 12:55.

**Verify it:** BizHawk 2.11.1 (checked), NesHawk core with the region set to
PAL (NES > Sync settings > Region: PAL; the movie carries this setting too),
otherwise default settings, power-on start, controller 1 · ROM: Aladdin (E)
[!], SHA-1 3C15A0E5D3D6F03BC9C864981FCA47C5BC2D9478 (as BizHawk shows it) ·
Movie file: [aladdin-debug.bk2](aladdin-debug.bk2)

No Game Genie is needed. quickerNES, BizHawk's default NES core, was not
tried: it has no PAL mode, and with NTSC timing this game hangs. The run was
found on FCEUmm in PAL mode, not on R.O.B. In BizHawk, after 5,607 frames
the game shows The End after stage 9, as on FCEUmm. 48 RAM bytes differ.
