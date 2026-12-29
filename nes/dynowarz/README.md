# Dynowarz: Destruction of Spondylus – debug code in 0:00.52 (31 frames)

A tool-assisted speedrun made by AI agents (Claude) under human direction.

**Category: debug code.** Power-on to the ending, using a password the game
itself offers, entered on the controller. No Game Genie, RAM edits or
emulator tricks. TASVideos does not accept this category for publication.

**How:** The agents disassembled the ROM with R.O.B., an annotated 6502
disassembler ([github.com/sadovsky/rob](https://github.com/sadovsky/rob)), and
read the password table: 12 four-digit entries, no checksum. Seven start the
seven stages; the others open an invisible area select (0916), a sound test
(1965), weapon cycling (8708), a dinosaur viewer (7777) and, with **9425**,
the ending itself. No inputs were played or entered by a person.

## How the run works

1. **Frame 6: Up+Start.** Frame 6 is the first frame the title menu reads
   the controller. Up moves the cursor to PASS WORD (CONTINUE is skipped
   while no stage has been played) and Start, in the same frame, opens it.
2. **Frames 7-29: the digits 9, 4, 2, 5.** A press only counts when it is
   the only new button that frame, so pressing the same button twice needs a
   released frame between. The cheapest sequence is 15 presses (Down, Right,
   Up x4, Right, Up x2, Right, Up x5) plus 8 release frames.
3. **Frame 30: Start.** It can't share the last digit's frame. The game
   looks the number up in its table and jumps to the ending: the credits from
   frame 131, then "THE END - CONGRATULATIONS! YOU'VE FINISHED ANOTHER GREAT
   GAME FROM BANDAI" at frame 1,233, which loops for good.

**Timing:** power-on to the last input (frame 31, counting from 1).

**Compared to:** TASVideos has no run of this game. The password was known before:
by a search result, NES World lists 9425 for the ending, and 8708, 1965 and 7777,
too (that page could not be opened). The
[speedrun.com](https://www.speedrun.com/dynowarz_destruction_of_spondylus) record
for the whole game is 17:34, played by a person in real time.

**Verify it:** BizHawk 2.11.1 (checked), quickerNES core (its default NES
core), default settings, power-on start, controller 1 · ROM: Dynowarz -
Destruction of Spondylus (USA), SHA-1 8E7F88EB94441B75B4F46563AEFDA94FBF307AD3 (as BizHawk shows it) ·
Movie file: [dynowarz-debug.bk2](dynowarz-debug.bk2)
