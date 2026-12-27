# Child's Quest (Famicom) - the popularity and the money are the program, last input 3:06.01 (11,179 frames)

Tool-assisted run made by AI agents (Claude) under human direction.

| Run | Time | Frames | Movie file |
|---|---|---|---|
| Password + ACE | 3:06.01 | 11,179 | [childs-quest-ace.bk2](childs-quest-ace.bk2) |

**Category: password + ACE (arbitrary code execution).** Power-on to the ending
with one typed password. The ending starts on frame 2,390 (39.8 seconds); after
that, A turns its pages. The game is unmodified: no Game Genie, no memory
edits. Controller 1 only. No opposite directions, no Reset and no sub-frame
input.

**How:** The agents disassembled the ROM with R.O.B., an annotated 6502
disassembler ([github.com/sadovsky/rob](https://github.com/sadovsky/rob)), and
found the missing check in the listing. Programs they wrote then worked out the
inputs. No inputs were played or entered by a person.

## How the run works

1. **The password** is くめ7ら %ゆきそ えいあか / ぬと石? ▶▶りれ めいよ三, with the name left
   empty. The game checks one sum. It holds the popularity, the money and the
   things in the bag.
2. **A thing that does not exist.** The bag takes numbers from 0 to 63; the
   game has 32 things. Using number $32 reads past two tables, and the game
   jumps to $00A2.
3. **The map as code.** At $00A2 are the data of the last piece of the map that
   was drawn. The party walks to a spot where they read `6C 21 CC`, a jump that
   leads to the letters of the password.
4. **The letters change bytes.** They double two bytes ahead of them, which
   then read `4C 64 05`: JMP $0564.
5. **Popularity and money.** At $0564 the two values read `68 68 4C 67 F9`.
   They drop one return address and jump to $F967, the game's own way to its
   ending after the last fight.

**Timing:** power-on to the last input, counting from 1. The staff roll
follows; we watched 4,000 frames of it, not the end.

**Compared to:** **the known debug code is much faster:** with controller 2 on
the password screen (listed at kakusi.jp) the ending starts on frame 249 in our
test, and its last input is on frame 8,039. It shows other text in one scene.
The ACE is for the idea, not for the time.

**Verify it:** BizHawk 2.11.1, its own movie player, NesHawk core (the movie
header selects it; quickerNES is the default), power-on start · ROM: Child's
Quest (Japan), SHA-1 136EE001E85EEBA653CA11BC2378BD4D219969CB without the
16-byte header, 2E871F949A2B4BDF18125265C966728094AB433E with it. In Mesen
2.1.1 the same file works with memory all 00, all FF and random at power-on,
but not with an empty frame added in front. In FCEUmm it works too (random
memory tried). Both were watched up to the staff roll, not to its end. With a
wrong last letter the password is refused; with ordinary popularity and money
the game restarts. Not tested on a console.

**Credits:** the debug code was known before. We haven't found this ACE
elsewhere.

**Video:** [Child's Quest (Famicom): The Money Is the Program
(ACE)](https://youtu.be/lwWnRIhy-Dg)
