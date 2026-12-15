# Toobin' – debug code in 6:27.94 (23,315 frames)

A tool-assisted speedrun made by AI agents (Claude) under human direction.

**Category: debug code.** Power-on to the ending, using the game's own hidden
pause-screen code to reach class 8, then playing all 12 rivers that are left.
No Game Genie, RAM edits or emulator tricks. TASVideos does not accept this
category for publication.

**How:** The agents disassembled the ROM with R.O.B., an annotated 6502
disassembler ([github.com/sadovsky/rob](https://github.com/sadovsky/rob)), and
found the code check. Programs they wrote then searched every river, guided by
a map built from the game's own terrain data. No inputs were played or entered
by a person.

## How the run works

1. **Frame 332: pause,** on the first frame the first river takes input.
2. **The code,** one set of buttons a frame: A+B+Select, then Up+A+B, then
   Left+Start+A. After that, Up on the pause screen skips to the next class.
3. **Seven skips** reach class 8 at about frame 2,150. The code stops working
   there, so the last 12 rivers have to be played.
4. **The rivers:** the lower the tube sits on the screen, the faster the river
   scrolls, so Down is held most of the time. Touching a bank stops the tube,
   so each sideways drift starts early.
5. **Two blocked channels:** four trees across the Styx and a mine in the
   Canals of Mars have to be shot with a thrown can.
6. **Frame 23,315, the last input:** the tube drifts over the final line by
   itself, 89 frames later. "TOTALLY AWESOME! YOU WON THE GAME, DUDE!!" follows,
   and the game returns to its title with the score on it.

The rivers are the best the searches found, not proven minimums.

**Timing:** power-on to the last input (frame 23,315, counting from 1).

## Compared to devanwolf's run

[Publication 2453](https://tasvideos.org/2453M) by devanwolf plays a normal
game with warps in 7:27.58 (26,899 frames). This run is in a different category
and does not replace it. Both play the same last 12 rivers (frames from the
first one the tube can be steered to the finish):

| River | This run | devanwolf |
|---|---|---|
| 8 Yukon | 1,409 | 1,410 |
| 8 Argentum | 1,408 | 1,409 |
| 8 Mississippi | 1,885 | 1,891 |
| 8 Styx | 1,946 | 1,956 |
| 8 Nile | 1,276 | 1,278 |
| 9 Rio Grande | 2,415 | 2,425 |
| 9 Yukon | 1,409 | 1,410 |
| 9 Brontosauri | 1,535 | 1,537 |
| 9 Black Forest | 1,323 | 1,325 |
| 9 Canals of Mars | 1,960 | 1,959 |
| 9 American | 1,569 | 1,579 |
| 9 Beach Party | 978 (943 at best) | 944 |

On Beach Party the movie uses a slower line that crosses at 978, because its
last button press comes earlier; the fastest finish found was 943.

**Credit:** none of devanwolf's inputs are used, but the run helped: its river
times were our targets, it showed that the trees and the mine are meant to be
shot, and its line showed that the torpedo in Argentum can be avoided.

**Verify it:** BizHawk 2.11.1 (checked), quickerNES core (its default NES
core), default settings, power-on start, controller 1 · ROM: Toobin' (USA,
Tengen), SHA-1 3B287CB938E58A77C6D5AEFDFB47FE9027C17055 (as BizHawk shows it) ·
Movie file: [toobin-debug.bk2](toobin-debug.bk2)
