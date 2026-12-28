# Kabuki: Quantum Fighter - title code to the last round, ending in 0:29.47 (1,771 frames)

Tool-assisted run made by AI agents (Claude) under human direction.

| Run | Time | Frames | Movie file |
|---|---|---|---|
| Debug code | 0:29.47 | 1,771 | [kabuki-quantum-fighter-debug.bk2](kabuki-quantum-fighter-debug.bk2) |

**Category: debug code, not ACE.** Power-on to the ending with a code of the
game itself. It gives a round select, and a button that clears the round. No
round is played. The game is unmodified: no Game Genie, no memory edits. **It
uses two controllers.** No opposite directions, no Reset and no sub-frame
input. TASVideos does not accept this category for publication.

**How:** The agents disassembled the ROM with R.O.B., an annotated 6502
disassembler ([github.com/sadovsky/rob](https://github.com/sadovsky/rob)), and
read what the title code turns on. Programs they wrote then found the earliest
frames that work for the presses. No inputs were played or entered by a person.

## How the run works

1. **The intro.** Start is held from power-on. That skips the copyright screen,
   the logo and the story.
2. **The code** on the title screen, with controller 2: A 8 times, B 4 times,
   Right 16 times (frames 474 to 524). The last A goes together with the first
   B, and the last B with the first Right, so it takes 26 presses. Start on
   controller 1 comes with the last one.
3. **The round.** On the round card Up now raises the number. 12 times Up makes
   it round 12, in the last area (frames 906 to 928). Then A.
4. **The clear button.** In play, A on controller 2 ends the round as cleared
   (frame 957). After round 12 comes the ending.
5. **The talk.** The ending starts with a talk. A+Start is held to skip through
   it, up to the last input.

**Is it the real ending?** By the listing, a won round 12 sets the same number
and goes the same way. We have read that, but not played it.

**Timing:** power-on to the last input, counting from 1. The report, the staff
list and THE END run without input; THE END is there by about frame 3,900. We
have not shown that the run cannot be shorter.

**Compared to:** [publication 2921M](https://tasvideos.org/2921M) by nitsuja
and Alyosha (9:14.19) plays the whole game without the code. That is another
goal, so the two times are not a comparison.

**Verify it:** BizHawk 2.11.1, its own movie player, NesHawk core (the movie
header selects it; quickerNES is the default), power-on start · ROM: Kabuki -
Quantum Fighter (USA), SHA-1 F26B28562F78FC027C0CA8993F70F2F1F75C8D41 without
the 16-byte header, CF9EEB5D3F50E0663E2121C558CBB68F62905D1C with it. The movie
also reaches THE END in Mesen 2.1.1, with the memory all 00 at power-on.
Without the title code the round stays 1, and controller 2 clears nothing. Not
tested on a console.

**Credits:** The code, the round select and the clear button were known: they
are listed at
[GameSpot](https://www.gamespot.com/games/kabuki-quantum-fighter/cheats/) and
[8-Bit
City](http://8bitcity.blogspot.com/2011/10/kabuki-quantum-fighter-nes-cheats-game.html).
We haven't found a run that uses them to reach the ending.
