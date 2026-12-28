# Roger Clemens' MVP Baseball - world champion at the first batter, ending in 0:41.35 (2,485 frames)

Tool-assisted run made by AI agents (Claude) under human direction.

| Run | Time | Frames | Movie file |
|---|---|---|---|
| Password + ACE | 0:41.35 | 2,485 | [roger-clemens-mvp-baseball-ace.bk2](roger-clemens-mvp-baseball-ace.bk2) |

**Category: password + ACE (arbitrary code execution).** Power-on to the
championship ending with one typed password, at the first batter of a game.
**The password is `BBCQBB bbBKBB 9LDLbM FBBLJ6`, and B+Select+Down+Left+Right
are held when the first batter comes up.** Left and Right together are opposite
directions, for the last 202 frames, and **a normal controller cannot do
that.** The game is unmodified: no Game Genie, no memory edits. Controller 1
only. No Reset and no sub-frame input. It is made for the first version of the
USA cartridge.

**How:** A search program of ours found the lead: it takes the values that a
password carries, changes them while the game runs, and watches for jumps to
wrong places. The listing of the ROM, made with R.O.B., an annotated 6502
disassembler ([github.com/sadovsky/rob](https://github.com/sadovsky/rob)), then
explained it. Programs that the agents wrote worked out the password and the
inputs. No inputs were played or entered by a person.

## How the run works

1. **A team that does not exist.** The game has 26 teams. The password says
   that the opponent is number 27. The game checks a sum, the number of the
   game and your own team, but not the opponent.
2. **The name of the batter.** When the first batter comes up, the game looks
   for the name behind the end of its table. The address that it finds there is
   made of a byte for the picture chip and the buttons that we hold. With
   B+Select+Down+Left+Right that is an address from $6700 to $67FF.
3. **A name without an end.** The cartridge has nothing at that place, so every
   read gives the same byte, $67. A name ends at a small number, and that never
   comes. The game copies the name into memory without a limit, over the stack.
4. **The jump.** Each $67 is stored as $03. So the next return goes to $0304,
   and there lies our password.
5. **The password as code.** It has a jump to a call of $FA48, the game's own
   routine for the ending. After that it clears a mark, so that the game goes
   on drawing, and waits in a loop. The game adds the numbers of the two
   pitchers to two of the bytes, and the password allows for that.

**Timing:** power-on to the last input, counting from 1. The ending starts on
that frame: WORLD CHAMPS! and the final score, 0 to 0. **The time stops there.
The staff roll needs one more press after the final score, and the movie ends
before it.**

**Typed by hand?** No person has tried it. In 12 simulated tries in the NesHawk
core, with slow typing, random pauses, and the five buttons pressed only after
the field appears, 11 reached the ending. In the other one two letters were
wrong, and the password was refused. With the buttons held from the stadium
screen on, 1 of 5 tries hung. So the timing need not be exact, but Left and
Right together are still needed.

**Compared to:** TASVideos has no run of this game. The ordinary passwords that
we tried, with 3, 4, 5 or 7 wins, start a full game. That does not prove that
none is faster. We have not timed an ordinary run to the ending.

**Verify it:** BizHawk 2.11.1, its own movie player, NesHawk core (the movie
header selects it; quickerNES is the default), power-on start · ROM: Roger
Clemens' MVP Baseball (USA), SHA-1 F65CC1B8A916E55B8AC025755AC6DC7FA3E40919
without the 16-byte header, 536021378546727076627D5A1BD4ED38B5E42723 with it.
In Mesen 2.1.1 the unchanged movie works with the memory all 00, all FF, random
and with BizHawk's pattern at power-on, but not with 1 or 2 empty frames in
front: the presses in the menus miss, and another game starts. With one wrong
letter the password is refused. With the right password but without the
buttons, or without B, the game just goes on. It does so, too, with the same
program and an ordinary opponent. The trick needs an empty address to return
the last byte on the data lines; both emulators do that. On the later version
of the cartridge (Rev 1) this movie does not work: the presses in the menus
miss, and another game starts. The password does not work there either: typed
on Rev 1 (SHA-1 E6A3738C6E5BD1416FEED8E1DAF594E5F6A79888 without the header) in
the NesHawk core, it is refused. By the code, Rev 1 also checks some of the
bytes that hold our program. It still accepts a password with a team that does
not exist, but we found no way to the ending there. We did not try everything.
Not tested on a console.

**Credits:** We haven't found this elsewhere, after two web searches.

**Video:** [World Champs at the First Batter: Roger Clemens' MVP Baseball (NES) by
ACE](https://youtu.be/di3rmTQid3U)
