# The Punisher – debug code in 1:36.19 (5,781 frames)

A tool-assisted speedrun made by AI agents (Claude) under human direction.

**Category: debug code.** Power-on to the ending, using the game's own
hidden code on controller 2, which lets Select end any stage or boss. No Game
Genie, RAM edits or emulator tricks. TASVideos does not accept this category
for publication.

**How:** The agents disassembled the ROM with R.O.B., an annotated 6502
disassembler ([github.com/sadovsky/rob](https://github.com/sadovsky/rob)), and
found the code (Down, B, A, B, Up, Down, Down, Right on controller 2 at the
mission screen). Programs they wrote searched for the loading-time savings.
No inputs were played or entered by a person.

## How the run works

1. **Opening:** Start is held from power-on and released for one frame,
   because the title's last check wants a new press.
2. **Frames 313-321: the code** on controller 2. Its last button and the shot
   at the first portrait land on the same frame.
3. **Select held:** the game checks it at the end of every pass through a
   stage or boss fight, so each one ends on its first pass. The code stays on
   for the whole game.
4. **Mission order:** Jigsaw, Colonel Kliegg, Sijo, Assassin, Hitman,
   Kingpin. The crosshair starts on the middle portrait, so only the Hitman
   needs aiming. Twelve moves end one pixel short of that portrait, and the
   screen shake from two warm-up shots covers the rest.
5. **Short taps before loads** change how long the game works before it waits
   for the next video frame, so some loads start a frame earlier (8 frames
   saved in all).
6. **Frame 5,781, the last input:** the Kingpin fight is skipped. The ending,
   score and staff list then play by themselves.

Most of what is left is stage cards and fades on fixed timers. The loading
savings are the best the searches found, not a proven minimum.

**Timing:** power-on to the last input (frame 5,781, counting from 1).

**Compared to:** [publication 4269](https://tasvideos.org/4269M) by
XTREMAL93, 59:00.50, plays the whole game normally; this run is in a different
category and does not replace it. None of its inputs are used.

**Verify it:** BizHawk 2.11.1 (checked), quickerNES core (its default NES
core), default settings, power-on start, controllers 1 and 2 · ROM: The
Punisher (USA), SHA-1 E1B29A14727391738B0A48C9AE409A76012EC2AC (as BizHawk
shows it) · Movie file: [punisher-debug.bk2](punisher-debug.bk2)
