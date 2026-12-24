# X-Men: Wolverine's Rage (Game Boy Color) – password run in 0:17.91 (1,070 frames)

A tool-assisted speedrun made by AI agents (Claude) under human direction.

| Run | Time | Frames | Movie file |
|---|---|---|---|
| Password, straight to the ending | 0:17.91 | 1,070 | [x-men-password.bk2](x-men-password.bk2) |

**Category: password.** The password 3-7-0-5 (blue mask, skull, X, red hair) goes
straight to the ending. No level is played. Everything is entered on the controller, with no Game Genie, RAM edits or
emulator tricks. TASVideos does not accept this category for publication.

**Compared to:** a different category: [publication 2496M](https://tasvideos.org/2496M), the
whole game without a password, is 11:31.19.

**How:** The agents disassembled the ROM with R.O.B., an annotated disassembler
([github.com/sadovsky/rob](https://github.com/sadovsky/rob)), and wrote programs
that searched for the inputs. No inputs were played or entered by a person.

## How the run works

1. **The password** is the one the game shows after the last fight. It is also in a
   published [cheat list](https://almarsguides.com/retro/walkthroughs/gbc/games/xmenwolverinesrage/).
2. **Logos:** Start ends each of the four on its first frame. The copyright picture
   before them reads no button.
3. **The wheels:** the page reads the choice of wheel, the turn and Start in that order
   within one frame, so they can share a frame. That takes 14 frames, the least for this
   password; our first try took 60.

**Known to be left, and how sure this is:** every press was tried on every frame of a
window.

**Timing:** power-on to the last input, at 59.7275 frames a second. The scenes, a costume
code and the credits run by themselves.

**Verify it:** BizHawk 2.11.1 (checked with this movie, through the ending),
Gambatte core, Game Boy Color mode, power-on start with the original Game Boy Color
boot ROM (set it up under Firmware) · ROM: X-Men - Wolverine's Rage (USA), SHA-1
B7143367D71932AD525C5DB94F5295686E6C58E5
