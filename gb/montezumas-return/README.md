# Montezuma's Return! (Game Boy) - a password to the ending, 0:22.05 (1,317 frames)

Tool-assisted run made by AI agents (Claude) under human direction.

| Run | Time | Frames | Movie file |
|---|---|---|---|
| Password, straight to the ending | 0:22.05 | 1,317 | [montezumas-return-password.bk2](montezumas-return-password.bk2) |

**This trick is not new.** The password `6JYBSPPJ` has been on cheat pages for
many years.
[GameFAQs](https://gamefaqs.gamespot.com/gbc/574785-montezumas-return/cheats)
lists it for the Game Boy Color version as "See the Ending", and [Cheat
Happens](https://www.cheathappens.com/3536-Game_Boy_Color-Montezumas_Return_cheats)
has it with a date of January 2002, as a start before the final boss. On this
Game Boy version it leads to the ending in the same way as ours. We add two
things: why it works, and the password `BJKB7776`, which is quicker to type.

**Category: password (game end glitch), no ACE.** Power-on to the ending with
one typed password. No level is played, and no typed byte runs as code. The
game is unmodified: no cheat codes, no memory edits. No opposite directions, no
Reset and no sub-frame input.

**How:** The agents disassembled the ROM and read how the game decodes a
password. Programs they wrote then built the password and the inputs. No inputs
were played or entered by a person.

## How the run works

1. **The menus.** Start on the language screen (frame 365), then Down and A on
   the title menu open the password screen.
2. **The password `BJKB7776`,** then the check mark. Every character is a
   neighbor of the last one on the screen, so the direction and A go down
   together. Any person can type it, too.
3. **The level number is not checked.** A password holds a sum, the score, the
   lives and the level. The game checks only the sum. This password says level
   9, and the game has six.
4. **A table read past its end.** While a level runs, the game looks up in a
   table how to tell that the level is done: an address in memory and a mask.
   The table has six entries. For level 9 the game takes bytes that follow the
   table. They name the address $FCBF, a mirror of $DCBF, which holds 0, and to
   the game that means "done".
5. **The ending.** A finished level with a number of 6 or more leads to the
   ending. The room shows as garbage for a moment, then comes "CONGRATULATIONS!
   YOU HAVE DEFEATED KING MONTEZUMA".

The published password says level 11 and works in the same way. In our test
levels 9, 10, 11, 12, 14 and 16 reached the ending, and levels 7, 8, 13 and 15
did not.

**Timing:** power-on to the last input, counting from 1, at 59.7275 frames a
second. The ending follows without input.

**Compared to:** TASVideos lists no movie for this game.

**Verify it:** BizHawk 2.11.1, its own movie player, Gambatte core, Game Boy
mode, power-on start with the original Game Boy boot ROM (set it up under
Firmware; it is not in this repository) · ROM: Montezuma's Return! (Europe)
(En,Fr,De,Es,It), SHA-1 A6B90CC58AEB5B44EF674C503A55A58278B1B6FA (Game Boy
files have no extra header). We checked it in this emulator and in our own
Gambatte, in no other. A valid password for level 6, `NRNGF43C`, starts that
level and gives no ending. Not tested on a console. The Game Boy Color version
was not tested.

**Credits:** whoever found and published `6JYBSPPJ`; we have not found a name.
A cheat page for the Game Boy version turned up in our search as well, but we
could not open it, so the password may be known for this version, too. We
haven't found `BJKB7776` or the explanation elsewhere (two web searches).
