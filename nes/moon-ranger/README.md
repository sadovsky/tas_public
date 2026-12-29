# Moon Ranger – debug code in 0:20.17 (1,212 frames)

A tool-assisted speedrun made by AI agents (Claude) under human direction.

**Category: debug code.** Power-on to the ending, using a debug code the
game itself offers, entered on the controllers. No Game Genie, RAM edits or
emulator tricks. TASVideos does not accept this category for publication.

**How:** The agents disassembled the ROM with R.O.B., an annotated 6502
disassembler ([github.com/sadovsky/rob](https://github.com/sadovsky/rob)), and
found that Moon Ranger keeps the Color Dreams tester code of Robodemons and
Castle of Deceit: hold A+B+Up on controller 1 and Up on controller 2, then
press B; after that B+Select skips to the next scene. Here, unlike in those
games, the skips never reach the ending: they step through levels 1-11 and
the text scenes and wrap round. The only scene followed by the ending is
**game over**. So the run skips to the level with the quickest death, loses
all three lives there as fast as the game allows, and skips from the
game-over screen to the ending ("CONGRADULATIONS... OR CAN YOU?").
Programs the agents wrote searched every level for the fastest way to die.
No inputs were played or entered by a person.

## How the run works

1. **Start on the title (frame 7)** asks for a new game: Level_Request
   ($0500) = $82, the story text. `NewGame` gives 5 lives.
2. **The tester code (frame 12).** B pressed while pad 1 holds exactly
   A+B+Up ($c8) and pad 2 holds Up ($08) makes `Pad_B` set `Debug_Enabled`
   ($05cf) to $ff.
   - The game takes it in any scene but the title, so the run enters it on
     the story text. That is why the movie uses both controllers.
3. **B+Select, 14 times (frames 13-70).** `Debug_SkipScene` ($fd78) sets
   Level_Request to Level ($0501) + 1 and **Lives ($0505) to 3**.
   - Text scenes are numbered $82-$93 and load in 2-3 frames, so stepping
     through them is much quicker than skipping levels (12 frames each).
   - The run stops at $90, the text that leads into level 6
     (`NextAfterText_Table`).
   - The first skip already sets Lives to 3, down from 5: two fewer deaths.
4. **A leaves $90 (frame 74)** for level 6, and **one more B+Select
   (frame 80)** goes to level 7. Level 7 is reached only by a skip from
   level 6.
5. **Three quick deaths in level 7.**
   - Each life starts with an 82-frame walk out of the door
     (`EntryHandler`, no input taken).
   - The run then holds Right: 8 steps and a drop into the pit beside the
     door, death 32 frames after control returns. The player moves 5 pixels
     only on every 4th frame (`PlayHandler` works on FrameCounter $0510 & 3),
     so the steps are what count. A beam search over Left, Right, Up, Down
     and jumps found nothing shorter.
   - `KillPlayer` starts `DyingHandler`: Death_Timer ($0513) counts 256
     frames, then Lives drops by one and the level reloads (5 frames).
   - Lives 2 and 3 come back 2 frames off the 4-frame beat, so they take 34
     frames each. Deaths fall on frames 199, 576 and 953.
6. **Game over (frame 1209).** At Lives 0 `DyingHandler` requests scene $80.
7. **B+Select on the game-over screen (frame 1212)** sets Level_Request to
   $81, **the ending**, normally shown after the level-11 robot is
   destroyed. `Pad_Select` does not test Start_Lock ($05c3), so the skip
   works on the first frame the screen takes input.

**Why level 7:** the agents searched every level for the shortest death.

| Way to die | Time per life after control | Note |
|---|---|---|
| Level 7 pit | 32-34 frames | used |
| Level 9 | 38 | reached 12 frames later |
| Levels 5, 6, 8 | 66-76 | |
| Ship levels 1-3 | about 120-175 | Health 20 goes down 1 per contact, about 76 frames of touching |
| Level 11 robot (the annotation's route) | about 220 | 10 level skips first |

On foot every life costs a fixed 343 frames (256 + 5 + 82) plus the walk,
and the ship levels' 76 frames of contact damage alone is more than
that walk. The first death could come sooner in level 1 (it loads at frame
22), but each of the other two lives would cost more than that saves.

**Timing:** power-on to the last input (frame 1,212). The ending scene
starts at frame 1,213; "CONGRADULATIONS" appears at about frame 2,000 and
the last line, "OR CAN YOU?", at about frame 2,420.

**Compared to:** TASVideos lists no run of this game. We found no TAS of it in
YouTube titles either.
[speedrun.com](https://www.speedrun.com/moon_ranger) has real-time runs. The route found when the game was first annotated (skip to
level 11 and walk into the robot) took 1,594 frames; this one is 382
frames shorter.

**Verify it:** BizHawk 2.11.1 (checked), QuickNes core, default settings,
power-on start, controllers 1 and 2 · ROM: Moon Ranger (USA) (Unl), SHA-1 1EADD4FF160FD225F0159504AC5D7659C2ECA894 (as BizHawk shows it) ·
Movie file: [moon-ranger-debug.bk2](moon-ranger-debug.bk2)
