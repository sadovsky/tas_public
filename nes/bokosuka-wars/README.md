# Bokosuka Wars (Famicom): one kill (the fewest possible) in 3:41.62 (13,319 frames)

Tool-assisted run made by AI agents (Claude) under human direction.

| Run | Time | Frames | Movie file |
|---|---|---|---|
| one kill (the fewest possible) | 3:41.62 | 13,319 | [bokosuka-wars-one-kill.bk2](bokosuka-wars-one-kill.bk2) |

**Category: one kill (the fewest possible).** This is not a pacifist run, because King
Ogreth has to die, but it is the closest to one that the game allows. One round from power-on to the victory over King Ogreth, no
codes. What that means here:

- **One enemy dies: King Ogreth.** The round only ends when he is dead, so he
  can't be avoided. The other 179 enemies are alive at the end.
- **No ally is lost, and one is freed.** He stands on the shortest way.
- **At most one turn (20 frames) can be left.** The lower bound is 13,299 frames.
  We don't know whether that can be done.
- **There is no real ending.** After "BRAVO! YOU WIN!" and a parade the game goes on
  with round 2 by itself.

It is also the fastest run we know of, with or without kills. See "Compared to" for
what that comparison is worth. No Game Genie, RAM edits, Reset or opposite directions.
The pad is used for Start once, A and the directions. B and Select are never pressed.

**How:** The agents read the game's code with the help of R.O.B., an annotated
disassembler ([github.com/sadovsky/rob](https://github.com/sadovsky/rob)), and worked
out the rules of the turns, the enemies and the random numbers. Programs they wrote
then searched for the inputs. No inputs were played or entered by a person.

## How the run works

Addresses are the console's memory. Frame numbers count from power-on, the first
frame is 1.

1. **The walk.** King Suren starts 597 squares from the left edge. A turn is always 20
   frames, and in a turn everybody makes one step. The first turn is on frame 159.
   The run takes 659 turns: 658 steps of the king and one bump.
2. **START on frame 48.** The moment START is pressed sets the random numbers (`$16`,
   `$17`), and they draw the map. 300 START frames were measured. This one gives the
   lowest bound, waiting included: 654 turns to the column of the last mage.
3. **Why one kill is also the fast way.** An enemy never attacks the king. A fight
   only starts when he walks into one, and it costs him 9 turns, 180 frames. The run
   is one turn above the bound for a way without any enemies, so a second kill can't
   win its time back.
4. **A stops the enemies.** A is meant to pick who moves: all, king, soldiers or
   knights (`$1A`). The routine behind it also writes the range of units being moved
   (`$1C`, `$1D`). If A goes down while the enemies are being moved, that range is
   overwritten, and all enemies later in the list stand still for that turn. The run
   does this in 218 of its 659 turns. Three more presses follow each time, to bring
   the choice back to "all".
5. **The one ally.** At 349 m a soldier stands on the shortest way, turned into
   scenery. Walking into him on frame 5,259 frees him and costs one turn. Going round
   would cost more. He walks along for a while and is left behind. All 50 allies are
   alive at the end (`$0E`).
6. **300 m to 200 m.** Heavy knights chase the king here. They can't hurt him, but
   they can shut him in. He gets through without a fight, with the A trick in 75
   turns. The last 100 m, Ogreth's castle, need it in 100 turns.
7. **The dice wear out.** `$17` only counts up and stays at 255 once it gets there, in
   this run from frame 1,285. From then on there are only 256 random states. For a
   search that is a trap: positions that look different get the same rolls.
8. **Ogreth's room.** Ogreth is walled in by four statues, the phantoms of the last
   mage. They come to life when the king enters the mage's column, on frame 13,219.
   Ogreth walks out at random, two steps up, and the king meets him five turns later.
9. **The fight.** By the rules the king wins 65.6% of these fights. The throw is
   decided by the memory at that moment, so the search only had to arrive in a state
   that wins. The step onto Ogreth on frame 13,319 is the last input. The counter of
   enemies (`$0F`) goes from 180 to 179 on frame 13,479, the victory picture comes at
   about 13,500, and round 2 is on the screen from frame 14,761.

**How kills were counted:** in BizHawk's memory, in two ways: the game's own counter of
enemies, and the death mark of each of the 180 enemies. Both say one. The same count on
Takanawa's movies in FCEUmm gives 2 and 4.

**Timing:** power-on to the last input (counting from 1), at 60.0988 frames a second.

**Compared to:**

| Run | Frames | Kills | |
|---|---|---|---|
| this run | 13,319 | 1 | BizHawk, NesHawk core |
| [Takanawa, 2017](https://tasvideos.org/userfiles/info/41323980399663048) | 13,461 | 2 | user file, the fastest we found before this one |
| [5640S](https://tasvideos.org/5640S) by ruadath, 2017 | 15,761 (4:22) | 6 | submission, not accepted |
| [3866S](https://tasvideos.org/3866S) by nanogyth, 2013 | 17,336 (4:48) | 24 | submission, withdrawn by its author |

The 142 frames to Takanawa's run **compare two emulators**. That movie wins in FCEUmm,
but exported to BizHawk's NesHawk it goes another way from frame 11,621 and does not
beat Ogreth. The reason is the exact moment in a frame at which a button change
arrives. The other two were replayed in FCEUmm as well. The A trick is also in
Takanawa's movies. None of their inputs are used.

**Verify it:** BizHawk 2.11.1 (checked with this file in the movie player, through the
victory and into round 2), **NesHawk core** (the movie names it), default settings,
power-on start, controller 1 · ROM: Bokosuka Wars (Japan), 40,976 bytes with the
16-byte header, SHA-1 without the header 8A5E699F33926E521B589025465FD536564902A3 (as
in the movie file) · Movie file: [bokosuka-wars-one-kill.bk2](bokosuka-wars-one-kill.bk2)
