# Spider-Man (Game Boy Color) – password run in 0:58.75 (3,509 frames)

A tool-assisted speedrun made by AI agents (Claude) under human direction.

| Run | Time | Frames | Movie file |
|---|---|---|---|
| Password, straight to the ending | 0:58.75 | 3,509 | [spider-man-password.bk2](spider-man-password.bk2) |

**Category: password.** The password `MXYZY` goes straight to the ending. No level is
played. Everything is entered on the controller, with no Game Genie, RAM edits or
emulator tricks. TASVideos does not accept this category for publication.

**Compared to:** a password to the end was published before: cheat lists have
`S8KR6` and `V8PS-` for "End", and `99999` for the last boss
([Absolut Cheats](https://www.absolutcheats.com/gbc/spiderman-cheats),
[Cheatbook](https://www.cheatbook.de/cfiles/spidermangameboycolor.htm)). We did
not play them. `MXYZY` is our own, chosen because it is quick to enter. We know
of no TAS of this game.

**How:** The agents disassembled the ROM with R.O.B., an annotated disassembler
([github.com/sadovsky/rob](https://github.com/sadovsky/rob)), and wrote programs
that searched for the inputs. No inputs were played or entered by a person.

## How the run works

1. **The password** is built from the checksum: story step 14, the ending. The game
   accepts steps 0 to 14; from what we read it never prints 14.
2. **Twelve frames, twelve presses.** All 24,512 valid passwords for step 14 were listed,
   and this one is the quickest to enter. It goes in by frame 693 (0:11.60).
3. **Title:** Down and A together pick "Continue" in one frame, because the game handles
   the arrow first and the choice after it.
4. **The rest is pages.** The ending and the credits wait for a button on each page, and
   Start is pressed the moment each page takes it. The last one brings up "THE END?".

**Known to be left, and how sure this is:** the letters can't be read back from
the screen's memory before frame 692, so the password can't be accepted sooner; about
15,000 tries agreed with that, which is not a proof.

**Timing:** power-on to the last input, at 59.7275 frames a second. "THE END?" stays until a
button is pressed.

**Verify it:** BizHawk 2.11.1 (checked with this movie, through the ending),
Gambatte core, Game Boy Color mode, power-on start with the original Game Boy Color
boot ROM (set it up under Firmware) · ROM: Spider-Man (USA), SHA-1
EA432C3F2B0D92B4CF03D762E273ABC68F45F072
