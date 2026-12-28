# The Bugs Bunny Crazy Castle (Game Boy) - a program of four button presses, ending in 0:48.45 (2,894 frames)

Tool-assisted run made by AI agents (Claude) under human direction.

| Run | Time | Frames | Movie file |
|---|---|---|---|
| Password + ACE | 0:48.45 | 2,894 | [crazy-castle-1-ace.bk2](crazy-castle-1-ace.bk2) |

**Category: password + ACE (arbitrary code execution).** Power-on to the game's
own ending with one typed code. No stage is played to its end. The game is
unmodified: no cheat codes, no memory edits. No opposite directions, no Reset
and no sub-frame input.

**How:** The agents read how the game decodes a code, traced the stages that do
not exist in an emulator, and searched for the inputs with programs they wrote.
No inputs were played or entered by a person.

## How the run works

1. **A stage that does not exist.** The game has 80 stages. The code `X4JT`
   asks for stage 91, and the game does not check the number.
2. **A wrong song.** This stage has a song number that the game does not have.
   When the game starts the song, it jumps into its memory.
3. **The first two bytes.** There the processor runs into the last two readings
   of the buttons. Start+Down+Left after B+Left is `A8 22`. That stores one
   byte, $F2, at $C5CD, and the game goes on in a garbled stage. It works only
   if the music is at the right place, so the run waits 1,579 frames on the
   stage card.
4. **The program.** The game records the buttons of a stage for its VIDEO mode,
   from $C700 on: one byte for the buttons, one for the time they are held. The
   first press sets half of an address with its length, and the next one the
   other half with its buttons. With the presses after it, that one is also the
   program: `C6 02 29 02 26 13 E9`.
5. **The start.** Start pauses the game, and Select lets it go on. The wrong
   song starts again. Now the byte at $C5CD makes the game read its next
   address from our recording. The processor slides into the recording and runs
   the presses. They jump to $1358, where the game goes after its last stage.

**Timing:** power-on, with the logo of the boot ROM, to the last input,
counting from 1, at 59.7275 frames a second. The ending follows without input:
Bugs walks in, and the game writes CONGRATURATIONS !! YOU ARE GOOD PLAYER !!
(its own spelling). After that it goes back to its menu. The long wait on the
card is most of the run, and we have not shown that it cannot be shorter.

**Can a person do it?** No person has tried it. It does not have to be exact to
the frame, but it is tight: with everything else exact, the wait on the card
may be 0 to 4 frames longer, the first press of the program 5 frames shorter to
4 longer, and the press that makes `26 13` 0 to 6 longer. The other steps have
more room. So several windows of 5 to 10 frames each have to be hit, one after
the other.

**Compared to:** [publication 6518M](https://tasvideos.org/6518M) by
stochastique and Aran_Jaeger (41:56.03) plays the whole game. That is another
goal, so the two times are not a comparison.

**Verify it:** BizHawk 2.11.1, its own movie player, Gambatte core, Game Boy
mode, power-on start with the original Game Boy boot ROM (set it up under
Firmware; it is not in this repository) · ROM: Bugs Bunny Crazy Castle, The
(USA, Europe), SHA-1 2A3E982E542A849F95B4497025CA5B04DB2ABE8C (Game Boy files
have no extra header). Our own emulator uses the same core family as BizHawk,
so the two are not independent. In our emulator the ending also comes with the
work memory all 00, all FF and three random patterns at power-on, and with 1, 2
or 3 empty frames in front. **The same inputs reach the ending in Mesen 2.1.1,
too,** frame by frame, with the memory all 00, all FF and random at power-on,
and with all inputs moved by up to 3 frames in either direction. The ending
also comes when the presses are given for each reading of the buttons. **With
one byte of the program changed** (`13` to `11`, `12` or `14`, by the length of
the press), or with Left missing in that press or Right in the last one, there
is no ending. Not tested on a console.

**Credits:** Stages past 80 are not new: cheat lists for this game, and one for
the related Bugs Bunny Collection, name glitched stages. We haven't found code
execution in this game elsewhere, after three web searches. We read the search
results only, not the pages with the lists.

**Video:** [Bugs Bunny Crazy Castle (Game Boy): Four Button Presses Are a Program
(ACE)](https://youtu.be/5RoA7FuO2Ao)
