# Formula 1 Sensation - the name #win, champion's ending in 0:17.94 (897 frames, PAL)

Tool-assisted runs made by AI agents (Claude) under human direction.

| Run | Time | Frames | Movie file |
|---|---|---|---|
| Name `#win`: the champion's ending | 0:17.94 | 897 | [f-1-sensation-name-win.bk2](f-1-sensation-name-win.bk2) |
| Name `#end`: the ending for a driver who is not champion | 0:17.70 | 885 | [f-1-sensation-name-end.bk2](f-1-sensation-name-end.bk2) |

**This is not a played game.** The game has a cheat code of its own: two names
that only show its endings.

**Category: cheat code, not ACE.** Power-on to the last input before the
ending, with a name typed on the password screen. No race is driven. The game
is unmodified: no Game Genie, no memory edits. Controller 1 only. No opposite
directions, no Reset and no sub-frame input. TASVideos does not accept this
category for publication.

**How:** The agents disassembled the ROM with R.O.B., an annotated 6502
disassembler ([github.com/sadovsky/rob](https://github.com/sadovsky/rob)), and
found the list of names in the code. Programs they wrote then built the inputs.
No inputs were played or entered by a person.

## How the run works

1. **The password screen.** CONTINUE on the title screen, then PASSWORD. The
   game asks for an entry name before the password.
2. **The name `#win`,** in small letters. The `#` is in the last row of the
   letter screen, `w`, `i` and `n` are in the third and fourth.
3. **END.** Start moves the cursor to END, and A takes it, on frame 897. The
   game compares the name with a list in its code (bank 5, $B47B). `#win` is on
   it, so the game does not ask for the password and starts the ending.
4. **The ending:** the champion's picture, the 16 races without a result, the
   staff roll and a last picture, which stays.

With `#end` the game takes the same path, but as a driver who is not champion.
The control is `win` without the `#`: the game waits for the password, as usual.
The list holds more names. We have not tried them.

**Can you do it yourself?** Yes, with a normal controller. No exact timing is
needed: typed slowly by a program, with one press at a time, it also worked. If
you hold a direction, the cursor moves on, so watch it.

**Timing:** power-on to the last input, counting from 1, at 50.007 frames a
second. The ending runs without input. The runs are not optimized.

**Compared to:** we found no movie of this game on TASVideos. speedrun.com lists
it as [Formula 1 Sensation](https://www.speedrun.com/formula_1_sensation), only
with the category "Win the Grand Prix". That is another goal, so the times are
not a comparison.

**Verify it:** BizHawk 2.11.1, its own movie player, NesHawk core (the movie
header selects it; quickerNES is the default), power-on start. The header also
selects PAL. ROM: Formula 1 Sensation (Europe), also listed as F-1 Sensation,
SHA-1 3251A05EDC09C57CF15F38CB568408A559871405 without the 16-byte header,
B341E3F24663F2C21BCA91F04493A19BB54B2553 with it. No other emulator was tried,
and the Japanese version was not tested. Not tested on a console.

**Credits:** the names were put there by the people who made the game. We
haven't found `#win` and `#end` elsewhere (two web searches and YouTube). That is
no proof that they are unknown: other names for this game have been published,
and we could not read every list, for example those of GameFAQs and GameSpot.
