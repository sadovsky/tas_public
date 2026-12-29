# Wurm: Journey to the Center of the Earth – debug code in 0:22.91 (1,377 frames)

A tool-assisted speedrun made by AI agents (Claude) under human direction.

**Category: debug code.** Power-on to the ending, using a debug code the game
itself offers, entered on the controllers (controller 2 included). No Game
Genie, RAM edits or emulator tricks. TASVideos does not accept this category
for publication.

**How:** The agents disassembled the ROM with R.O.B., an annotated 6502
disassembler ([github.com/sadovsky/rob](https://github.com/sadovsky/rob)), and
found a debug mode on the title screen: hold A+B+Up on controller 1 and
A+B+Down on controller 2. Then B steps through the 20 stages, Select toggles
invincibility ("TEST") and Start skips the password. The run goes straight to
the last stage, the final boss. No inputs were played or entered by a person.

## How the run works

1. **The code on frame 13.** Its own B press already counts as the first
   stage step; 18 more B presses (frames 15-49) reach stage $13, the last.
   Stepping past it wraps to stage 0, and only the story scene after stage
   $13 starts the ending, so the final boss can't be skipped.
2. **Select on the title, six times, for timing only.** Each Select plays a
   sound, which changes how many frames the stage load lags. A search over
   which title frames get Select moved the ending's start 16 frames earlier.
   Six presses leave invincibility **off**; it is never used.
3. **The final boss is beaten by talking.** Shots never hit until the
   POSSIBILITY meter reaches 100%. The boss's TALK menu is a choice tree in
   the ROM (bank 13, $b219); the only way to 100% is four talks: GREEN +10,
   RED +40, YELLOW +20, BLUE +30. Holding A while a reply types prints one
   letter a frame.
4. **One hit.** Select leaves the menu, and Right+A two frames later is the
   earliest hit; one hit beats the boss.
5. **The last story scene** takes 10 presses (one 617-frame animation in it
   can't be shortened). Its last press, frame 1,377, is the last input; the
   ending starts on its own at frame 1,387 and ends on THE END.

**Timing:** power-on to the last input (frame 1,377).

**Compared to:** TASVideos lists no run of this game. We found no TAS of it in
YouTube titles either.
[speedrun.com](https://www.speedrun.com/wurm) has real-time runs.

**Verify it:** BizHawk 2.11.1 (checked), quickerNES core (its default NES
core), default settings, power-on start, controllers 1 and 2 · ROM: Wurm -
Journey to the Center of the Earth! (USA), SHA-1 476B75145BE6228100576AAF5EA330E7E8648255 (as BizHawk shows it) ·
Movie file: [wurm-debug.bk2](wurm-debug.bk2)
