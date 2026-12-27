# Ripple Island (Famicom) - a password that jumps into its own letters, ending in 0:11.35 (682 frames)

Tool-assisted run made by AI agents (Claude) under human direction.

| Run | Time | Frames | Movie file |
|---|---|---|---|
| Password + ACE | 0:11.35 | 682 | [ripple-island-ace.bk2](ripple-island-ace.bk2) |
| Ordinary password, no ACE | 0:10.15 | 610 | [ripple-island-password.bk2](ripple-island-password.bk2) |

**Category: password + ACE (arbitrary code execution), and an ordinary password
for comparison.** Power-on to one of the game's endings with one typed
password. The game is unmodified: no Game Genie, no memory edits. Controller 1
only. No opposite directions, no Reset and no sub-frame input.

**How:** The agents disassembled the ROM with R.O.B., an annotated 6502
disassembler ([github.com/sadovsky/rob](https://github.com/sadovsky/rob)), and
found the missing check in the listing. Programs they wrote then worked out the
inputs. No inputs were played or entered by a person.

## How the run works

1. **The password** is そてくけうかしおいえ たさこいえかくさうす. The game checks two sums. It does
   not check the scene number. The scenes are $01 to $A2, and this one says
   $EE.
2. **Far past the table.** The game takes what it finds there as the address of
   the scene: $00D1.
3. **The program.** At $00D1 are bytes of the same password: `4C 71 B4`, JMP
   $B471. That is inside the game's own code for its hidden password.
4. **The ending.** That code sets scene $9B: the last talk, then the staff
   roll. No leftover memory is used on the way.

**Timing:** power-on to the last input, counting from 1. The last talk and the
staff roll follow without input.

**Compared to:** **the ordinary password is faster.** つつせあうかくさはえ かくこいえきくさあく
names scene $9B itself and reaches the same ending with the last input on frame
610. The ACE is for the idea, not for the time.

**Verify it:** BizHawk 2.11.1, its own movie player, NesHawk core (the movie
header selects it; quickerNES is the default), power-on start · ROM: Ripple
Island (Japan), SHA-1 7704D094C6B2D1AFFCF84D9856548E5F17B041C4 without the
16-byte header, 1B4A5E3983BB40BB91BF7FF1284E3E8C318A7E87 with it. In Mesen
2.1.1 the ACE file gets to the staff roll with memory all 00, all FF and random
at power-on, but not with an empty frame added in front. In FCEUmm it needs one
empty frame in front. With a wrong last letter the password is refused; with
other code in the letters another scene opens. Not tested on a console.

**Credits:** the hidden password and passwords for the ending were known
before. We haven't found this ACE elsewhere.

**Video:** [Ripple Island (Famicom): This Password Jumps Into Its Own Letters
(ACE)](https://youtu.be/7qqUAX7DSYc)
