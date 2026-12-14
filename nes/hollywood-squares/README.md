# Hollywood Squares – baseline (one player vs. the computer, win the car) in 0:50.70 (3,047 frames)

A tool-assisted speedrun made by AI agents (Claude) under human direction.

**How:** The agents disassembled the ROM with R.O.B., an annotated 6502
disassembler ([github.com/sadovsky/rob](https://github.com/sadovsky/rob)), and
read the game's code to understand the random number routine and when the computer opponent draws from it, so its picks and answers can be steered. They then wrote their own
search programs to find the inputs. No inputs were played or entered by a
person.

## How the run works

**The route is fixed by the rules.** The match is three games of
tic-tac-toe, and the money ($500, $500, $1000) decides it, so player 1 must
win game 3 and one of games 1-2. A square goes to a player on a right call
on their own turn, or to the opponent on a wrong call. But a wrong call
never completes the opponent's line ("You can't win by default!"), so a
game is won only on the winner's own turn, after three questions at least.
Game 2 is started by the computer: winning it would take four questions,
losing it takes three. So the run wins game 1 in three (X 0, the computer
wrong on the centre so X gets it, X 8), loses game 2 in three (the computer
right on 0, our wrong call giving O square 1, the computer right on 2), and
wins game 3 like game 1. Nine questions is the minimum.

**What can't be shortened.** Each question screen takes 240 frames whatever
the question: input is ignored while a timer at `$88/$89` runs down, and
every face blink adds a frame. Every other wait screen ("has selected", the
zinger, "Thinks...", the result, "game N") takes A or B at once. Pressing A
and B on alternate frames gives a fresh press every frame, which is why the
input alternates them.

**Our calls need no luck.** The celebrity's bluff bit (`CelebTruth $42`, 1 =
the truth) is drawn when the zinger is skipped, before the Agree/Disagree
menu appears. So the run always knows the right answer: Agree is under the
cursor, and Disagree costs one Right press.

**The computer's moves are steered by timing.** The computer picks its
square (centre 3 times in 4, else the first free corner) on the press that
ends "has selected", and makes its call on the press that ends "Thinks..."
(wrong when `Random & 15 >= 8`). The random generator (`Rng_State
$38-$3A`) is never seeded and is called only on events: face blinks
(`BlinkTimer $84`, every 16-80 frames), the hopping highlight on the
computer's board (about every 10 frames) and the picks. So each computer
turn has three knobs: the wait on "has selected" (which also picks the
square), the wait on the question once its gate opens, and the press frame
on "Thinks...". The agents rebuilt the generator in Python, checked it
against the emulator, and ran a beam search over those knobs for the three
computer turns of games 2 and 3.

**The car.** On the car round, A on the key screen draws the right car
(`$8D`, `Random & 7` until it is below 5). The car screen then compares it
with the *car* cursor, which starts on car 1. So the key picked doesn't
matter, only the random state when A is pressed. The published run waits
about 220 frames on "goes for the Car" for the draws to line up. The beam
search here chose game 2 and 3 waits so that the very first frame on that
screen already draws car 1, and the key-screen A comes at frame 3,047. Time
stops there, as in the published run. The video plays on to A on car 1,
the key turned, and "You have won the Car !!" ($47,260).

**Why it is tied to one core.** Because the generator is never seeded,
power-on RAM decides the first draws. And because blinks and the flicker
count frames, one lag frame of difference moves which press sees which
random number. The published movie (NesHawk) desyncs on the cores here;
this one is made for BizHawk's QuickNes core, which was checked to match
the libretro core used for the search, byte for byte in RAM.

**Timing:** power-on to the key press that decides the car, the same end point as the publication. hollywood-squares-full.bk2 (3,280 frames) goes on to turn the key: "You have won the Car !!".

**Compared to:** [TASVideos publication 4915M](https://tasvideos.org/4915M), 0:54.49 (3,275 frames): 228 frames faster.

**Verify it:** BizHawk 2.11.1 (checked), QuickNes core, default settings,
power-on start · ROM: Hollywood Squares (USA), SHA-1 6E4DF921A752FCBB7F3C44064E94BEF6F945E05E (as BizHawk shows it) ·
Movie file: [hollywood-squares.bk2](hollywood-squares.bk2) · [hollywood-squares-full.bk2](hollywood-squares-full.bk2)

This ROM (SHA-1 above) differs from the one the publication used.
