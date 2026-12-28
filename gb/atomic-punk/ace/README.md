# Atomic Punk (Game Boy) - bombs and walking write a program, a shop's help box runs it, ending in 0:30.52 (1,823 frames)

Tool-assisted run made by AI agents (Claude) under human direction.

| Run | Time | Frames | Movie file |
|---|---|---|---|
| ACE, main run | 0:30.52 | 1,823 | [atomic-punk-ace-1823.bk2](atomic-punk-ace-1823.bk2) |
| Same presses, Bomber Boy (Japan) | 0:30.52 | 1,823 | [bomber-boy-ace-1823.bk2](bomber-boy-ace-1823.bk2) |
| Same presses, Dynablaster (Europe) | 0:30.52 | 1,823 | [dynablaster-ace-1823.bk2](dynablaster-ace-1823.bk2) |
| ACE, earlier version | 1:43.03 | 6,154 | [atomic-punk-ace-6160.bk2](atomic-punk-ace-6160.bk2) |

**Category: ACE (arbitrary code execution), no password.** Power-on to the last
input before the game's own ending. It starts from a clean cartridge, and the
game is unmodified: no Game Genie, no memory edits. Only the normal buttons, no
opposite directions. Both runs use the game's own soft reset (A+B+Start+Select)
once, not the power switch.

**This is not the fast way to the ending.** An ending password for this game is
already known, and with it our own [password run](../password/) takes 1,044
frames. This run shows that the ending can be reached without a password, by
playing.

**How:** A program of ours plays games with random buttons and reports when the
processor runs something that is not code. It found the wrong jump in the shop.
The agents then read the code of the game, and programs they wrote searched for
a list of moves that makes a useful program, and for the buttons to play it. No
inputs were played or entered by a person.

## How the run works

1. **A list of positions.** When something on the screen changes in Game B, the
   game writes it into a list in memory: where on the screen, and which picture
   part. The list has 256 entries and then starts again from the front. The
   half of each position that matters here is one number, and it is always
   even.
2. **Bombs and walking are the typewriter.** A ticking bomb adds its own
   position again and again. Its explosion adds the squares around it. When the
   view moves, a whole row or column of positions is added. In stage 1 the
   player first walks a way that adds exactly 32 entries. That is the length of
   list in front of the place where step 4 will jump to. The next 113 entries
   are the program. Three bombs and the walks between them write it.
3. **Soft reset,** in the middle of the stage, on frame 1,499. It brings back
   the title, but it leaves the list in memory. The run now starts Game A and
   goes to the Panel Shop.
4. **The wrong jump.** For one frame the shop is already open, but no item is
   chosen yet: the number of the choice is 0. Start on exactly that frame
   (1,819) opens the help box. When B closes it, the game takes choice 0 minus
   1 and looks it up in a table without a check. It reads 254 bytes too far and
   jumps to $F420. That is the same memory as $D420, in the middle of our list.
5. **The program.** The processor runs the positions as commands. They switch
   to ROM bank 3 and jump to $4000 there. That is the game's own ending: the
   staff roll and THE END.

## The program

113 bytes, in hexadecimal. It starts at $D420.

| Bytes | Made by | What they do |
|---|---|---|
| `82 84 86` ... `98` | the view moves down, a row is drawn | only arithmetic; the first byte, 82, is used below |
| `4C`, nine times, then `4A 4E` and `4C 4A 4E`, seven times | the first bomb ticks and explodes | all three load C; the last one, `4E`, reads that 82 back into it |
| `8A`, four times | the second bomb ticks | adds D to the number in A |
| `02 04 06 08 0A 0C 0E 10 12` ... `18` | the view moves up, a row is drawn | `06 08` and `0A` read the number CB from ROM address 0882, and `12` writes it to 2D20: that selects ROM bank 3 |
| `8A`, four times, then `8A 4A CA`, eight times | the second bomb ticks and explodes | adds to A again; `CA` jumps only if the result was zero, and here it is not |
| `8A`, four times | the third bomb ticks | adds to A again |
| `42 44` ... `58` | the view moves down, a row is drawn | copies between registers, A stays; D becomes 82 |
| `8A`, four times, then `8A 4A` | the third bomb ticks, its explosion starts | with the last `8A` the sum in A comes out as 0 |
| `CA 00 40` | explosion (`CA`), then the view moves left and a column is drawn (`00 40`) | "if the result was zero, jump to $4000": the ending |

**Timing:** power-on, with the logo of the boot ROM, to the last input,
counting from 1, at 59.7275 frames a second. The last input is B, which closes
the help box. The ending plays on without input. **Not proven to be the
shortest:** on paper there is a program of 94 bytes with only two bombs, but in
every try so far a balloon, one of the enemies, got in the way.

**Compared to:** TASVideos has no publication or submission for this game.
[speedrun.com](https://www.speedrun.com/atomic_punk) has one category, Any%,
for playing Game A to its end. That is another goal.

**Verify it:** BizHawk 2.11.1, its own movie player, Gambatte core, power-on
start with the original Game Boy boot ROM (set it up under Firmware; it is not
in this repository) · ROM: Atomic Punk (USA), SHA-1
4B364B4C12B83AB7ADBEC074FAC951E2EB63DEA8 (Game Boy files have no extra header).
The movie file stops at the last press, and BizHawk may pause there: unpause it
to see the ending. With BizHawk's SameBoy core the same presses lead to the
same last picture.

**Checks of the main run, USA version, in our own copy of the Gambatte core:**
With Start one frame earlier or later there is no wrong jump. With the last
byte of the program changed from 40 to 42 in memory, the jump comes, but no
ending; so it is our program that brings the ending. With the memory at
power-on all 00, all FF or random, the ending comes. It also comes with one or
two empty frames in front.

**Other versions:** the main run also works in the Japanese version, Bomber Boy
(SHA-1 A9BADDFB693F20057B17C084422D7BFAC590F2BA), and in the European version,
Dynablaster (SHA-1 3C284831353BE165E20B56F3728B0421EAEA274A), with exactly the
same presses. The movie files differ only in the header. BizHawk's movie player
(Gambatte core) reaches THE END from power-on in both; the picture there says
1990, not 1991. The SameBoy core, the checks above and the earlier version were
not tried with these two.

Not tested on a real Game Boy.

**The earlier version** (6,154 frames to the last input; the file has six more,
empty frames) uses the same jump and nearly the same program. It first bombs
the six balloons of stage 1, so that they cannot catch the player, and then
walks up and down until the list has gone around and stands at the right entry
again. Its first bomb lies on another square and gives `8E 4E CE`, four times.
It was played in the same two BizHawk cores. In our own copy of the core it
does not reach the ending with one or two empty frames in front, because the
game then plays differently.

**Credits:** The ending password is listed on
[GameFAQs](https://gamefaqs.gamespot.com/gameboy/196668-atomic-punk/cheats) and
in [Almar's
Guides](https://almarsguides.com/retro/walkthroughs/gameboy/games/atomicpunk/);
our agents had also worked it out from the code of the game before they found
it listed. We haven't found this jump or code execution in this game elsewhere,
after three web searches in English and Japanese, a look at TASVideos and at
the category rules on speedrun.com, which name no glitch. We did not read
forums, YouTube comments or Discord.

**Video:** [Atomic Punk (Game Boy) ACE TAS: The Bombs Write the
Program](https://youtu.be/iJdVumP40ZY)
