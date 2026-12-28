# Conan: The Mysteries of Time - the height of a monster runs as code, ending in 0:12.36 (743 frames)

Tool-assisted run made by AI agents (Claude) under human direction.

| Run | Time | Frames | Movie file |
|---|---|---|---|
| ACE | 0:12.36 | 743 | [conan-ace-743.bk2](conan-ace-743.bk2) |
| ACE, older and sturdier | 0:20.70 | 1,244 | [conan-ace-1244.bk2](conan-ace-1244.bk2) |

**Category: ACE (arbitrary code execution), no password.** Power-on to the last
input before the game's own ending. The first level is started, and no level is
finished. The game is unmodified: no Game Genie, no memory edits. Controller 1
only. No opposite directions, no Reset and no sub-frame input.

**How:** The agents disassembled the ROM with R.O.B., an annotated 6502
disassembler ([github.com/sadovsky/rob](https://github.com/sadovsky/rob)).
Their programs then played the game with random buttons, opened the item screen
at every fitting moment, and looked for jumps that the game survives. To find
such a jump they changed a counter in memory; the movies do it with buttons
only. Apart from the first moments, which follow the run by klmz (see Credits),
no inputs were played or entered by a person.

## How the run works

1. **The item screen.** Select opens it, and everything in the game waits. A or
   B closes it.
2. **The wrong bank.** The game gives each enemy its own small program, and it
   wakes them in turns. When the screen closes at the right moment, the program
   of an enemy goes on while the wrong part of the ROM is switched in. The
   processor runs picture data.
3. **The registers of the picture chip.** From there it gets to $2004. That
   answers with the height of the first object on the screen, a monster. Here
   it is $77, and as an instruction that is `RRA`: it changes a byte in memory.
   The next answers give the address: $52, the number of the level.
4. **Level 64.** That happens twice, and the number goes from 0 to 128 to 64
   (frame 660), and the game goes on. A closes the item screen, which is still
   open.
5. **A lost life.** The game looks at the number of the level when Conan starts
   again. So the run lets Conan lose a life (frame 883). The number is 8 or
   more, and the game goes to its ending.

**Timing:** power-on to the last input, counting from 1. Conan still falls
after the last input, and the ending starts at about frame 885, without input.
We have not shown that the run cannot be shorter.

**Compared to:** [publication 3765M](https://tasvideos.org/3765M) by klmz
(4:59.77, 18,016 frames) plays the whole game. That is another goal, so the two
times are not a comparison. The last picture, "Conan the King", is the same as
in the ordinary ending.

**Verify it:** BizHawk 2.11.1, its own movie player, NesHawk core (the movie
header selects it; quickerNES is the default), power-on start · ROM: Conan
(USA), SHA-1 A596137B2300A326DD730EFC7ACD46A8C69F1BFE without the 16-byte
header, 446C022C26028A51F20CFF6B589DF300A49316F5 with it. **The run depends on
what the registers of the picture chip answer, and on the memory at power-on.**
The second movie, 1,244 frames, is sturdier; see the table. It sets the level
to 128, not 64, and also needs a lost life. Neither movie works in FCEUmm, with
four different memory contents and moved by -2 to +1 frames; we did not look
into why. With the item screen closed 8 frames later, the number of the level
stays 0, and there is no ending (both movies). Emulators differ in what these
registers answer, and so may consoles. Not tested on a console.

| Emulator | Empty frames in front | Memory at power-on | 743 frames | 1,244 frames |
|---|---|---|---|---|
| BizHawk 2.11.1, NesHawk | 0 | its own | ending | ending |
| Mesen 2.1.1 | 0 | all 00 | ending | ending |
| Mesen 2.1.1 | 0 | all FF | no ending | ending |
| Mesen 2.1.1 | 0 | BizHawk's pattern (four bytes 00, four bytes FF) | ending | ending |
| Mesen 2.1.1 | 0 | random | ending in 3 of 11 tries | ending in 6 of 11 tries |
| Mesen 2.1.1 | 1 or 2 | all 00, all FF, BizHawk's pattern, random | no ending | no ending |

**Credits:** [klmz](https://tasvideos.org/3765M): the buttons of both movies
follow that run in the first moments of play (in the faster one up to frame
306, 6 frames later than there). After that they are our own. We haven't found
the jump elsewhere: not on the TASVideos page of that run, not in its
submission and topic, and not in three web searches.

**Video:** [Conan (NES) ACE TAS: Closing the Item Screen Leads to the Ending in
15 Seconds, No Password](https://youtu.be/Ac3ZfZJeplE)
