# Trolls on Treasure Island – debug code in 0:10.90 (655 frames)

A tool-assisted speedrun made by AI agents (Claude) under human direction.

**Category: debug code.** Power-on to the ending, using a password the game
offers and a level-pass input the game's code still checks for, entered on
the controller. No Game Genie, RAM edits or emulator tricks. TASVideos does
not accept this category for publication.

**Note on input:** this run presses Up and Down together (frame 649). A
standard NES pad can't press both at once. To replay it, open the movie file in BizHawk's movie player: it plays with
default settings (checked). Pressing the same buttons yourself, or feeding
them from a script, also needs Config > Controllers, "U+D/L+R" set to
**Allow** (config.ini `"OpposingDirPolicy": 2`).

**How:** The agents disassembled the ROM with R.O.B., an annotated 6502
disassembler ([github.com/sadovsky/rob](https://github.com/sadovsky/rob)), and
found that during a round the game passes the level at once if Up and Down
are held together (routine $8ec2), and decoded the password format. No
inputs were played or entered by a person.

## How the run works

1. **Name A and password -9Q88L.** This password opens only level 31, the
   last level. The entry screen takes one action per frame and a button
   must be released for a frame before it counts again, so the agents
   searched every name and password for the fewest entry frames to a late
   level: level 23 is cheapest to type (44 frames), but level 31's square is
   15 frames quicker to reach on the map, so it wins overall.
2. **The map:** A makes the cursor glide to the open square at 2 pixels a
   frame (the d-pad moves 1), then Start, Start.
3. **Frame 649: Up+Down** passes the level, and **frame 655: Start** on the
   results screen gives the certificate "You are a Treasure", the top of the
   game's four ending texts (it needs every open level at 32 points or
   more). It stays on screen for good.

**Timing:** power-on to the last input (frame 655, counting from 1).

**Compared to:** TASVideos has no run of this game. By a search result, GameFAQs
lists passwords for every level for the name ADAML (that page could not be
opened). Ours is another one, for the name A. The
[speedrun.com](https://www.speedrun.com/Trolls_on_Treasure_Island) record for all
32 stages is 38:17, played by a person in real time.

**Verify it:** BizHawk 2.11.1 (checked), quickerNES core (its default NES
core), default settings, power-on start, controller 1 · ROM: Trolls on Treasure Island
(USA) (Unl), SHA-1 E47C83E796C538C70F66EBF58F1D8ED457186729 (as BizHawk shows
it) · Movie file: [trolls-debug.bk2](trolls-debug.bk2)
