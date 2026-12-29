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

## How the run works

1. **Start on the title (frame 547)**, as soon as the attract flag (bit 7
   of $7f) has cleared.
2. **The pad-2 code (frames 548-563).** Hold Select+Down on pad 2, tap B
   three times, then release.
   - `DebugCode_Check` ($d4d5) counts B releases in `DebugCode_Count` ($38)
     and then sets `DebugCode_On` ($39) to 3.
   - Until then `ReadJoypads` only lets pad 2's B, Select and Down through.
   - A new game clears the flag, so the code has to go in after Start.
3. **Eight jump-and-leave cycles on pad 2.**
   - In space, A+Start+Right makes `Scene_Cockpit_Update` ($826e) jump
     straight to the planet scene.
   - Pressed again during the descent, 343 frames later,
     `Side_DebugSkip`/`LeavePlanet` ($eec4/$f670) sets LeavingPlanet
     ($03a7). The climb-out plays.
   - The next space scene is a new star system: `Sector_Init` adds $10 to
     `Sector_Hi` ($84). The next jump is taken 414 frames later.
   - Jumps at frames 564, 1322, 2080, 2838, 3596, 4354, 5112 and 5870.
     Leaves at 907, 1665, 2423, 3181, 3939, 4697, 5455 and 6213.
4. **The ending.** After system 7, `Sector_Init` would go to system 8 and
   takes the final branch instead ($bfc5, sets $0692): HOME AGAIN and the
   closing texts. The ship never flies, fights or lands under player
   control.

Each step is at the earliest frame the game takes it, checked in RAM.

**Timing:** power-on to the last input (frame 6,213). The ending text ("THE
PEOPLE OF EARTH WELCOME YOU... HOME AGAIN") shows at frame 7,035.

**Compared to:** TASVideos lists no run of this game. We found no TAS of it in
YouTube titles either.
[speedrun.com](https://www.speedrun.com/destination_earthstar) has real-time runs.

**Verify it:** BizHawk 2.11.1 (checked), QuickNes core, default settings,
power-on start, controllers 1 and 2 · ROM: Destination Earthstar (USA), SHA-1 69CA48C3A8F6CCDA31DF7A7EA280077287C85585 (as BizHawk shows it) ·
Movie file: [destination-earthstar-debug.bk2](destination-earthstar-debug.bk2)
