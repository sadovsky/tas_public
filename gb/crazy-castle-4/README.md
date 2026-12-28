# Bugs Bunny in Crazy Castle 4 (Game Boy Color) - a code that starts at the ending, 0:34.36 (2,052 frames)

Tool-assisted run made by AI agents (Claude) under human direction.

| Run | Time | Frames | Movie file |
|---|---|---|---|
| Password, straight to the ending | 0:34.36 | 2,052 | [crazy-castle-4-password.bk2](crazy-castle-4-password.bk2) |

**Category: password, no ACE.** Power-on to the last page of the ending with
one typed code. No stage is played, and no typed byte runs as code. The game is
unmodified: no cheat codes, no memory edits. No opposite directions, no Reset
and no sub-frame input.

## Type this yourself

1. At the title press Down to choose PASSWORD, then A.
2. Type this code. ● is the filled oval in the fourth row of the letter screen,
   right of the question mark.

   ```
   KC●●VS
   ```

3. The game goes on by itself after the sixth letter. You do not need END.
4. The ending story starts. Press A once for each new page, nine times in all,
   until "But his journey is done!!".

**No exact timing is needed.** We typed it slowly with a program, with random
pauses. All 6 tries in our own Gambatte reached the last page, 1:43 to 1:59
after power-on, and so did all 3 tries in Mesen 2.1.1. No person has tried it
yet, and it is not tested on a real Game Boy Color.

**How:** The agents disassembled the ROM and read how the game decodes a code.
Programs they wrote then built the codes and the inputs. No inputs were played
or entered by a person.

## How the run works

1. **What a code holds.** The six letters hold the number of the stage, the
   lives, one more number below 100, and a sum. We did not find out what the
   other number is.
2. **The check.** The game accepts every stage number below $47. But the last
   stage, 13-1, is number $45. So the check lets one number too many through:
   $46.
3. **Number $46 is the ending.** It is what comes after the last stage. The
   game starts there and shows its own ending story.
4. **Many codes do this.** The lives and the other number are free, so there
   are 1,000 of them. We timed six, and KC●●VS was one of the two fastest to
   type.

**Timing:** power-on, with the logo of the boot ROM, to the last input,
counting from 1, at 59.7275 frames a second. The last input is the press that
turns to the last page. The last page then stays. We have not shown that the
typing or the story cannot be faster.

**Compared to:** [publication 6629M](https://tasvideos.org/6629M) by
Winslinator (2:47:59.92) plays the whole game. That is another goal, so the two
times are not a comparison.

**Verify it:** BizHawk 2.11.1, its own movie player, Gambatte core, Game Boy
Color mode, power-on start with the original Game Boy Color boot ROM (set it up
under Firmware; it is not in this repository) · ROM: Bugs Bunny in Crazy Castle
4 (USA), SHA-1 A22B9765E901B2A23A48C44B0B829AB73B9C1A82 (Game Boy files have no
extra header). The presses in the movie are two frames long and exact: with 2
or 4 empty frames in front it still works, with 1 or 3 it does not. **The movie
file does not play in Mesen 2.1.1:** it gets stuck on the letter screen. The
code typed slowly works there, with the memory all 00, all FF and random at
power-on. **The code `9M●●VT` is the same with stage number $45 instead of
$46.** Typed in our Gambatte, it starts stage 13-1, so it is the number that
brings the ending. Not tested on a console.

**Credits:** Published password lists go up to the last stage, 13-1. We haven't
found a code that starts at the ending elsewhere, after two web searches. We
read the search results only, not the pages with the lists.

**Video:** [Bugs Bunny in Crazy Castle 4 (Game Boy Color): Type This Code and
You Are at the Ending](https://youtu.be/AP3jANkDae4)
