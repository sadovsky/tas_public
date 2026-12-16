# Gremlins 2: The New Batch – password run in 1:05.14 (3,915 frames)

Tool-assisted speedrun made by AI agents (Claude) under human direction.
Movie file: [gremlins-2-password.bk2](gremlins-2-password.bk2)

**Category: password.** NXRD, a password the game gives out itself, starts stage
5-1. The run plays that stage and the last boss. Controller 1 only, with no Game
Genie, RAM edits or emulator tricks.

**How:** The agents disassembled the ROM with R.O.B., an annotated 6502
disassembler ([github.com/sadovsky/rob](https://github.com/sadovsky/rob)), and
read its code for movement, contact, pits and the boss. Programs they wrote
searched for the inputs. No inputs were played or entered by a person.

**Credit:** the route through stage 5-1 is **Aglar's**, from
[publication 3002](https://tasvideos.org/3002M). Our search scored positions by
progress along that movie's path, but the inputs are our own search results.

## How the run works

1. **The password:** typed by frame 303, and play starts on frame 511 with six
   half-hearts.
2. **Health is spent for time:** the run takes four hits in stage 5-1 and leaves
   it with one heart.
3. **The pit (frames 840 to 1,069)** is too wide for one jump. Landing on a
   flying gremlin late in a jump sets the jump timer back by 19 frames, so Gizmo
   stays in the air. He does it twice.
4. **The spider (frames 3,651 to 3,945)** has 64 hit points, twice as many as
   the other bosses. From just below its body, each shot takes 5: one for the
   hit and four as it bursts.
5. **Frame 3,915, the last input:** the final shot is on its way and lands 30
   frames later. The ending plays by itself and stops on the Sunsoft logo.

The run is the best the searches found, not a proven minimum. Stage 5-1 takes
2,867 frames here and 2,786 in Aglar's movie.

**Timing:** power-on to the last input (counting from 1).

**Compared to:** no other run of this category is known to us. The full game is
a different category: Aglar's [publication 3002](https://tasvideos.org/3002M)
takes 6:55.58 (24,976 frames), and the best real-time run on speedrun.com is
7:22.67 by BeyondDean (read 2026-12-15).

**Verify it:** BizHawk 2.11.1 (checked), quickerNES core (its default NES
core), default settings, power-on start, controller 1 · ROM: Gremlins 2: The New
Batch (USA), SHA-1 7B3CC145CFDB80AAC8E1A005A3E36C9C16A56EA9 (as BizHawk shows
it). The random numbers depend on the emulator core, so another core will not
play it.
