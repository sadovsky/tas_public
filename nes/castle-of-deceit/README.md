# Castle of Deceit – debug code in 0:00.93 (56 frames)

A tool-assisted speedrun made by AI agents (Claude) under human direction.

**Category: debug code.** Power-on to the ending, using a debug code the
game itself offers, entered on the controllers. No Game Genie, RAM edits or
emulator tricks. TASVideos does not accept this category for publication.

**How:** The agents disassembled the ROM with R.O.B., an annotated 6502
disassembler ([github.com/sadovsky/rob](https://github.com/sadovsky/rob)), and
found that Castle of Deceit shares its engine, and its debug code, with
Robodemons and Raid 2020: hold A+B+Up on controller 1 and Up on controller 2,
then press B; after that B+Select skips ahead. The run enters the code during
the opening story text, before any level loads, and steps through the story
scenes with nine skips to the closing text: "...Well done! Well played!
Congratulations". None of the 24 levels is played. No inputs were played or
entered by a person.

## How the run works

It uses the same Color Dreams tester code and scene-skip trick as the
Robodemons and Raid 2020 runs:

1. **Start on the title (frame 8)** opens the story text: Level_Request
   ($0500) = $80. Frame 7 is too early; the title ignores it.
2. **The tester code (frame 15).** B pressed while pad 1 holds exactly
   A+B+Up and pad 2 holds Up sets `Debug_Enabled` ($05cf). It works during
   text scenes, so there is no level to wait for. That is why the movie uses
   both controllers.
3. **B+Select, nine times (frames 16-56, one every 5 frames).**
   - With Debug_Enabled set, `Pad_Select` ($fd84) requests Level ($0501) +
     1. Text scenes are numbered $80 and up, so the presses step $81 to $88
     (the castle titles) and land on **$89, the ending text**.
   - Each press goes in as soon as the previous scene has loaded.
4. The ending text is on screen in full at frame 62. None of the 24 levels
   is played.

**Timing:** power-on to the last input (frame 56). The ending text is on
screen in full from frame 62.

**Compared to:** TASVideos lists no run of this game. We found no TAS of it in
YouTube titles either.
[speedrun.com](https://www.speedrun.com/Castle_of_Deceit) has real-time runs.

**Verify it:** BizHawk 2.11.1 (checked), QuickNes core, default settings,
power-on start, controllers 1 and 2 · Movie file:
[castle-of-deceit-debug.bk2](castle-of-deceit-debug.bk2)

**ROM: use a header-fixed copy.** The common dump of Castle of Deceit (USA)
(Unl) has a wrong iNES header that says mapper 7; the board is Color Dreams
(mapper 11). The movie was made on a copy with header byte 6 set to $B1
(mapper 11, vertical mirroring); the ROM data is unchanged.

| File | iNES mapper | Whole-file SHA-1 (as BizHawk shows it) |
|---|---|---|
| Header fixed (movie made on this) | 11 | 0DDF18B2EB1C9D44829B9EB19D2655A310FECF68 |
| Dump as commonly found | 7 | 9BFFD52F8A02D7ED1BE8AC32AEC97BFB76CD6847 |

The run also reached the same ending on the unfixed dump in our check, but
BizHawk then reports a hash that does not match the movie's.
