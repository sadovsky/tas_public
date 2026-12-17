# The Addams Family – any% in 9:01.89

Tool-assisted speedrun, made by AI agents (Claude) under human direction.

| Run | Category | Time | Frames |
|---|---|---|---|
| [The Addams Family](addams-family-anypercent.bk2) | any% | 9:01.89 | 32,567 |

**Category: any%.** Power-on to the rescue of Morticia. No title screen code,
Reset, Game Genie, RAM edits, emulator tricks or opposite directions. Controller
1 only. It is 6,315 frames (105.1 seconds) shorter than
[publication 4904](https://tasvideos.org/4904M) by ktwo (10:46.97, 38,882
frames). The difference is the million dollars this run doesn't collect.

**How:** The agents disassembled the ROM with R.O.B., an annotated 6502
disassembler ([github.com/sadovsky/rob](https://github.com/sadovsky/rob)), and
read how money, doors, deaths and the flying glitch work. Programs they wrote
then searched for the inputs room by room. No inputs were played or entered by
a person.

## How the run works

### The treasury trick

Gomez's room opens only for $1,000,000, laid on the treasury's table.

1. While Gomez is on the table, the game moves his money to scratch memory
   ($04b0-$04b6) and sets a flag, `Scale_Weighing` ($0628).
2. Landing on the floor gives the money back and clears the flag.
3. Every room load fills that scratch memory with ones, but doesn't clear the
   flag.
4. So if he leaves without landing, the next visit "gives back" seven ones:
   **$1,111,111**, and the door opens all the way.

He gets out without landing by hovering from the table to the stair and on to
the floor door. He arrives with $221,700, all picked up on the way.

### The hover

Leaving the top of a stair, or opening a door with Up while in the air, sets a
latch (`UpDown_Latch`, $0602). While it is set, Up alone keeps Gomez at his
height and speed. Up stays held through doors, messages and even deaths.

- **Freezer:** one hover passes above every snowball, both ways.
- **Third bone room:** the latch survives the death there and the Continue, and
  he climbs with it.
- **Left landing, roof, treasury:** he floats past enemies and off the table.

### Seven deaths

Each is needed, or shorter than the walk it replaces. Three lives and two Continues allow eight.

| # | Frame | Where | Why |
|---|---|---|---|
| 1 | 2,903 | garden, after the crypt | back to the start of the garden |
| 2 | 7,821 | left landing | wakes up near the hallway door |
| 3 | 11,977 | third bone room | puts the column counter right; Continue |
| 4 | 13,338 | garden, after the bone | wakes up near the tree |
| 5 | 14,085 | tree | his body floats up and takes the egg |
| 6 | 21,908 | kitchen | wakes up at the hallway door; Continue |
| 7 | 27,450 | chimney | the fall kills him; wakes up in the study |

Before the first two, the run takes every hit that costs no time, so that he dies sooner.
In the chimney, eight frames of A keep him from bouncing off an enemy, which would
delay the death by 38 frames.

## Splits

Frame at the end of each part, in both movies.

| Event | This run | ktwo | Ahead |
|---|---|---|---|
| Front door key | 2,718 | 2,779 | 61 |
| Hallway | 3,814 | 6,227 | 2,413 |
| First score given to Lurch | 5,117 | 10,149 | 5,032 |
| Snorkel | 6,914 | 7,037 | 123 |
| Tree key | 7,682 | 8,098 | 416 |
| Into the wood | 8,437 | 11,835 | 3,398 |
| Into the pond | 9,958 | 13,653 | 3,695 |
| Wrench | 11,565 | 15,292 | 3,727 |
| Bone | 12,870 | 16,745 | 3,875 |
| Into the tree | 13,668 | 17,556 | 3,888 |
| Into the kitchen | 15,117 | 20,806 | 5,689 |
| Wednesday | 17,357 | 23,077 | 5,720 |
| Into the furnace | 19,729 | 25,459 | 5,730 |
| Granny | 20,999 | 26,765 | 5,766 |
| Into the attic | 23,196 | 28,939 | 5,743 |
| Onto the roof | 25,228 | 31,497 | 6,269 |
| Into the chimney | 27,193 | 33,352 | 6,159 |
| Second score given to Lurch | 28,288 | 34,691 | 6,403 |
| Into the river | 31,277 | 37,766 | 6,489 |
| Into the treasury | 31,887 | 38,375 | 6,488 |
| Into Gomez's room | 32,199 | 38,525 | 6,326 |
| Last input | 32,567 | 38,882 | 6,315 |

This run visits the library before the left landing, so the lead jumps around early on.

About 1,300 frames near the end are spent waiting for Lurch to finish playing. The inputs are the
best the searches found, not a proven minimum.

**Timing:** power-on to the last input (counting from 1). The rescue text and
the closing walk follow without another button.

**Credit:** ktwo, and ventuz, who made the runs before. The route through most
rooms follows their runs, and so do the deaths used as short cuts and the flying
glitch. The path through these rooms follows ktwo's closely: crypt and first
garden death (frames 2,505-2,903), toy room (6,508-6,914), wood and pond
(8,438-11,565), bone room (12,247-13,166), second garden death (13,275-13,578),
tree and egg (13,669-14,325), Wednesday's ice slope (16,918-17,357), furnace
(19,902-21,858), kitchen death (21,859-22,178), landing hover (22,538-23,196),
roof to chimney (26,941-27,193), library, crate and hand-over (27,765-28,433),
chain room (29,733-31,277) and last room (32,200-32,567). No inputs were copied.

As far as ktwo's movie shows, the hover in the freezer and the one kept through a
Continue are new. The treasury trick came out of the disassembly, and we didn't
find it described anywhere. In 2007 ventuz
[wrote](https://tasvideos.org/1788S) "I also discovered a way to finish the game
early", without saying how. It may have been this.

**Verify it:** BizHawk 2.11.1 (checked), **NesHawk core** (the movie file selects
it), default settings, power-on start, controller 1. It will not play on
quickerNES: the random numbers depend on the emulator core · ROM: The Addams
Family (USA), SHA-1 C831410A86A9B759A1E5EC53E8E1EE6789C79569 · Movie file:
[addams-family-anypercent.bk2](addams-family-anypercent.bk2)
