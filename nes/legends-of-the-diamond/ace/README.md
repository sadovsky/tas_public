# Legends of the Diamond - two controllers jump into the winner's ending, 0:16.91 (1,016 frames)

Tool-assisted run made by AI agents (Claude) under human direction.

| Run | Time | Frames | Movie file |
|---|---|---|---|
| ACE, no password, two controllers | 0:16.91 | 1,016 | [legends-of-the-diamond-ace.bk2](legends-of-the-diamond-ace.bk2) |

**Category: ACE (arbitrary code execution), no password.** Power-on to the
ending that the game shows to the winner of a tournament. **No tournament is
won or played:** this is the two-player game. The game is unmodified: no Game
Genie, no memory edits. Two controllers. **Both hold opposite directions for
one frame each,** Left+Right on controller 1 and Up+Down on controller 2, which
a normal controller does not allow. No Reset and no sub-frame input.

**How:** A scanner of ours plays games with random buttons and reports when the
processor runs something that is not known as code
([github.com/sadovsky/ace-ventura-nes-detective](https://github.com/sadovsky/ace-ventura-nes-detective)).
It found a wrong jump in this game. The listing of the ROM, made with R.O.B.,
an annotated 6502 disassembler
([github.com/sadovsky/rob](https://github.com/sadovsky/rob)), then showed the
missing check behind it. Programs that the agents wrote worked out the inputs.
No inputs were played or entered by a person.

## How the run works

1. **Two batters** hit the ball.
2. **A direction that does not exist.** The game turns the directions of the
   fielder into a number from 0 to 10 and looks up what to do. Up+Down+Right
   makes 11, and the game does not check.
3. **Into the buttons.** Entry 11 leads to the place where the buttons of the
   batter are kept. They read as a jump to $020C, the positions of the pictures
   on the screen.
4. **The right moment.** Those positions run as code, too. A program searched
   for a frame on which they lead back to the controllers: `4C BD E1`, JMP
   $E1BD.
5. **The ending.** $E1BD is the game's own code for changing the screen. It
   gets the number 8, the ending of a winner, with all 15 portraits.

**Timing:** power-on to the last input, counting from 1. The ending plays to
SEE YOU AGAIN without input. The run is not optimized: it is the earliest frame
our search found with a complete picture.

**Compared to:** the usual way to this ending is to win the one-player
tournament, which takes several full games. We did not measure it, and we have
not seen the ending after a won tournament.

**Verify it:** BizHawk 2.11.1, its own movie player, NesHawk core (the movie
header selects it; quickerNES is the default), power-on start · ROM: Legends of
the Diamond - The Baseball Championship Game (USA), SHA-1
21A046EDEE62736BE1C1A29E8688A935C605C6CD without the 16-byte header,
8A2BE81EE080791A3D63A76D879D2CC4D4A4C8FC with it. Playback works with BizHawk's
default settings; only to press the buttons live, Opposing directions (in
Config, Controllers) has to be set to **Allow**. No other emulator was tried;
the hits depend on exact timing. Without Up on the last frames, or with the
last two frames cut, play goes on; with other buttons from the batter the game
hangs. Not tested on a console.

**Credits:** We haven't found this elsewhere.

**Video:** [Legends of the Diamond (NES): Two Hits, Then the Winner's Ending in
17 Seconds (ACE)](https://youtu.be/e-1EwTEr3jY)
