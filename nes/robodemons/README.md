# Robodemons – debug code in 0:00.90 (54 frames)

A tool-assisted speedrun made by AI agents (Claude) under human direction.

**Category: debug code.** Power-on to the ending, using a debug code the
game itself offers, entered on the controllers. No Game Genie, RAM edits or
emulator tricks. TASVideos does not accept this category for publication.

**How:** The agents disassembled the ROM with R.O.B., an annotated 6502
disassembler ([github.com/sadovsky/rob](https://github.com/sadovsky/rob)), and
found that Robodemons keeps the same debug code as Raid 2020: hold A+B+Up on
controller 1 and Up on controller 2, then press B; after that B+Select skips
ahead. The run enters the code during the opening story text, before any
level loads, and steps through the story scenes with eight skips straight
to the text that follows the final boss: "And thus the demon Kull was
destroyed and his condemned souls were freed from Hell." No level is
played. No inputs were played or entered by a person.

## How the run works

1. **Start on the title (frame 8)** asks for a new game: Level_Request
   ($0500) = $80, the story text.
2. **The tester code (frame 17).** B pressed while pad 1 holds exactly
   A+B+Up ($c8) and pad 2 holds Up ($08) makes `Pad_B` set `Debug_Enabled`
   ($05cf) to $ff.
   - The game takes it in any scene but the title, so the run enters it
     during the story text instead of waiting for a level to load.
   - That is why the movie uses both controllers.
3. **B+Select, eight times (frames 18-54).**
   - With Debug_Enabled set, `Pad_Select` ($fd99) sets Level_Request to
     Level ($0501) + 1. It wraps only at $0f and $8b.
   - Text scenes are numbered $80 and up, so the same "next level" also
     steps through them: $81 to $87 are the gate titles, and **$88 is the
     ending text**, normally shown after King Kull falls in level 14.
   - Each press goes in as soon as the previous scene has loaded (one every
     5 or 6 frames). A press during a load is dropped.
4. The ending text ("AND THUS THE DEMON KULL WAS DESTROYED...") is on screen
   in full at frame 59. None of the 14 levels is played.

**Timing:** power-on to the last input (frame 54). The ending text is on
screen in full from frame 59.

**Compared to:** TASVideos lists no run of this game. On YouTube,
a [TAS by JkLoser](https://www.youtube.com/watch?v=svi40D8PXhU) (2017, about
7:40) plays the whole game, which is another goal.

**Verify it:** BizHawk 2.11.1 (checked), QuickNes core, default settings,
power-on start, controllers 1 and 2 · ROM: Robodemons (USA) (Unl), SHA-1 1BEBBDA9F3F6019C5A32028F684E97E3BCEE09AD (as BizHawk shows it) ·
Movie file: [robodemons-debug.bk2](robodemons-debug.bk2)
