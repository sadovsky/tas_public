# Gex: Enter the Gecko (Game Boy Color) – password run in 1:30.98 (5,434 frames)

A tool-assisted speedrun made by AI agents (Claude) under human direction.

| Run | Time | Frames | Movie file |
|---|---|---|---|
| Password, last level played | 1:30.98 | 5,434 | [gex-password.bk2](gex-password.bk2) |

**Category: password.** A password with every remote and 99 lives, then the last
level is played. Everything is entered on the controller, with no Game Genie, RAM edits or
emulator tricks. TASVideos does not accept this category for publication.

**Compared to:** speedrunners did this before us, in real time. In "Passwords
allowed" a password gives all 34 remotes, and only the last boss is left:
[2:25 by KAJ](https://www.youtube.com/watch?v=xYFas2FTKIA) (2020) and
[6:50.57 by Surg1calSwanz](https://www.youtube.com/watch?v=WKOe1-lWMH8) (2021).
Their clocks don't start at power-on like ours, so the times are not a
comparison. [speedrun.com](https://www.speedrun.com/gex2gbc) doesn't list that
category now (checked 2026-12-29). Passwords for all remotes and for 256 lives
are on [Cheat Happens](https://www.cheathappens.com/3502-Game_Boy_Color-GEX_Enter_The_Gecko_cheats).
The password here is our own. We know of no TAS of the Game Boy Color game.

**How:** The agents disassembled the ROM with R.O.B., an annotated disassembler
([github.com/sadovsky/rob](https://github.com/sadovsky/rob)), and wrote programs
that searched for the inputs. No inputs were played or entered by a person.

## How the run works

1. **The password** is 28 arrows: `HHHHHHHHHHHHHHHHHHHHGBEDCGAA`, where A to D are A
   with Right, Left, Up, Down and E to H are B with the same. An 8-bit sum is its only
   check. It was worked out from the code.
2. **The first door:** Gex stands in front of the door he needs, and Up counts 73
   frames before he seems to be under control.
3. **The lift** rises 1 pixel a frame. Gex bounces on it and leaves with the first
   bounce that reaches the ledge.
4. **The level** is run at full speed from start to door. Rez flies after Gex a little
   faster than he runs. The jumps are placed to keep Rez high, so that he passes over
   Gex's head at the door.
5. **Rez** loses one of ten points for each pedal, and the two pedals must be taken in
   turn. Gex bounces off one, flies to the edge of the other platform and bounces once
   more onto its pedal: 108 frames a time.
6. **The last input** is 35 frames before the tenth pedal. Gex flies and falls the
   rest.

**Known to be left, and how sure this is:** 108 frames is the least for a crossing in every
landing the search kept. The menu presses and the order of the doors were tested but
not proven.

**Timing:** power-on to the last input, at 59.7275 frames a second. The ending then waits
for a button on each page; none is pressed.

**Verify it:** BizHawk 2.11.1 (checked with this movie, through the ending),
Gambatte core, Game Boy Color mode, power-on start with the original Game Boy Color
boot ROM (set it up under Firmware) · ROM: Gex - Enter the Gecko (USA), SHA-1
A05A530B3272634C8D3FEDB6FD6EAF8B00B5CF9C
