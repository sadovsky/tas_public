# Princess Tomato in the Salad Kingdom - a password that runs as code, ending in 0:12.68 (762 frames)

Tool-assisted run made by AI agents (Claude) under human direction.

| Run | Time | Frames | Movie file |
|---|---|---|---|
| Password + ACE | 0:12.68 | 762 | [princess-tomato-ace.bk2](princess-tomato-ace.bk2) |

**Category: password + ACE (arbitrary code execution).** Power-on to the ending
with one typed password. The game is unmodified: no Game Genie, no memory
edits. Controller 1 only. No opposite directions, no Reset and no sub-frame
input.

**How:** The agents disassembled the ROM with R.O.B., an annotated 6502
disassembler ([github.com/sadovsky/rob](https://github.com/sadovsky/rob)), and
found the missing check in the listing. Programs they wrote then worked out the
inputs. No inputs were played or entered by a person.

## How the run works

1. **The password `983TX XQ591 VV-RZ V2BL6 6Z145 7H8%Y`** says chapter 11. The
   game ends with chapter 8 and does not check for more.
2. **Eleven more letters,** `TVVQVVQVVW4`, are typed and deleted again. The
   game leaves them in memory.
3. **Junk as a script.** For chapter 11 the game reads past the end of its list
   of scripts. What it finds calls itself until the stack is full and wraps
   around. The next return goes to the typed letters.
4. **The letters change the password.** Run as code, they double some of the
   password's bytes: 08 becomes 20, a call back to the letters, 09 becomes 48
   and 0C becomes 60.
5. **The values are the program.** They push the address $DCB6 and return to
   it. That is the game's own way to its ending.

**Timing:** power-on to the last input, counting from 1. The ending follows
without input.

**Compared to:** a chapter 8 password reaches the same ending without ACE, but
the chapter still has to be played: `6RQQWWXRPJPJJCB7BHBBHHN` took 57.7 seconds
in our run, which is not optimized. [Publication
2130M](https://tasvideos.org/2130M) by tool23 (37:19) plays the whole game. We
have not found this ACE elsewhere.

**Verify it:** BizHawk 2.11.1, its own movie player, NesHawk core (the movie
header selects it; quickerNES is the default), power-on start · ROM: Princess
Tomato in the Salad Kingdom (USA), SHA-1
6DD9020FD8D525A87BE93F3A0E1A87D12100475E without the 16-byte header,
EA664585720E588B643A38D87E47EE1C279864EE with it. The same buttons also reach
the ending in FCEUmm and Mesen 2.1.1. The timing of the typing matters: the same
letters typed slowly crashed the game, so this is not practical by hand. With
one wrong symbol the password is refused. Not tested on a console.

**Video:** [A Password That Is a Program: Princess Tomato's Ending in 12.7
Seconds (ACE, NES)](https://youtu.be/WOrh8Od_1Cg)
