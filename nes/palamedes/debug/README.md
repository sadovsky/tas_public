# Palamedes - hidden DEMO TEST menu, ending in 0:07.99 (480 frames)

Tool-assisted run made by AI agents (Claude) under human direction.

**This is not a played game.** A hidden menu, DEMO TEST, only shows the ending
scene. The menu was known before
([GameFAQs](https://gamefaqs.gamespot.com/nes/587504-palamedes/cheats)).

| Run | Time | Frames | Movie file |
|---|---|---|---|
| Debug code | 0:07.99 | 480 | [palamedes-debug.bk2](palamedes-debug.bk2) |

**Category: debug code, not ACE.** Power-on to the last input before the
ending, through a hidden menu that is in the cartridge. The game is unmodified:
no Game Genie, no memory edits. **It uses two controllers.** No opposite
directions, no Reset and no sub-frame input. TASVideos does not accept this
category for publication.

**How:** The agents disassembled the ROM with R.O.B., an annotated 6502
disassembler ([github.com/sadovsky/rob](https://github.com/sadovsky/rob)), and
read how the menu opens and what it starts. Then they searched for the earliest
frames for the presses. No inputs were played or entered by a person.

## How the run works

1. **The logo.** Start on controller 1 skips the HOT-B logo (frame 464).
2. **The menu.** On the title screen controller 1 presses Start while
   controller 2 holds A+Right (frames 466 to 468). The game checks controller 2
   there and opens the menu DEMO TEST instead of a game.
3. **ENDING.** Down four times goes from STAGE CLEAR 1 to ENDING (frames 473 to
   479).
4. **Start** on frame 480. The ending begins.

**Is it the real ending?** By the code, yes: the menu enters the same path that
a won tournament takes, just after the last bracket screen. We have not
compared it with the ending of a played tournament.

**Can you do it yourself?** Yes, with two normal controllers: hold Right+A on
controller 2 and press Start on controller 1 at the title screen. Then choose
ENDING. No exact timing is needed. We have not tested it on a console.

**Timing:** power-on to the last input, counting from 1. The ending runs
without input: the park, the staff list and the picture with FIN, at about
frame 5,400. Then the game goes back to its title screen. We do not claim that
this is the shortest.

**Compared to:** our [tournament run](../) plays the game, 5:12.44. That is
another goal, so the two times are not a comparison. TASVideos has no
publication of this game.

**Verify it:** BizHawk 2.11.1, its own movie player, NesHawk core (the movie
header selects it; quickerNES is the default), power-on start · ROM: Palamedes
(USA), SHA-1 1694A65DE6C5EDE691794BB58CC94924CCB698FB without the 16-byte
header, 4E1829EAFE317465022505AFDD4F090C644E6FA7 with it. The ending also comes
in FCEUmm, and in Mesen 2.1.1 in 9 of 9 settings (0, 1 and 2 empty frames in
front, with the memory at power-on all 00, all FF and random). With the same
inputs, but without controller 2, an ordinary game starts. Not tested on a
console.

**Credits:** The menu was known:
[GameFAQs](https://gamefaqs.gamespot.com/nes/587504-palamedes/cheats) lists the
buttons.
