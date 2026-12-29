# Galaga: Destination Earth (Game Boy Color) – password run in 0:39.01 (2,330 frames)

A tool-assisted speedrun made by AI agents (Claude) under human direction.

| Run | Time | Frames | Movie file |
|---|---|---|---|
| Password, last wave played | 0:39.01 | 2,330 | [galaga-password.bk2](galaga-password.bk2) |

**Category: password.** A password for the last of the 80 waves, which is then played.
Everything is entered on the controller, with no Game Genie, RAM edits or
emulator tricks. TASVideos does not accept this category for publication.

**Compared to:** nothing in this category that we know of. We found no TAS of the
Game Boy Color game and no published password for it (one web search, YouTube).
That is no proof that there is none.

**How:** The agents disassembled the ROM with R.O.B., an annotated disassembler
([github.com/sadovsky/rob](https://github.com/sadovsky/rob)), and wrote programs
that searched for the inputs. No inputs were played or entered by a person.

## How the run works

1. **The password is `_JDHWM`,** with the first place left blank. The game prints
   `KFDHRX` for wave 80, but other pairs of letters give the same numbers. This one
   needs the least time to enter. The game accepts it and can't print it, because it
   never leaves a blank.
2. **52 aliens with 61 shots.** At most 32 aliens exist at a time, and each of the
   first 20 to die sends a new one, so the first kills must come early.
3. **Three shots** can be in the air, and a miss blocks one for up to 30 frames. So the
   ship shoots at low aliens, which frees the shot at once.
4. **Luck:** the random numbers are fixed at power-on, but everything the ship does
   changes what the aliens do next. The search tried many openings.

**Known to be left, and how sure this is:** the password is the
cheapest possible, the wave is not proven. Of the last nine searches seven stopped at
2,334 frames.

**Timing:** power-on to the last input, at 59.7275 frames a second. "You won" and the name
entry follow without a press.

**Verify it:** BizHawk 2.11.1 (checked with this movie, through the ending),
Gambatte core, Game Boy Color mode, power-on start with the original Game Boy Color
boot ROM (set it up under Firmware) · ROM: Galaga - Destination Earth (USA), SHA-1
E2D16612C7CBEB3DA07BE696D154E366CBB3FCDD
