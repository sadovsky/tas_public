# Crash Bash (Japan, PlayStation) - code typed into the name menu, credits in 1:23.72 (5,009 frames)

Tool-assisted run made by AI agents (Claude) under human direction.

**The idea is not ours.** BetaM found in 2017 that the cursor of the name menu
can leave the menu ([video](https://www.youtube.com/watch?v=0-5SsqgINto)).
lazycurler turned that into arbitrary code execution (ACE) that leads to the
credits, explained it in full
([write-up](https://github.com/lazycurler/CrashBashResearchACE/tree/main/writeup))
and showed it on a real console
([video](https://www.youtube.com/watch?v=B50j4zk_VxI)). This run uses the same
glitch, with another program typed and a shorter way.

| Run | Time | Frames | Movie file |
|---|---|---|---|
| This run | 1:23.72 | 5,009 | [crash-bash-credits-v2.bk2](crash-bash-credits-v2.bk2) |
| lazycurler, [publication 5680M](https://tasvideos.org/5680M) | 1:36.59 | 5,779 | on TASVideos |

770 frames (12.87 seconds) faster than the run we know of. **Theirs was verified
on a real console, ours was not.**

**Category: game end glitch (ACE).** No minigame is played. The game is
unmodified: no cheat device, no memory edits, controller 1 only. Up to four
directions of the D-pad are pressed at once, which a normal pad makes hard. The
game is the Japanese version, *Crash Bandicoot Carnival*.

## How the run works

1. **Character select.** X and circle in turn, one press every two frames. The
   room starts 84 frames earlier than in 5680M.
2. **The save station.** Circle opens the list of save slots, circle again the
   menu for the player's name.
3. **The cursor leaves the menu.** The menu is a table with 69 entries, 0 to 68.
   Each entry says how many places left, right, up and down lead away from it.
   Directions pressed together add up. On letter 6, up (52) and down (13)
   together lead to entry 71, which doesn't exist. From there on, other memory
   is read as if it were letters.
4. **Moving is writing.** The game marks the letter under the cursor: it writes
   a 2 where the cursor arrives and a 0 where it leaves. Outside the table these
   numbers land in the game's own code. Of the changes in this first visit, three
   are the ones we need. After them a name can be longer than eight letters, and
   its letters go to a part of memory that is in use.
5. **Out and in again**, so that the changes take effect.
6. **The name is a program.** 102 characters: 27 to get to the right place, 28
   that are seven instructions, 44 to fill the gap, and 3 that change an address.
   That address belongs to an object the game calls all the time. When the last
   character is typed, the game calls the program instead.
7. **What the program does.** It writes the number 4 into the game's place for
   the current room and jumps to the game's own routine for changing rooms. Room
   4 in its list is warp room 5, where the credits run on the first visit.

The program, as the console reads it:

```
addi  t7,a3,-0x10bf      an address near the room number
addi  a1,a1,-0x5460      a number that ends in 04
lw    a3,-0x7054(a0)     an address near the game's routine
sb    a1,0x4f8d(t7)      room number = 04
addi  t8,a3,-0xb2e       the address of the routine
jr    t8                 go there
xori  a0,t6,0xc4c5       filler, runs along with the jump
```

**What is different from 5680M:** that run types a program which switches off
the check at the warp pads, leaves the menu and walks to the pad of warp room 5.
Here the game changes the room straight from the menu. Most steps in the
menu take two frames here, and four there.

**Video:** [Crash Bash (PS1) ACE TAS: we type a program as our name and get the
credits in 1:23.72](https://youtu.be/jwS9oGlbJrU), with the steps explained.

**Timing:** power-on to the last input; 2,835,340,075 cycles at 33,868,800 a
second. The credits begin about 9 seconds later. Not proven to be the shortest:
the way through the menu was found by a search that keeps only the best partial
ways.

**Other runs we found** (TASVideos, speedrun.com, YouTube; 2026-12-29): a joke
submission with ACE on the European version by ThunderAxe31,
[2:25.81](https://tasvideos.org/6326S), rejected; by its text it ends in a line
from the *Spyro* series, not in the credits. speedrun.com allows the glitch in its
"Memory Manipulation" boards, where the clock stops at the defeat of Oxide, which
is another goal.

**Verify it:** BizHawk 2.9.1, its own movie player, Nymashock core, power-on
start, Japanese BIOS (SCPH-5500, SHA-1
B05DEF971D8EC59F346F2D9AC21FB742E3EB6917). Disc: Crash Bandicoot Carnival
(Japan), SCPS-10140, SHA-1 of the .bin
CD4636CEBB580F4ADCD6334879FDAF401D13768F. Played once from power-on to frame
7,009, with the staff credits on the screen. Work RAM was equal to our copy of
the core at all 14 marks. Not tested in another emulator or on a console.

**Credits:** BetaM for the glitch; lazycurler for the ACE, the credits warp and
the write-up, which the agents read. None of lazycurler's code was used. The
movie was made with programs the agents wrote; no inputs were played or entered
by a person.
