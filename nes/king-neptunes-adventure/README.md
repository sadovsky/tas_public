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

**Timing:** power-on to the last input (frame 15). The ending text is on
screen in full from frame 19.

**Compared to:** nothing has been published or submitted for this game in
any category.

**Verify it:** BizHawk 2.11.1 (checked), QuickNes core, default settings,
power-on start, controllers 1 and 2 · ROM: King Neptune's Adventure (USA) (Unl), SHA-1 FA6ED1BAB491647789FD92E4F0E8E6BDA7A01C5E (as BizHawk shows it) ·
Movie file: [king-neptunes-adventure-debug.bk2](king-neptunes-adventure-debug.bk2)
