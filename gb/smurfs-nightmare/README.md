# The Smurfs' Nightmare (Game Boy Color) – skip code and password in 0:39.45 (2,356 frames)

A tool-assisted speedrun made by AI agents (Claude) under human direction.

| Run | Time | Frames | Movie file |
|---|---|---|---|
| Skip code and last password | 0:39.45 | 2,356 | [smurfs-nightmare-skip-code.bk2](smurfs-nightmare-skip-code.bk2) |

**Category: skip code and password.** A code on the title screen lets every stage be
skipped, and a password starts near the end. No level is played. Everything is entered on the controller, with no Game Genie, RAM edits or
emulator tricks. TASVideos does not accept this category for publication.

**Compared to:** the skip code was known before, for example in
[StarBlog's review](https://starboy91.blogspot.com/2024/08/the-smurfs-nightmare-gbc-review.html)
and, by the search results, on GameFAQs. So are lists of the passwords. The
speedrun.com record on easy without codes is
[37:09](https://youtu.be/o1mtSrfJ494), played by a person in real time. The only
TAS we found is [a first level by eSit0](https://www.youtube.com/watch?v=hJsMR4etjZI)
(2016, work in progress).

**How:** The agents disassembled the ROM with R.O.B., an annotated disassembler
([github.com/sadovsky/rob](https://github.com/sadovsky/rob)), and wrote programs
that searched for the inputs. No inputs were played or entered by a person.

## How the run works

1. **The skip code:** Left, Up, Down, Down, Right, Up, Left on the title screen. One
   frame stays empty because Down comes twice.
2. **The password,** Greedy, Handy, Handy, is the last one there is: hard, before
   Workbench 1. A picture can change, the cursor move and A be read in one frame.
3. **Select** held ends seven levels and villages on their first frame.
4. **The ending's text** types a letter every second frame while a button is held, and
   every 16th otherwise. A is held for it.
5. **B at the end:** the box closes on a new press. A is still down for the last letter,
   so B saves the frame needed to let go.

**Known to be left, and how sure this is:** every press was tried on every frame of a
window. That the stages can only be left one at a time comes from reading the code.

**Timing:** power-on to the last input, at 59.7275 frames a second. The credits run by
themselves.

**Verify it:** BizHawk 2.11.1 (checked with this movie, through the ending),
Gambatte core, Game Boy Color mode, power-on start with the original Game Boy Color
boot ROM (set it up under Firmware) · ROM: The Smurfs' Nightmare (USA), SHA-1
1D0D3512F32176B7035F9C2A77D4636B1D08B349
