# Tail 'Gator (Game Boy) – any% in 25:26.78 (91,191 frames)

A tool-assisted speedrun made by AI agents (Claude) under human direction.

| Run | Time | Frames | Movie file |
|---|---|---|---|
| any% | 25:26.78 | 91,191 | [tail-gator-anypercent.bk2](tail-gator-anypercent.bk2) |

**Category: any%.** The whole game from power-on, all five areas, up to the
last hit on the dragon. No passwords, and the pause code that refills health is
not used.

**Compared to:** the record on
[speedrun.com](https://www.speedrun.com/tail_gator) is
[32:17](https://www.speedrun.com/tail_gator/runs/y814v3xz), played by a person
in real time (looked up 2026-12-24). That board counts from Start on the title
screen to the last hit on the last boss. Counted like that, this run takes
about 25:19, almost seven minutes less. We found no published TAS of the game.

**How:** The agents disassembled the ROM with R.O.B., an annotated disassembler
([github.com/sadovsky/rob](https://github.com/sadovsky/rob)), and translated
the game's own code to C, where one step takes a few millionths of a second. A
search then played every room and boss, keeping many games alive at once. No
inputs were played or entered by a person.

## How the run works

Names are ours, addresses are the console's memory.

1. **The key is always in the last chest.** A room's door opens with a key, and
   the key seems to be hidden in one of the chests. In fact the game counts the
   closed chests (`wChestsLeft`, `$C11E`) and puts the key into the last one,
   whichever that is. So every chest has to be opened, but in any order. The
   shortest way through the game has 49 such rooms with 362 chests, and 5 boss
   rooms.
2. **The order is the puzzle.** The search tried hundreds of orders per room.
   The shortest way on the map is often not the fastest, because enemies and
   blinking platforms get in the way.
3. **Blows in the air.** A chest takes three blows, 25 frames from one to the
   next. On the ground the alligator stands still for a blow, in the air it
   keeps moving. Walking is faster (0.75 pixels a frame) than moving sideways in
   the air (0.5), so the run jumps only where it has a use for it.
4. **Leave on pixel 96.** Behind a door the view slides on by two pixels at a
   time. From an even position the next room is drawn on the way, from an odd
   one only afterward. With the view (`wScrollX`, `$C0AE`) at 96 the change
   takes 96 frames, at 95 it takes 116. The run leaves every room at 96.
5. **Hits are allowed.** The run is hit 42 times and never falls below 3 of 7
   health (`$C156`). But an alligator that still blinks from a hit (`$C0F1`, 128
   frames) can't use the door, so the last stretch of a room has to be clean.
6. **Fire for the bosses.** With a full tail bar (`$C158` = 7) every blow also
   throws a ball of fire, which is a second hit. An item in each boss room fills
   the bar. A boss that was hit can't be hurt for 16 frames; blow and fire take
   turns, so that nearly every 16th frame is a hit.
7. **Frame 90,745, the dragon:** 30 hits in a row, exactly 16 frames apart. No
   faster way to land them exists. The last input is on frame 91,191, the blow
   that throws the last ball of fire. It lands on frame 91,209.
8. **No random numbers.** Only a frame counter that runs from power-on (`$FF99`)
   changes how some bosses act. But a frame saved in one room shifts everything
   after it, so each room was searched again from the real end of the one before.

| Boss | First hit | Last hit | Frames | Least possible |
|---|---|---|---|---|
| Frog (area 1, door 3) | 17,207 | 17,581 | 374 | 368 |
| Fish (area 2, door 4) | 25,626 | 26,006 | 380 | 368 |
| Bird (area 3, door 1) | 57,137 | 57,605 | 468 | 368 |
| Otter (area 3, door 2) | 64,468 | 64,974 | 506 | 368 |
| Dragon (area 5) | 90,745 | 91,209 | 464 | 464 |

| Part | Ends on frame |
|---|---|
| Area 1 | 18,266 |
| Area 2 | 41,975 |
| Area 3 | 75,227 |
| Area 4 | 82,050 |
| Last hit on the dragon | 91,209 |

**Known to be left:** this is not a perfect run. The search went over the game
three times, and the third pass still gained 1,543 frames.

- The doors of areas 1 to 3 can be taken in any order. The run takes 4, 1, 2, 3
  each time; no other order was tried.
- Some rooms are far above what the map alone would allow: area 3, door 3, the
  second room; area 3, door 4, the first two; area 5, the second.
- In 62 frames of area 3, door 3, the third room, the game has too many enemies
  to finish its work in time. Fewer enemies there might save some of them.

**Timing:** power-on to the last input, frame 91,191, at 59.7275 frames a second:
25:26.78. The ending starts on frame 91,548 and needs no input.

**Verify it:** BizHawk 2.11.1 (checked with this movie, through the credits),
Gambatte core, Game Boy mode, power-on start with the original Game Boy boot ROM
(set it up under Firmware) · ROM: Tail 'Gator (USA, Europe), SHA-1
ED5F1110A9DB4C48D26D53AF0973E8B46FE7E4E1 · Movie file:
[tail-gator-anypercent.bk2](tail-gator-anypercent.bk2)
