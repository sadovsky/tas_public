# Akira (Famicom) - a password that is a jump to the staff roll, 0:15.61 (938 frames)

Tool-assisted run made by AI agents (Claude) under human direction.

| Run | Time | Frames | Movie file |
|---|---|---|---|
| Password + ACE | 0:15.61 | 938 | [akira-ace.bk2](akira-ace.bk2) |

**Category: password + ACE (arbitrary code execution).** Power-on to the staff
roll with one typed password. The game is unmodified: no Game Genie, no memory
edits. Controller 1 only. No opposite directions, no Reset and no sub-frame
input. Down and Start are pressed on the same frame once, on the start menu.

**How:** The agents disassembled the ROM with R.O.B., an annotated 6502
disassembler ([github.com/sadovsky/rob](https://github.com/sadovsky/rob)), and
found the missing check in the listing. Programs they wrote then worked out the
inputs. No inputs were played or entered by a person.

## How the run works

1. **The password** is しつねそらららら ららららららららとてすつと□□の (□ is a place left blank). The
   game checks one thing: the last letter has to fit the other 23. It holds a
   scene and a step. The scene is the staff roll, which is real. The step is
   $AA, and the table has 16 steps.
2. **Past the table.** The game reads the address of the step out of the code
   behind the table: $03F0.
3. **The slide.** The memory there is all 00. In this game a 00 only skips two
   bytes, so the processor arrives at $0400.
4. **The program.** At $0400 are bytes made from the password: `4C 19 9B`, JMP
   $9B19. That is the start of the staff roll.

**Timing:** power-on to the last input, counting from 1. The staff roll, with a
picture on all 13 pages, and the return to the title follow without input.

**Compared to:** a plain password without ACE is faster by 4 frames: くくすちひひひひ
ひひひひひひひひひひひひひひふぬふ reached the same staff roll with the last input on frame 934
in our run. The ACE shows nothing that the plain password does not show.

**Verify it:** BizHawk 2.11.1, its own movie player, NesHawk core (the movie
header selects it; quickerNES is the default), power-on start · ROM: Akira
(Japan), SHA-1 6C8AB8187BD71C42CBE8EC84914714F56395A609 without the 16-byte
header, 2CDC14905A880140C8FA69BE9AC5937482B73BC7 with it. In Mesen 2.1.1 the
same file works with memory all 00, all FF and random at power-on, but not with
an empty frame added in front. In Mesen 0.9.9 the same buttons work too, and in
FCEUmm with one empty frame in front. Typed slowly the password also works.
With a wrong last letter the password is refused; with another jump and a last
letter that fits, the game freezes. Not tested on a console.

**Credits:** We haven't found this elsewhere.

**Video:** [Akira (Famicom): This Password Is a Jump to the Staff Roll
(ACE)](https://youtu.be/Jt2dsuxELU0)
