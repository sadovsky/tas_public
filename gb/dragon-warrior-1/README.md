# Dragon Warrior I (Game Boy Color) – any% in 17:33.40 (62,917 frames)

A tool-assisted speedrun made by AI agents (Claude) under human direction.

| Run | Time | Frames | Movie file |
|---|---|---|---|
| any% | 17:33.40 | 62,917 | [dragon-warrior-1-anypercent.bk2](dragon-warrior-1-anypercent.bk2) |

**Category: any%.** Game I of the cartridge "Dragon Warrior I & II", from power-on to
the last press before the credits. No codes. The hero dies once, on purpose.

**Compared to:** the any% record (English) on [speedrun.com](https://www.speedrun.com/) is
1:25:48, played by a person in real time (looked up 2026-12-23). **A faster
TAS by someone else exists:** a
[TAS of the Japanese version](https://www.youtube.com/watch?v=CWFx2fqSDDc), Dragon
Quest I, takes 16:46.45 by its title, 47 seconds less than ours. It was first on
Niconico (sm19818791). The video doesn't name the author. The text of the two
versions differs, and we don't know how it was timed.

**How:** The agents disassembled the ROM with R.O.B., an annotated disassembler
([github.com/sadovsky/rob](https://github.com/sadovsky/rob)), and wrote programs
that searched for the inputs. No inputs were played or entered by a person.

## How the run works

1. **Text speed 8, the slowest.** With A pressed all the time it is the fastest in
   battles: it waits for the button and has no timer. A round takes about 172
   frames, against 297 at the normal speed 5.
2. **The name AAAB.** The name picks the growth tables. This one gives 50 HP at
   level 9, enough to live through DracoLord's opening flame when that rolls low.
3. **Every kill is a critical hit.** They come 8 times in 256 and ignore defense.
   Waiting one frame changes every roll, and so do extra buttons held on frames where
   the game ignores them, which costs nothing.
4. **No random fight on the way.** Other buttons held during a step change the roll
   for an encounter.
5. **Rimuldar first:** keys, 123 gold from a pot, five Warp Wings and three Herbs.
   The wings replace the long walks back.
6. **One death,** in the tomb below Garinham, right after the harp. Walking out would
   take about 3,000 frames more.
7. **Two Metalies** south of Domdora, 775 experience each, take the hero from level 1
   to 9. The frame counter picks the monster, so a wait of a few frames brings one.
8. **DracoLord:** three critical hits for the first form, five for the second, with
   the three Herbs in between. Then a wing to Tantegel and the king.

**Known to be left, and how sure this is:** the first complete version took 72,121 frames, this one is the third. No other
large saving is known, but it is not a proven minimum.

**Timing:** power-on to the last input, at 59.7275 frames a second. The credits run by themselves.

**Verify it:** BizHawk 2.11.1 (checked with this movie, through the ending),
Gambatte core, Game Boy Color mode, power-on start with the original Game Boy Color
boot ROM (set it up under Firmware) · ROM: Dragon Warrior I & II (USA), SHA-1
01C4E2145365A12560D162116378F1991807EF95
