# The Legend of Prince Valiant – debug code in 2:08.12 (6,407 frames)

A tool-assisted speedrun made by AI agents (Claude) under human direction.

**Category: debug code.** Power-on to the ending, using a hidden cheat the
game itself offers, entered on controller 1. No Game Genie, RAM edits or
emulator tricks. TASVideos does not accept this category for publication.

**How:** The agents disassembled the ROM with R.O.B., an annotated 6502
disassembler ([github.com/sadovsky/rob](https://github.com/sadovsky/rob)), and
read the game's code to find a cheat on the attract story screen: Select, Up,
Left, Right, Down, Left. With it on, holding exactly B+Select+Down ends the
current level. The run uses it in all five levels. No inputs were played or
entered by a person.

## How the run works

1. **Cheat (frames 327-332).** The story text is one of the attract screens
   after the title (`StoryScreen`, `06:99ce`). `CheatCode_Check` (`06:9ce2`)
   compares each new press with `CheatCode_Buttons` (`06:9d34`), and a press
   on each frame works. `CheatOn` ($0284) becomes $ff and the screen flashes
   grey.
2. **Start (frame 352).** A on the attract screen starts a new game
   (`Title_StartGame`, `06:9af8`).
3. **Each level: B+Select+Down.**
   - Pressed together, the new B skips the level's story text
     (`StoryScreen_Level`, `06:a0ce`).
   - Held, the level loop's `CheatLevelSkip` (`07:c301`) sees exactly
     B+Select+Down held and sets `LevelDone` ($f3) to $7f. The hold is
     released on that frame (33 to 48 frames per level).
   - Holds start at frames 397, 1800, 3049, 4812 and 6373.
   - The game then plays 240 frames of music and the tally, neither of
     which reads the pad, and moves to the next level. Most of the run's
     time is this fixed wait.
4. **Ending.** After the fifth level the game shows the ending text (from
   frame 8332, `07:c1e6`), which scrolls until the game goes back to the
   title at frame 10256.

**Timing:** power-on to the last input, the end of the level-5 hold (frame
6,407, counting from 1), at the PAL rate of 50.007 fps.

**Compared to:** nothing has been published or submitted for this game on
TASVideos in any category. The speedrun.com Any% PAL record is 23:16.

**Verify it:** BizHawk 2.11.1 (checked), NesHawk core with the region set to
PAL (NES > Sync settings > Region: PAL; the movie carries this setting too),
otherwise default settings, power-on start, controller 1 · ROM: Legend of
Prince Valiant, The (E), SHA-1 1586D84972B46844D8665B931E34D155E11F3A02 (as
BizHawk shows it) · Movie file:
[legend-of-prince-valiant-the-debug.bk2](legend-of-prince-valiant-the-debug.bk2)

The run was found on FCEUmm in PAL mode, not on R.O.B. In BizHawk, after
8,407 frames the game is on level 5 with the cheat on and the ending text on
screen, as on FCEUmm. 261 RAM bytes differ, mostly the text scroller's
state.
