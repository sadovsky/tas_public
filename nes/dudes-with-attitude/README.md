# Dudes With Attitude – debug code in 0:21.08 (1,267 frames)

A tool-assisted speedrun made by AI agents (Claude) under human direction.

**Category: debug code.** Power-on to the ending, using the game's own
password, entered on the controller. No Game Genie, RAM edits or emulator
tricks. TASVideos does not accept this category for publication.

**How:** The agents disassembled the ROM with R.O.B., an annotated 6502
disassembler ([github.com/sadovsky/rob](https://github.com/sadovsky/rob)), and
read the password decoder. A password stores the four levels the player may
play next. When one of them is above 25, the game treats every other level
as already passed. So one password leaves a single level between power-on and
the ending. A program the agents wrote picked the level and the
name-and-password pair that are quickest to enter. A beam search over the
controller, frame by frame, then cleared that level. No inputs were played
or entered by a person.

## How the run works

1. **Title and menu.** The title ignores Start until frame 331. On the menu
   (a 2x2 grid), Down moves from One Player to Password (frame 338). The
   game does not read the frame after a press, so Start comes on 340.
2. **The name "B-" (frames 345-349).** The entry screen ignores Start in the
   name box for 5 frames, so letters typed then are free. The decoder XORs
   the name into the password (`OpenLevels[i] = name[i] XOR name[i+4] XOR
   (pw[i] XOR pw[5]) XOR key[i]`). The name changes which password is
   needed. With "B-", the password is 2 frames cheaper than with a blank
   name.
3. **The password BP5G8W (frames 351-427).** Every letter starts at "-" and
   Up/Down step one letter per new press, wrapping at 32. A letter k costs
   min(k, 32-k) presses with a release frame between them. Right, which
   moves the cursor, fits into one of those release frames. Up and Right on
   the same frame only change the letter.
4. **What it opens.** BP5G8W with "B-" decodes to open levels 0, 28, 2, 0.
   28 is above 25, so `Password_Check` sets AllPassed ($04a9). Every level
   is then marked passed except the entries larger than their slot number:
   only level 28, Sleeping Dogs. The level number can't leave the 0-31 range
   (the XOR key bytes are all below 32), so no password opens zero levels.
   The open level must be one of 26-31.
5. **To the level (frames 428-486).** Start confirms (428). Start chooses One
   Player (436) and Start the dude (440). On the map, A sends the cursor to
   the open level's square at 2 pixels a frame (446). Start enters (473),
   Start skips the intro (479), and A starts the round on the first frame
   it is read (486).
6. **Sleeping Dogs: 2 jewels, then the door.** The dude runs left and right
   on its own. Up or Down only acts when the dude stands on the 16-pixel
   grid, and a single-frame press moves it one row. That is why the input
   is lone U and D presses 7, 15 or 23 frames apart.
   - Hidden walls ($d4 in the board) show and bounce the dude on the first
     touch. After that, running into one pushes it a cell. The left jewel
     sits behind a full column of hidden walls. The run reveals the wall in
     row 4 (frame 514) and pushes it left twice (602, 778) to get through.
   - Right jewel at frame 674, left jewel at 946. JewelsLeft ($c8) reaches
     0 and the door appears at the bottom right. The dude is through it at
     1,258. The dogs chase the dude the whole time.
7. **The ending.** With the dude gone, Start ends the round (1,259). `Round_Passed`
   counts PassedCount ($04c8) = 32. Start on the results screen
   (1,267) shows "You've Got Attitude", with the name above it.

**Why level 28:** the open level must be 26-31. Express Route (31) also has
only 2 jewels, but they are hidden inside a ring of deadly ice. Each one needs
the dude's colour to match, which takes a trip to a different coloured jar
first. The full search's best was 1,188 frames for that round. Sleeping Dogs
took 773 (beam search of 15,000 states). The other open-able levels have 14
to 95 jewels.

**No Up+Down skip:** Trolls on Treasure Island, built on the same program,
passes a round when a controller holds Up+Down. Dudes With Attitude has no
such check (read from the code, and holding Up+Down in a round does
nothing).

**Timing:** power-on to the last input (frame 1,267), the Start that shows
the ending screen.

**Compared to:** TASVideos has no run of this game. Passwords for every level were
published before, for the name CDB
([Console Database](https://www.consoledatabase.com/cheats/nes/dudeswithattitude/)).
Ours is another one, for the name "B-". The
[speedrun.com](https://www.speedrun.com/dudes_with_attitude) record for all 32
stages is 23:48, played by a person in real time.

**Verify it:** BizHawk 2.11.1 (checked), QuickNes core, default settings,
power-on start, controller 1 · ROM: Dudes With Attitude (USA) (Unl), SHA-1
3C1AF9BC625E179192658A3141425337FE1CFA8C (as BizHawk shows it) · Movie file:
[dudes-with-attitude-debug.bk2](dudes-with-attitude-debug.bk2)
