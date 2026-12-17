# Star Trek: The Next Generation – debug code in 0:26.72, password in 1:21.65

Tool-assisted speedruns, made by AI agents (Claude) under human direction.

| Run | Category | Time | Frames |
|---|---|---|---|
| [OVERRIDE + VASH](star-trek-tng-borg.bk2) | debug code | 0:26.72 | 1,606 |
| [VASH only](star-trek-tng-vash.bk2) | password | 1:21.65 | 4,907 |

**The game has no ending.** A Captain who wins a mission sees its success text,
then the rank and password, then gets another mission. Only a Captain can be
given the Borg mission, so its success text is the closest thing to an ending:
"Earth has been saved from the massive onslaught of the Borg."

**How:** The agents disassembled the ROM with R.O.B., an annotated 6502
disassembler ([github.com/sadovsky/rob](https://github.com/sadovsky/rob)), and
read how the passwords, the mission draw, the warp and the Borg mission work.
Programs they wrote then found the inputs. No inputs were played or entered by
a person.

# Debug code in 0:26.72 (1,606 frames)

**Category: debug code.** Power-on to the Borg mission won as Captain, with two
of the game's own password words and a leftover developers' key. Controller 1
only. No Reset, Game Genie, RAM edits or opposite directions.

## How the run works

| Last frame | What |
|---|---|
| 263 | logo; buttons do nothing until its counter runs down |
| 326 | legal text, title, credits |
| 466 | password OVERRIDE |
| 535 | password VASH |
| 724 | briefing, two pages |
| 806 | bridge, Data's station, course |
| 1,604 | warp |
| 1,606 | A+B+Select |

1. **Two words, in this order.** OVERRIDE turns on the developers' keys and
   stays on the menu. VASH makes the player a Captain and leaves the menu at
   once, so it must come second.
2. **B instead of retyping.** B reloads the menu with empty letters and OVERRIDE
   stays on. That takes 69 frames; changing the letters in place takes 125.
3. **Picking the mission.** The title screen always sets the same random seed.
   Waiting 2 frames on the title and 3 in the credits gives the Borg mission,
   with their ship two sectors away. This was the best of 825 timings tried.
4. **Full speed before the warp.** The warp picture slows down to the ship's own
   speed before it ends. Two presses of Up on the bridge raise that speed, and
   the warp ends 256 frames sooner.
5. **The key.** The Borg ship counts as met on frame 1,605. One frame later
   A+B+Select blows it up, out of view. That is the last input.
6. **Nothing else is needed.** The game only checks that the ship is gone, so
   there is no virus, fight, beaming or flight home. It checks every 256 frames
   and wants the same answer twice, so the text appears about 6 seconds later.

Each press is on the first frame that works. That isn't a proof that no other
route is faster.

**Timing:** power-on to the last input (counting from 1). The success text comes
up by itself and is complete at frame 2,034.

**Compared to:** none that we know of, in any category, on TASVideos or
speedrun.com.

**Verify it:** BizHawk 2.11.1 (checked), quickerNES core, default settings,
power-on start, controller 1. Let it run about 8 seconds past the end · ROM:
Star Trek: The Next Generation (USA), SHA-1
DE9D6378AFE4E2BC91DE72B68147D99D591B2E5F · Movie file:
[star-trek-tng-borg.bk2](star-trek-tng-borg.bk2)

# Password in 1:21.65 (4,907 frames)

**Category: password.** Power-on to the Borg mission won as Captain, with the
word VASH alone and no developers' keys. The ship meets the Borg, fetches the
virus, does the damage and beams the virus over, as the game means it to be
played. Controller 1 only. No Reset, Game Genie, RAM edits or opposite
directions.

## How the run works

| Frame | What |
|---|---|
| 399 | VASH entered |
| 420 | Borg mission drawn, their ship in the nearest sector (Vulcan) |
| 669-1,467 | warp to Vulcan |
| 1,468 | Borg met |
| 1,517-2,315 | warp back to Earth |
| 3,475 | in orbit |
| 3,722 | virus aboard |
| 3,797 | out of orbit |
| 4,755, 4,756 | first two torpedoes hit |
| 4,905, 4,906 | next two torpedoes hit |
| 4,907 | virus beamed over |

1. **What the mission needs, in this order.** Meet the Borg, which puts the virus
   at Earth. Beam it up, which only works from orbit. Do 100 damage. Then beam
   the virus over, close by and with shields down. Destroying the ship with
   torpedoes doesn't win.
2. **Picking the mission.** 7 frames of waiting in the credits and 3 in the menu
   give the Borg mission with their ship one sector away.
3. **Damage against repair.** The Borg ship repairs 1 point every second frame.
   Normal phasers only cancel that. A torpedo does 30, and two can be in flight,
   so the run lands two pairs and uses phasers to keep the damage up between.
4. **The first pair leaves 268 frames early.** A torpedo disappears at range 512.
   These two get there just as the Borg do, before the Borg can fire back.
5. **Working while the Borg fly in.** Loading screens freeze both ships, but
   station screens don't. The second pair hits while O'Brien's transporter
   screen is already open, and A beams the virus over one frame later.
6. **Orbit.** The flight into orbit takes 1,025 or 1,089 frames, set by a random
   number. This run gets 1,025. Select on its last frame skips a 191-frame pause.

The fight comes from a random search on four ways of approaching the ship. It
isn't a proof, and other approaches may be faster.

**Timing:** power-on to the last input (counting from 1). The success text is
complete at frame 5,710.

**Compared to:** none that we know of.

**Verify it:** as above, with about 15 seconds past the end · Movie file:
[star-trek-tng-vash.bk2](star-trek-tng-vash.bk2)
