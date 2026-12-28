# Captain Tsubasa Vol. II: Super Striker (Famicom) - the levels of the players are a program, last input at 0:12.28 (738 frames)

Tool-assisted run made by AI agents (Claude) under human direction.

| Run | Time | Frames | Movie file |
|---|---|---|---|
| Password + ACE | 0:12.28 | 738 | [captain-tsubasa-2-ace.bk2](captain-tsubasa-2-ace.bk2) |
| Other password, clean credits, exact timing only | 0:14.24 | 856 | [captain-tsubasa-2-ace-clean-credits.bk2](captain-tsubasa-2-ace-clean-credits.bk2) |

**Category: password + ACE (arbitrary code execution).** Power-on to the
champion ending with one typed password. **The time stops at the last input,
frame 738 (0:12.28). Our code runs later, at frame 2,320 (0:38.60), and the
ending starts then.** No match is played. The game is unmodified: no Game
Genie, no memory edits. Controller 1 only. No opposite directions, no Reset and
no sub-frame input. **No exact timing is needed, so a person should be able to
type it, too.**

## Type this yourself

```
あくそふぶ ねたはのら
らゆずてな こせせ
```

1. Switch on. Press Start before the title story begins, about 5 seconds after
   power-on. If the story has started, switch off and begin again.
2. Choose CONTINUE and type the password. Press Start.
3. Skip the story with Start until the HALF TIME screen with the woman asks
   「どうする? ("What will you do?").
4. Press Down three times. The ball is then on the **empty line** under しあいさいかい
   ("resume the match"). Press A there. The three lines above it do not work:
   in one try of each in Mesen, no ending came.
5. Touch nothing. The text box fills with garbage. About 26 seconds later the
   ending starts.

We have not tested this on a real Famicom, and no person has typed it yet. If
you try it, please tell us what happens, also if it does not work: open an
issue in this repository.

In the main run a corner of the text box stays on the screen in the credits.
The second movie uses another password, わじぺこあ やいずぷや やぬけげて おぽぴ, and its credits
are clean. But it needs exact timing, so it is not for typing by hand.

**How:** A script of ours listed the places where a value from a password
decides where a game goes on. Reading this one in the listing of the ROM, made
with R.O.B., an annotated 6502 disassembler
([github.com/sadovsky/rob](https://github.com/sadovsky/rob)), led to the
missing checks. Programs that the agents wrote then worked out the password and
the inputs. No inputs were played or entered by a person.

## How the run works

1. **The password** holds the levels of ten players and the number of the
   match. The game checks only a sum. The real matches are 0 to 33, and this
   password says 46.
2. **The wrong story.** The game looks for the story of match 46 behind the end
   of its list and gets the address $1402. That is memory, so the game reads
   its own variables as a story.
3. **The energy.** There it finds the energy of the players. It comes from
   their levels, so we can choose it. The bytes `FE ED 0D` mean: go on reading
   at $0DED, which is the same memory as $05ED.
4. **The levels.** The story goes on into the levels: `EE F4 9D F8 7C 44 20 4C
   63 82`. EE clears the text box. F4 9D asks for special command number 9D.
   There are only 8, and the game does not check. It jumps to $0632, a little
   before the levels.
5. **The levels as code.** The processor slides into the levels and runs them.
   The first ones do nothing that matters. The last three, `4C 63 82`, are JMP
   $8263, the game's own way to the ending.

**Timing:** power-on to the last input, counting from 1. After the last input
the game reads its memory as a story for about 26 seconds. Then our code runs.
The ending goes on by itself to the TECMO logo. A shorter input is possible.

**Compared to:** TASVideos has no run of this game. We have not timed an
ordinary win. **After a real win a long story scene comes before the ending.
Our run skips it** and starts at the pictures of the cast. We saw that scene in
our own emulator core with a win that we forced, not by playing the match.

**Verify it:** BizHawk 2.11.1, its own movie player, NesHawk core (the movie
header selects it; quickerNES is the default), power-on start · ROM: Captain
Tsubasa Vol. II - Super Striker (Japan), SHA-1
AD2EC724D6E2DC8E396995431DD2E10995222ED8 without the 16-byte header,
49BB04A2165F80D1EB936B259E68CB9CF2B57143 with it. Mesen 2.1.1 plays the main
run with the memory all 00, all FF and random at power-on, each with 0, 1 and 2
empty frames in front: the ending starts in all nine. The run with clean
credits works there without empty frames, and fails with 1 or 2. **Typed by
hand: 120 simulated players in our own emulator core,** with random speeds,
detours and corrected letters, and all 120 got the ending. No person has tried
it. With match 33, 45 or 47, or with one of the level bytes changed, there is
no ending. Not tested on a console.

**Credits:** [CaH4e3's password
page](https://cah4e3.shedevr.org.ru/cheatsbase_passg.php) (thanks to
Gennadiy_Master) already says that the password allows 64 rounds, and that
rounds above 34 glitch or hang the game.
[gcgx.games](https://gcgx.games/captain-tsubasa2/score_memo.html) lists
passwords for the last match with all players at level 64. They do not start
the ending: that match still has to be won. We haven't found a password that
runs code or goes straight to the ending elsewhere, after two web searches.

**Video:** [Captain Tsubasa II (Famicom): The Players' Levels Are a Program That
Starts the Ending (ACE)](https://youtu.be/8cJ2OHwSlo0)
