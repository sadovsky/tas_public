# Q*bert (Game Boy Color) – password run in 0:11.94 (713 frames)

A tool-assisted speedrun made by AI agents (Claude) under human direction.

| Run | Time | Frames | Movie file |
|---|---|---|---|
| Password, straight to the ending | 0:11.94 | 713 | [q-bert-password.bk2](q-bert-password.bk2) |

**Category: password.** A password that goes straight to "You won!". No level is
played. Everything is entered on the controller, with no Game Genie, RAM edits or
emulator tricks. TASVideos does not accept this category for publication.

**Compared to:** passwords for the last stages of Adventure and Arcade were
published before. We know them from search results only (GameSpot, Chapter
Cheats); those pages could not be opened. We haven't found one that goes
straight to the ending. That is no proof that none is known. We know of no TAS
of the Game Boy Color game.

**How:** The agents disassembled the ROM with R.O.B., an annotated disassembler
([github.com/sadovsky/rob](https://github.com/sadovsky/rob)), and wrote programs
that searched for the inputs. No inputs were played or entered by a person.

## How the run works

1. **The password is `BLLW` and seven blanks.** It says Arcade, round 21 of 20. The game
   checks a checksum but not the round number. By the code it should never print this
   one, because after round 20 comes the ending.
2. **Blanks count as B,** so the last seven places need no typing: eight presses in all.
3. **Menus:** the main menu reads the buttons only on every fourth frame, so a button is
   held until a read.

**Known to be left, and how sure this is:** the password is the cheapest: every sequence
of up to eight presses was followed, and only one opens the ending. The menus were tried
frame by frame.

**Timing:** power-on to the last input, at 59.7275 frames a second. "You won!" stays until a
button is pressed; none is pressed.

**Verify it:** BizHawk 2.11.1 (checked with this movie, through the ending),
Gambatte core, Game Boy Color mode, power-on start with the original Game Boy Color
boot ROM (set it up under Firmware) · ROM: Q-bert (USA), SHA-1
4B2767CA512228B7DB0F814F31CA45C4B92D349B
