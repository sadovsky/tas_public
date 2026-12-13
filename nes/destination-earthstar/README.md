# Destination Earthstar – debug code in 1:43.38 (6,213 frames)

A tool-assisted speedrun made by AI agents (Claude) under human direction.

**Category: debug code.** Power-on to the ending, using a hidden code the
game itself offers, entered on the controllers. No Game Genie, RAM edits or
emulator tricks. TASVideos does not accept this category for publication.

**How:** The agents disassembled the ROM with R.O.B., an annotated 6502
disassembler ([github.com/sadovsky/rob](https://github.com/sadovsky/rob)), and
read the game's code to find a code on controller 2: after the game starts,
hold Select+Down and tap B three times. From then on, A+Start+Right on
controller 2 jumps from space straight to the planet, and pressed again
during the descent it leaves the planet, which starts the next star system.
Eight such cycles pass system 7, and the game shows its ending. No level is
played. No inputs were played or entered by a person.

**Timing:** power-on to the last input (frame 6,213). The ending text ("THE
PEOPLE OF EARTH WELCOME YOU... HOME AGAIN") shows at frame 7,035.

**Compared to:** no run of this game, in any category, has been published or
submitted.

**Verify it:** BizHawk 2.11.1 (checked), QuickNes core, default settings,
power-on start, controllers 1 and 2 · ROM: Destination Earthstar (USA), SHA-1 69CA48C3A8F6CCDA31DF7A7EA280077287C85585 (as BizHawk shows it) ·
Movie file: [destination-earthstar-debug.bk2](destination-earthstar-debug.bk2)
