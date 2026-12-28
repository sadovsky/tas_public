# Goal! Two - three directions at once, ending in 0:16.44 (988 frames)

Tool-assisted run made by AI agents (Claude) under human direction.

| Run | Time | Frames | Movie file |
|---|---|---|---|
| ACE, NesHawk only | 0:16.44 | 988 | [goal-two-ace.bk2](goal-two-ace.bk2) |

**Category: ACE (arbitrary code execution), no password.** Power-on to the last
input before the game's own ending. An ordinary match is started, and it is not
finished. No cup is played. The game is unmodified: no Game Genie, no memory
edits. Controller 1 only. **It holds opposite directions: Up+Left+Right, with
B, on the last frame, 988.** A normal, intact controller cannot do that. No
Reset and no sub-frame input. **It works in BizHawk's NesHawk core only,** see
below.

**How:** A script that the agents wrote went over the listings of the games,
made with R.O.B., an annotated 6502 disassembler
([github.com/sadovsky/rob](https://github.com/sadovsky/rob)). It tries all 16
direction values after every read of the buttons and lists the jumps that only
impossible directions send outside the code of the game. That named the table
in this game. The agents then read the code, and their search programs found
the kick, the steering and the last press. No inputs were played or entered by
a person.

## How the run works

1. **The option.** In the options menu, CONTROL is changed from its first
   setting to the second, where Up on the pad is Up on the field. The first
   setting turns the directions first, and that hides the bug.
2. **The match.** 1 player against the computer, Italy against England. Italy
   makes a long kick.
3. **The steering.** While the ball rises, a direction with A or B steers it.
   Every frame of that takes 1 off a timer, which starts at 50. The run steers
   from frame 950 to 987, until the timer is 19.
4. **Three directions.** On frame 988, the last one, Up, Left and Right are
   held with B. The game has a table with 11 entries for the directions and
   does not check the number. Three directions read past its end and give
   $2060: the registers of the picture chip.
5. **The registers as code.** The processor runs what those registers answer.
   Then the answer is $40, a return, and it lands in the memory of the sound
   driver.
6. **The sound driver as code.** The processor runs its numbers, too. One of
   them is a counter for the length of a note. On the right frame it is $48, an
   instruction that puts a number on the stack, and the next return uses it as
   an address. It goes to a piece of the game that shows a screen.
7. **The screen.** The number of the screen is the steering timer. 19 is the
   ending.

**What is ours in it?** No bytes of our own run as code, and the buttons don't
either. The processor runs the answers of the registers and the memory of the
sound driver. We choose the moment, and the steering timer picks the screen.

**Timing:** power-on to the last input, counting from 1. The ending follows
without input: "ITALY CONGRATULATIONS! YOU ARE NOW THE WORLD CHAMPIONS!", then
the cup stays on the screen. We do not claim that this is the shortest.

**Compared to:** TASVideos has no run of this game. **The ending is the same as
after a won cup:** we let the game go through a Super Cup, 7 matches, and it
chose this ending by itself, with the same text, pictures and flag. The
confetti is a little different. That was not a fully played win: to save time
we set the clock and one goal in every match in memory. Without ACE, we
estimate about 15 to 16 minutes for the whole cup, with the shortest halves of
1 minute, and about two and a half minutes for only the final, with a password.
Neither was played.

**Verify it:** BizHawk 2.11.1, its own movie player, NesHawk core (the movie
header selects it; quickerNES is the default), power-on start · ROM: Goal! Two
(USA), SHA-1 2043F789A7B75E72DE91847C4818256733D4B406 without the 16-byte
header, 1979E2D553EE4A9874EED566B51CDC8F883760F4 with it. **The run depends on
what NesHawk answers when the registers of the picture chip run as code, and on
its exact timing.** In Mesen 2.1.1 there is no ending in 30 of 30 tries, with
0, 1 and 2 empty frames in front and different memory at power-on. With 2 empty
frames the match starts on time there, but the last press does nothing that we
can see, and the match goes on. In FCEUmm and Mesen 0.9.9 there is no ending,
either, in 6 tries each. In many of those the menu presses miss already. With
the last press left out or one frame late, with only Up, with the option not
changed, or with the whole run one frame later, there is no ending. Not tested
on a console, and we do not expect it to work there with these buttons.

**Credits:** We haven't found this elsewhere, after two web searches.

**Video:** [Goal! Two (NES) ACE TAS: One Kick, World Champions in 16 Seconds,
No Password](https://youtu.be/U_DBftYPsP4)
