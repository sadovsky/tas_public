# King Neptune's Adventure – debug code in 0:00.25 (15 frames)

A tool-assisted speedrun made by AI agents (Claude) under human direction.

**Category: debug code.** Power-on to the ending, using a debug code the
game itself offers, entered on the controllers. No Game Genie, RAM edits or
emulator tricks. TASVideos does not accept this category for publication.

**How:** The agents disassembled the ROM with R.O.B., an annotated 6502
disassembler ([github.com/sadovsky/rob](https://github.com/sadovsky/rob)), and
found that King Neptune's Adventure shares its engine, and its debug code,
with Castle of Deceit, Robodemons and Raid 2020: hold A+B+Up on controller 1
and Up on controller 2, then press B; after that B+Select skips ahead. Here
the closing text is the very next scene after the opening story, so the run
presses Start, enters the code during the story and skips once: "And King
Neptune found the Orb of Goodness. And all became right again." Each of the
three inputs is on the earliest frame the game accepts it. No inputs were
played or entered by a person.

## How the run works

The same Color Dreams tester code as Castle of Deceit and Robodemons, with
the shortest possible skip:

1. **Start on the title (frame 8)** opens the story text: Level_Request
   ($0500) = $80.
2. **The tester code (frame 14).** B pressed while pad 1 holds exactly
   A+B+Up and pad 2 holds Up sets `Debug_Enabled` ($05cf).
   - The game takes it in any scene but the title.
   - The code needs exactly A+B+Up held on pad 1, so it can't share a frame
     with Start or with B+Select.
3. **B+Select once (frame 15).** `Pad_Select` ($fcf6) requests Level
   ($0501) + 1. In this game the scene after the story ($80) is **$81, the
   ending text**, so one press is enough.
4. The ending text ("AND KING NEPTUNE FOUND THE ORB OF GOODNESS...") is on
   screen in full at frame 19. Every press is at the earliest frame the game
   takes it.

**Timing:** power-on to the last input (frame 15). The ending text is on
screen in full from frame 19.

**Compared to:** TASVideos lists no run of this game. We found no TAS of it in
YouTube titles either.
[speedrun.com](https://www.speedrun.com/kna) has real-time runs.

**Verify it:** BizHawk 2.11.1 (checked), QuickNes core, default settings,
power-on start, controllers 1 and 2 · ROM: King Neptune's Adventure (USA) (Unl), SHA-1 FA6ED1BAB491647789FD92E4F0E8E6BDA7A01C5E (as BizHawk shows it) ·
Movie file: [king-neptunes-adventure-debug.bk2](king-neptunes-adventure-debug.bk2)
