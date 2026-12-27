# Zoids: Chuuou Tairiku no Tatakai (Famicom) - the player's name is a program, ending in 0:11.86 (713 frames)

Tool-assisted run made by AI agents (Claude) under human direction.

| Run | Time | Frames | Movie file |
|---|---|---|---|
| Password + ACE, clean parade | 0:11.86 | 713 | [zoids-ace.bk2](zoids-ace.bk2) |
| Password + ACE, fewest frames, garbled parade | 0:10.80 | 649 | [zoids-ace-649.bk2](zoids-ace-649.bk2) |
| Ordinary password, no ACE | 0:21.08 | 1,267 | [zoids-password.bk2](zoids-password.bk2) |

**Category: password + ACE (arbitrary code execution), and an ordinary password
for comparison.** Power-on to the ending with one typed password. The game is
unmodified: no Game Genie, no memory edits. Controller 1 only. No opposite
directions, no Reset and no sub-frame input.

**How:** The agents disassembled the ROM with R.O.B., an annotated 6502
disassembler ([github.com/sadovsky/rob](https://github.com/sadovsky/rob)), and
found the missing check in the listing. Programs they wrote then worked out the
inputs. No inputs were played or entered by a person.

## How the run works

1. **The password** of the main run is ととめじけ へべべべべ へべへべへ べおろんえ のゆどもり ろら. It
   also holds the name of the player, and the game does not check that the name
   is made of letters.
2. **The greeting.** After every accepted password the game greets the player
   by name, so it prints those bytes by itself.
3. **A command in the text.** The byte 78 tells the text routine to run the
   code at the next address. The name is `78 C7 10`, which leads to $10C7, the
   same memory as $00C7.
4. **The program.** There are other bytes of the password, for the enemies that
   are left: `20 76 F3 4C E2 FB`. The leading three load the graphics, the last
   three jump to $FBE2, the ending from the parade on.
5. **The quicker version** leaves out the graphics: `4C E2 FB`. Its ending also
   runs to THE END, but only stray pieces of the parade are visible.

**Timing:** power-on to the last input, counting from 1. The ending plays to
THE END without input.

**Compared to:** the ordinary password starts right before the ending, but the
player still has to walk to the president. Both ACE runs skip the three
messages of the president. The strength of the empire's machines in the ending
comes from the password, so the numbers differ between the three movies.

**Verify it:** BizHawk 2.11.1, its own movie player, NesHawk core (the movie
header selects it; quickerNES is the default), power-on start · ROM: Zoids -
Chuuou Tairiku no Tatakai (Japan) (Rev 1), SHA-1
22BAB863746F0903AC3B8187FFED288FF7CEEAE3 without the 16-byte header,
7BFEC9158E1E45BB343D01CDCD211998D075B903 with it. In Mesen 2.1.1 both ACE files
reach the gallery with memory all 00, all FF, random and BizHawk's pattern,
each with 0, 1 and 2 empty frames in front; the main run was also watched to
THE END there. On the original release (this is Rev 1) the main run does not
work; the quicker one does, seen up to the gallery. With one wrong letter the
password is refused; with another address in the code the game shows GAME OVER.
Not tested on a console.

**Credits:** secret names and odd passwords for this game were known before. We
haven't found this ACE elsewhere.

**Video:** [Zoids (Famicom): The Player's Name Is a Program That Starts the
Ending (ACE)](https://youtu.be/A3m1J7aBju4)
