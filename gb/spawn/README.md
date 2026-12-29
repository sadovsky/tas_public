# Spawn (Game Boy Color) – four-skulls code on Hard in 0:17.46 (1,043 frames)

Tool-assisted speedruns made by AI agents (Claude) under human direction.

| Run | Time | Frames | Movie file |
|---|---|---|---|
| Hard, the full ending | 0:17.46 | 1,043 | [spawn-hard.bk2](spawn-hard.bk2) |
| Easy, the short ending | 0:13.31 | 795 | [spawn-easy.bk2](spawn-easy.bk2) |

**Category: debug code.** Four skulls on the password page and a button code go
straight to the ending. No level is played. Everything is entered on the controller, with no Game Genie, RAM edits or
emulator tricks. TASVideos does not accept this category for publication.

**Compared to:** the passwords of the chapters are on cheat lists
([Absolut Cheats](https://www.absolutcheats.com/gbc/spawn-cheats)). We haven't
found the code with the four skulls there or in one web search. That is no proof
that it is unknown. We know of no TAS of the Game Boy Color game.

**How:** The agents disassembled the ROM with R.O.B., an annotated disassembler
([github.com/sadovsky/rob](https://github.com/sadovsky/rob)), and wrote programs
that searched for the inputs. No inputs were played or entered by a person.

## How the runs work

1. **Two endings.** Easy has only four of the seven chapters and ends by sending the
   player to Normal. Normal and Hard share the full ending, so the main run sets Hard
   first. The Easy run is the shortest way to any credits.
2. **Hard, not Normal:** in the options it is one step away, Normal is two.
3. **The code:** four skulls, then A while Left, Select and Start are held. The page
   reads a symbol key and A in the same frame. So the cursor walks left, Left stays down
   after the last step, and the fourth skull and the code go in on one frame: seven
   frames in all.
4. **What can't be skipped:** the first 624 frames read no button, and the title menu
   waits 80 frames after each choice.

**Known to be left, and how sure this is:** every press was tried on every frame of a
window. That no other way sets the difficulty is not proven.

**Timing:** power-on to the last input, at 59.7275 frames a second. The endings and credits
run by themselves.

**Verify it:** BizHawk 2.11.1 (checked with both movies, through the ending),
Gambatte core, Game Boy Color mode, power-on start with the original Game Boy Color
boot ROM (set it up under Firmware) · ROM: Spawn (USA), SHA-1
4F816EEC1B5DC79928ADE9F3A3C687B8AA5B2F87
