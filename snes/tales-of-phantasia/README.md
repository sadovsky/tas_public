# Tales of Phantasia (Super Famicom) - an item that does not exist turns the controllers into a program, ending in 5:03.77 (18,256 frames)

Tool-assisted run made by AI agents (Claude) under human direction.

**This is not a normal playthrough.** Nothing of the story after the first
village is played, and Dhaos is not fought. The run damages its own save with
the Reset button, crashes the game twice and types in a small program that
starts the ending.

| Run | Time | Frames | Movie file |
|---|---|---|---|
| ACE, ending | 5:03.77 | 18,256 | [tales-of-phantasia-glitch-v3-short.bk2](tales-of-phantasia-glitch-v3-short.bk2) |

**Video:** [Tales of Phantasia (SNES): An Item That Does Not Exist Starts the
Ending in 5:03.8 (ACE)](https://youtu.be/w-eWW1nRhEg), with the steps explained.

**Category: ACE (arbitrary code execution) with console resets.** Power-on to
the last input. The last input is the last piece of the program; the game then
loads its own ending and plays it to "Fin" without any button. No cheat code, no
password, no saved game, no memory edits; the game is the unmodified Japanese
cartridge.

**What it needs, said openly:**

- **Six presses of Reset:** five while the game is saving, each at an exact
  moment, and one after a crash.
- **Two Super Multitaps** with eight controllers, for the last 178 frames. Four
  different sets of buttons are used; the other four controllers repeat them.
- **Opposite directions together** (Up+Down or Left+Right) on 146 of those
  frames. A normal, intact controller cannot do that.
- **Work memory that starts the way BizHawk starts it.** See the table below.
- **Not tested on a console.**

## How the run works

1. **The opening.** The prologue cannot be skipped, as far as we found. A and B
   pressed in turn move the talk along faster than A alone. The world map is
   reached at 2:40.
2. **Four joined saves.** The game writes a save byte by byte. The hero's column
   on the map comes just before the row. The run saves at one place, walks on,
   saves again in the same slot and presses Reset between these two bytes. Now
   the slot has the new column and the old row, a place where Cress never stood.
   Loading it puts him there. Four such jumps lead to a forest far away.
   A save is only accepted if its bytes add up. The play time is part of the sum,
   so the place of the first save and a short wait are chosen to make it right.
3. **An item that does not exist.** The bag is saved as a list of item numbers
   and then a list of amounts. One bit of an amount is really the top bit of the
   item number. The run takes off Cress's cape, sorts the bag, and presses Reset
   between the two lists of the next save. The number of the Apple Gum now meets
   the amount of the cape, and together they are item 1F2. There is no such item.
4. **The first crash.** In the item menu the game looks for the name of item 1F2,
   finds none, and prints whatever is there. The text runs over the work memory
   until the game crashes. This leaves the value FAD1 in the seed of the random
   numbers, and Reset does not clear it.
5. **Standing on a rabbit.** After Reset and loading, the run goes back to the
   forest. The game keeps a table of random numbers and refills it when it is
   used up. Cress steps onto a rabbit and stays there. The rabbit cannot move
   away, and uses a random number on nearly every frame while it is stuck. With
   this seed, the tenth table has bytes that work as a jump.
6. **The second crash.** The item menu again, but now the crash lands in that
   table, runs its bytes as code, and ends in the registers that hold the buttons
   of the controllers.
7. **The program.** From frame 18,163 the buttons are code. A loader of 10 bytes
   comes first, then a better one of 24 bytes, then the program: 148 bytes in 37
   frames, four per frame. It clears the work memory, writes "the story is over"
   (flag 55) and the room of the ending into the save, and lets the game load it.

## Memory at power-on

| Memory at power-on, same presses | Result |
|---|---|
| BizHawk's own start | "Fin" |
| save memory all FF, all 00, or random | ending starts |
| work memory all 00 | ending starts |
| work memory all FF, all 55, or random | **fails** |
| the core's start setting "None" | ending starts |
| the core's start setting "High" | **fails** |

All rows but the first were tested in our own copy of the core, up to the start
of the ending. What a real console holds at power-on was not checked. It may
be neither all 00 nor what BizHawk uses, so **on a console these presses may often
fail.**

## Details

**Timing:** power-on to the last input, at 60.0988 frames a second. "Fin"
appears at about 59,500 frames (16:30). We have not shown that the run cannot be
shorter. The prologue alone takes 5,695 frames, and no button changed that.

**Other runs, with another goal:** they play the story. On
[speedrun.com](https://www.speedrun.com/topsnes), played by a person in real
time, the fastest we saw (2026-12-29) is 3:56:08 by heinermueller321. YouTube has
two TASes: a [complete one of 3:17:33](https://www.youtube.com/watch?v=-riOCGSeMy4)
(a repost with viewers' comments; we don't know who made it) and [work in
progress by ruadath](https://www.youtube.com/watch?v=Q3K99ocFjZs), 28:16 long.

**What we looked at:** we haven't found a glitched run to the ending elsewhere.
TASVideos lists the game without a movie. We also read the rules on
speedrun.com and searched YouTube and the web, in English and Japanese.

**Verify it:** BizHawk 2.11.1, its own movie player, SubBSNESv115+ core (the
movie header selects it), power-on start, empty save memory. ROM: Tales of
Phantasia (Japan), SHA-1 FDECB234F416EB1CC1924E4F3D52C080C5BCD8D0. The movie file
stops at the last input, and BizHawk may pause there: unpause it to see the
ending. Played once from power-on to "Fin" (63,256 frames; everything after 18,256
is without input). Work RAM was equal to our copy of the core at all 126 marks,
one every 500 frames. The "Opposing directions" setting makes no difference for
playing the file. Not tested in another emulator.

**How it was made:** the agents read the code of the game with their own tools.
Programs they wrote searched for the save places, the waits, the rabbit and the
timing of the crash. No inputs were played or entered by a person.
