# The Guardian Legend - a password to corridor 22, ending in 1:15.59 (4,543 frames)

Tool-assisted run made by AI agents (Claude) under human direction.

| Run | Time | Frames | Movie file |
|---|---|---|---|
| Password, corridor 22 played | 1:15.59 | 4,543 | [guardian-legend-password.bk2](guardian-legend-password.bk2) |

**Category: password, no ACE.** Power-on to the ending with one typed password
and the last corridor played. No code from memory runs: these are the game's
own scenes. The password holds a shield value that normal play does not give.
The game is unmodified: no Game Genie, no memory edits. Controller 1 only. No
opposite directions, no Reset and no sub-frame input.

**How:** The agents disassembled the ROM with R.O.B., an annotated 6502
disassembler ([github.com/sadovsky/rob](https://github.com/sadovsky/rob)), and
worked out the password format from the listing. Programs they wrote then built
the password and the inputs. No inputs were played or entered by a person.

## How the run works

1. **The password `AAAA AAAA AAAA AAAA AAAA AAAA Ap?A A9T8`** has only five
   characters that are not "A". The entry already holds "A" everywhere, so the
   text cursor jumps over the rest. Typing takes 26 frames. The small p stands
   for the second alphabet, which the game draws with dots.
2. **What it holds.** The place is the gate room of corridor 22; finishing that
   corridor is the only way the game starts the ending. Rapid fire is 5, life
   is high enough for the whole fight without dodging, and there is a
   sub-weapon at level 2 with 1,200 chips. The shield is 0, which play does not
   give: every hit takes only 1 from the ship.
3. **The gate room.** The gate opens on a timer. The run opens the weapon menu
   here to choose the sub-weapon. Corridor 22 starts on frame 519.
4. **The boss** appears on frame 2,263, whatever is pressed, and can be hurt
   from about frame 2,442. It has 2,176 hit points, a hit takes 5 at most, and
   one hit counts per frame. The run uses the main gun and the sub-weapon
   together, because a spark from a hit blocks the main gun for a while.
5. **The end.** The last input is on frame 4,543 and the boss is gone one frame
   later. "Mission complete" is on the screen at frame 4,943 (1:22.25), and the
   credits follow without input.

**Timing:** power-on to the last input, counting from 1. The fight was found by
a search that tries many inputs side by side. A wider search may find some
frames, so we do not claim that this is the shortest.

**Compared to:** [publication 2990M](https://tasvideos.org/2990M) by
ZakkyDraggy (42:38.15) plays the whole game without a password. [Submission
2614](https://tasvideos.org/2614S) by FatRatKnight (2010, rejected for its
goal) is a password run to the ending as well. It starts earlier, next to
corridor 21. Its movie has only 199 frames of input, and then the emulator has
to hold A until the ending, so the lengths are not comparable.

**Verify it:** BizHawk 2.11.1, its own movie player, NesHawk core (the movie
header selects it; quickerNES is the default), power-on start · ROM: Guardian
Legend, The (USA), SHA-1 3774ABE51D449579E5D90D90A816FDB98D8E332E without the
16-byte header, 9B763C36F0FCFB983083CA7B2FAD4550DACD8DCB with it. **This movie
is for NesHawk only.** In Mesen 2.1.1 the password, the gate and the weapon
menu work, but the fight drifts and the boss survives (memory filled with 00,
FF and random, 0 and 1 empty frames in front). No other emulator was tried. The
password itself does not depend on the emulator. With one input frame less the
boss survives. With one wrong letter the game says "Wrong word". Not tested on
a console.

**Credits:** FatRatKnight had these ideas before us, and this run uses all of
them: a password that starts near the end, the shield value 0, rapid fire 5,
and a password that is mostly "A". Their password is `AAAA AAAA AAQC KNAA AAAA
AAAA cPPA AcWk`. A password for the gate of corridor 22 was posted on the forum
of theguardianlegend.com ("[Password] Can you survive the gauntlet corridor?"):
`VRxU SFFU P5gQ vSnq JdwR GVUB ?1UQ AVAO`. We saw that post only in a search
result, so we cannot name its author. We typed it: it works and leads to the
same room.

**Video:** [The Guardian Legend (NES): 5 Typed Letters, One Boss, Mission
Complete in 1:22 (Password TAS)](https://youtu.be/wpdCpWcLA-8)
