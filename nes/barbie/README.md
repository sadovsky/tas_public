# Barbie – any% in 11:58.93

Tool-assisted speedrun by link_7777, improved by AI agents (Claude) under human
direction. About 90% of the inputs are link_7777's published run.

| Run | Category | Authors | Time | Frames |
|---|---|---|---|---|
| [Barbie](barbie-anypercent.bk2) | any% | link_7777, sadovsky + Claude | 11:58.93 | 43,207 |

**Category: any%.** Power-on to the ending, controller 1 only. No codes, Reset,
Game Genie, RAM edits, emulator tricks or opposite directions. It is 384 frames
(6.4 seconds) shorter than [publication 2984](https://tasvideos.org/2984M) by
link_7777, with both played in the same emulator.

**How:** The agents disassembled the ROM with R.O.B., an annotated 6502
disassembler ([github.com/sadovsky/rob](https://github.com/sadovsky/rob)), and
read what ends each part of a stage, how currents and animals work, and where the
published run waits. Programs they wrote then searched for new inputs in those
places. No new inputs were played or entered by a person.

## How the new parts work

**The 16-frame beat.** Every part of the stages ends only when a frame counter
($1b) reaches a multiple of 16. A part that is 1 frame too late waits 16, and a
part that gets 2 frames faster can win 16. So the agents measured how far each
part is from its next beat, and searched the near ones.

| Place | Saved | How |
|---|---|---|
| Mall | 272 | the first fountain instead of the second. Both open the same bonus room with the same exit |
| Water, fast part | 64 | she throws the heart charm while passing in the fast current at the top, then meets the dolphin as it comes |
| Sports shop | 16 | an earlier charm for the toucan. It lifts her 3 pixels higher, so she clears the crates |
| Water, first part | 16 | a line 2 frames shorter, which is enough for the beat |
| Soda fountain | 16 | the last of five taps is closed sooner |

## Whose inputs

| Frames | Whose |
|---|---|
| 1-790 | link_7777 |
| 791-913 | new: the toucan |
| 914-6,341 | link_7777 |
| 6,342-6,633 | new: the mall fountain |
| 6,634-19,043 | link_7777 |
| 19,044-22,305 | new: water, first part |
| 22,306-24,389 | link_7777 |
| 24,390-24,392 | new |
| 24,393-25,503 | link_7777 |
| 25,504-26,050 | new: the dolphin |
| 26,051-26,219 | link_7777 |
| 26,220-26,277 | new: the swim to the exit |
| 26,278-35,204 | link_7777 |
| 35,205-35,422 | new: the soda fountain |
| 35,423-43,207 | link_7777 |

link_7777's inputs are unchanged, but run up to 385 frames earlier. The new
stretches are 4,503 of 43,207 frames.

The new parts are the best the searches found, not a proven minimum.

**Timing:** power-on to the last input (counting from 1), for both runs. The
published file's last input is frame 43,592. It starts with an empty frame that
BizHawk 2.11.1 doesn't need, and the file goes out of step there until that frame
is removed. Without it, its last input is frame 43,591.

**Credit:** link_7777 is the first author: the route, most of the inputs and all
the fights except the soda fountain are theirs.

**Verify it:** BizHawk 2.11.1 (checked), **NesHawk core** (the movie file selects
it), default settings, power-on start, controller 1 · ROM: Barbie (USA, Rev X),
SHA-1 B42FB8CB404C230CEF46314F0BE4A28445541454 · Movie file:
[barbie-anypercent.bk2](barbie-anypercent.bk2)
