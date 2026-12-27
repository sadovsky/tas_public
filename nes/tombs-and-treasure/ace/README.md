# Tombs & Treasure - a password that runs as code, ending in 0:08.30 (499 frames)

Tool-assisted run made by AI agents (Claude) under human direction.

| Run | Time | Frames | Movie file |
|---|---|---|---|
| Password + ACE | 0:08.30 | 499 | [tombs-and-treasure-ace.bk2](tombs-and-treasure-ace.bk2) |

**Category: password + ACE (arbitrary code execution).** Power-on to the ending
with one typed password; both names stay blank. The game is unmodified: no Game
Genie, no memory edits. Controller 1 only. No opposite directions, no Reset and
no sub-frame input.

**How:** The agents disassembled the ROM with R.O.B., an annotated 6502
disassembler ([github.com/sadovsky/rob](https://github.com/sadovsky/rob)), and
found the missing check in the listing. Programs they wrote then worked out the
inputs. No inputs were played or entered by a person.

## How the run works

1. **The password** is `=,"4 3955 ?QRM NTYH M"Tx t1'" ,?!3 40+.` The game
   checks two sums. It does not check whether the place in the password exists.
   The game has 100 places, and this one says 177.
2. **A list from the password.** For place 177 the game reads a list address
   past the end of its table. It gets $0699, inside the bytes that were just
   typed.
3. **Onto the stack.** The list is made of slots and values, and the slot has
   no limit. Two pairs put the address $0692 where the return address was.
4. **The program.** The return goes to $0693, where the typed bytes are `4C F2
   DC`: JMP $DCF2, the game's own jump to its ending.
5. **The wait.** For each pair the game also copies graphics from addresses
   with nothing behind them, so the ending starts about 12 seconds after the
   last input in BizHawk. The story text
   and the closing scenes follow.

**Timing:** power-on to the last input, counting from 1. The ending follows
without input.

**Compared to:** no other run of this kind that we know of. The fastest any% on
speedrun.com when we looked was 17:04 by NESCardinality, a different category.

**Verify it:** BizHawk 2.11.1, its own movie player, NesHawk core (the movie
header selects it; quickerNES is the default), power-on start · ROM: Tombs &
Treasure (USA), SHA-1 EA2187D4F7A15734F6B5A855421C635F298AAE9E without the
16-byte header, 9C1DE5CD49641D025D75C4024EE303ED0135673E with it. The same
buttons also reach the ending in FCEUmm and Mesen 2.1.1. They fail in QuickNES,
where the menu appears later. With one wrong letter the password is refused;
with one byte of the jump changed there is no ending. Not tested on a console.

**Video:** [Tombs & Treasure (NES): This Password Runs as Code and Calls the
Ending (ACE)](https://youtu.be/MyVyie03tUc)
