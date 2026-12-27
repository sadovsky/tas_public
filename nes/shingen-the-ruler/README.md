# Shingen the Ruler – debug code in 0:03.66 (220 frames)

A tool-assisted speedrun made by AI agents (Claude) under human direction.

**Category: debug code.** Power-on to the ending, using the developer ending
viewer the game itself offers: A+B on controller 1 at power-on, then
Left+Right+A on controller 2 when the logo ends. No Game Genie, RAM edits or
emulator tricks. TASVideos does not accept this category for publication.

**Note on input:** controller 2 presses Left and Right together. A standard NES pad can't press
both. To replay the run, open the movie file in BizHawk's movie player: it plays with
default settings (checked). Pressing the same buttons yourself also needs Config >
Controllers, "Opposing directions" set to **Allow** (config.ini `"OpposingDirPolicy": 2`).

**How:** The agents disassembled the ROM with R.O.B., an annotated 6502
disassembler ([github.com/sadovsky/rob](https://github.com/sadovsky/rob)), and
read the power-on code: it arms a debug combo if controller 1 holds exactly
A+B on the one frame it samples the pads, and after the Hot-B logo it reads
controller 2 once for a sound test or one of three endings. The run picks
ending 0, the win ending. No inputs were played or entered by a person.

## How the run works

1. **Frame 3: A+B on controller 1.** `Main_PowerOn` ($0c:9800) samples both
   pads once: if controller 2 is idle, `DebugCombo_Armed` ($0520) = pad 1 -
   3, which is 0 only for exactly A+B. Frame 3 is the frame it reads; a
   press on frames 0-2 or 4 and later alone does nothing.
2. **Frame 218: Start.** The Hot-B logo waits 240 frames and accepts Start
   or Select only when its timer ($90) is below $30, after 192 frames. 218
   is the first frame that skips it.
3. **Frame 219: Left+Right+A on controller 2.** `DebugCombo_Check`
   ($0c:987e) reads controller 2 on the frame after the skip.
   - $83 (Right+A+B) opens a sound test; $C1-$C3 (Left+Right with A, B or
     both) set `EndingIndex` ($0500) to 0, 1 or 2 and jump to `PlayEnding`.
   - Start and the pad-2 press can't share frame 218: the check reads the
     pad one frame later.
4. **The ending plays by itself:** the unification text, the credits and
   the END card at frame 10,918, which holds.

**Is it "the ending"?** Ending 0 is the game's win ending, the one shown
when the player owns all 21 provinces. Endings 1 ("The TAKEDA Family
fell!") and 2 ("KATSUYORI died here!") are the two losing endings, so 0 is
the one that counts. But the viewer jumps there without any play, and it
shows: this path never sets the year, so the year line prints garbage ("It
was in AM?.1535. SHINGEN was 55 years old."). The lord named depends on
controller 1 at frame 219: with no A or B held it is SHINGEN, with A or B
it is KATSUYORI, his heir. The run keeps SHINGEN.

**Timing:** power-on to the last input (frame 220, counting from 1; the
frame numbers above count from 0).

**Compared to:** no TAS of this game has been published. speedrun.com's two
categories are timed to the final battle.

**Verify it:** BizHawk 2.11.1 (checked), quickerNES core (its default NES
core), default settings, power-on start, controllers 1 and 2 · ROM: Shingen The Ruler, SHA-1
16D13F703A281F19C56FB86C09D642D3D090B8AE (as BizHawk shows it) ·
Movie file: [shingen-the-ruler-debug.bk2](shingen-the-ruler-debug.bk2)
