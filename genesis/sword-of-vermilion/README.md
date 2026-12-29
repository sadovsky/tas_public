# Sword of Vermilion (Genesis, PAL) - two cut saves to the ending in 4:20.37 (12,941 frames)

Tool-assisted run made by AI agents (Claude) under human direction.

**This is not a normal playthrough.** The console is reset twice while the
game is saving. The damaged save makes the game believe that its whole story
is over, and the ending starts in the first town.

| Run | Time | Frames | Movie file |
|---|---|---|---|
| Two cut saves, PAL (the faster of the two) | 4:20.37 | 12,941 | [half-save-pal-v2.bk2](half-save-pal-v2.bk2) |
| The same without a console reset, by the game's test menu, PAL | 4:22.57 | 13,050 | [no-reset-pal.bk2](no-reset-pal.bk2) |

Everything here is about the faster run, except the section about the second
one below.

**Category: save corruption with console resets.** Not ACE, no password, no
debug code. The game is unmodified: no cheat device, no memory edits.
Controller 1 only.

**What it needs, said openly:**

- **Two resets during saving** (movie frames 10,039 and 11,144).
- **PAL mode**, 49.70 frames a second. At 60 Hz the agents could not make the
  first cut work.
- **Save memory filled with $FF at power-on**, as BizHawk does it for a new
  cartridge. What a real, never used cartridge holds was not checked.
- **Not tested on a console.**

## How the run works

1. **The hero is called L_vlNU.** A program looked for this name; step 4 says
   why.
2. **The way to the church.** Fastest text speed, home to the father (the
   church stays closed until he has told his secret), then Herbs from the item
   shop.
3. **The first cut.** The church writes the save twice: a main copy with a
   16-bit checksum, then a backup copy of 672 bytes. Reset comes when 146 bytes
   of the backup are written. The rest is still $FF.
4. **Why the half copy is accepted.** Its checksum was never written, so it
   reads $FFFF. With the name L_vlNU, the checksum of the half copy is $FFFF.
   The name also makes the main copy's checksum take longer to compute, so the
   backup starts later and stops at the right byte.
5. **The second cut.** The game loads the good main copy. The Herbs are thrown
   away, so the data are different, and the game is saved in the same place.
   Reset comes before the new checksum is written. Now the main copy is bad.
6. **Everything has happened.** On the third start the game rejects the main
   copy and uses the backup. The missing part is read as $FF, and for an event
   flag that means yes. One of these flags is $FFC77E: the sixteen rings were
   used at the throne.
7. **A fight that the run wants to lose.** Another flag starts a boss fight at
   once. The hero's dexterity was read as $FFFF instead of 103, so the hero
   walks more than 11 times faster than normal, straight into the dragon, and
   loses in 128 frames.
8. **The ending.** The hero wakes up in the church and throws the Herbs away
   (the backup still has them). When that menu closes, the game checks $FFC77E
   and starts its ending. The rest plays without input: the last scene, the
   staff and END.

**Timing:** power-on to the last input, at 49.7015 frames a second. The ending
starts on frame 12,948. Not proven to be the shortest.

## The second run: no console reset

The last lines of the staff roll say "PUT IN YOUR PAD ON THE 2P SIDE AND PUSH
A B C START". This opens a test menu (input, sound and C.R.T. test, EXIT). The
menu is known: Sega Retro and Almar's Guides list the combination.

- **It also cuts a save.** The game checks for the combination in the vertical
  blank and doesn't ask what is going on. The save that was running never goes
  on.
- **EXIT restarts the game** and leaves the save memory as it is. So controller 2
  presses A, B, C and Start twice (frames 10,066 and 11,212), and
  controller 1 leaves the menu by EXIT. The console's Reset is never pressed.
- **Another name, another item.** The menu stops the save at other bytes than
  Reset. This hero is called --X9jM and carries a Candle instead of Herbs, and
  the backup copy stops at 144 bytes. The rest is as in the first run.
- **Category: debug code.** It uses the game's test menu. It is 109 frames slower.
  PAL mode and save memory filled with $FF are still needed.

The ending starts on frame 13,057. Not proven to be the shortest. We did not
find this use of the menu on speedrun.com, on the TASVideos forum page of the game,
or in web and YouTube searches.

**Other runs, with another goal:** [publication 4331M](https://tasvideos.org/4331M)
by janus plays the whole story in 1:33:23.86. On speedrun.com, played by a
person in real time, the fastest we saw (2026-12-29) are 1:59:40 (Glitched) and
2:21:40 (Glitchless), both by Gusquelconque. The TAS and the Glitched category
use the dark sword glitch, which raises the hero's strength and has nothing to
do with saving. It is mentioned in the
[TASVideos forum](https://tasvideos.org/Forum/Topics/1593) in 2007 (nifboy),
and janus explains it there in 2014. We did not find the save trick on
TASVideos, on speedrun.com or in a YouTube search.

**Verify it:** BizHawk 2.11.1, its own movie player, Genplus-gx core, power-on
start · ROM: Sword of Vermilion (USA, Europe), SHA-1
C18FC75E0C5FA0E98C8664903E978EC4F73EF5D2. The movie sets PAL and
goes on without input to the END screen (26,948 frames in all, first run). Not tested in
another emulator or on a console.

The second run was played twice in the same BizHawk version, from power-on to
the END screen. In one of the two we compared the work RAM with our own copy of
the core: equal at all 272 marks, one every 100 frames.

**Credits:** The agents read how the game saves in the
[disassembly by RAMPKORV](https://github.com/RAMPKORV/sword-of-vermilion-disassembly). The movie was made with programs the agents wrote; no inputs were
played or entered by a person.
