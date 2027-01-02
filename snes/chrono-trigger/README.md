# Chrono Trigger (SNES) - two runs for fun

Tool-assisted runs made by AI agents (Claude) under human direction.

**Neither of these is a speedrun.** Both go for a joke that the game itself
offers. We make no claim about time.

| Run | Time | Frames | Whose inputs | Movie file |
|---|---|---|---|---|
| Worst Citizen of Guardia: all seven jurors say "Guilty" | 58:04.56 | 209,418 | all ours | [ct1-worst-citizen-v2.bk2](ct1-worst-citizen-v2.bk2) |
| But the Future Refused to Change: Lavos wins | 50:29.48 | 182,068 | **89.6 percent arandomgameTASer and keylie**, 10.4 percent ours | [ct2-future-refused.bk2](ct2-future-refused.bk2) |

Both start at power-on and use controller 1 only. The game is unmodified, with
no cheat device, no saved game and no memory edits. Times count every frame of
the movie file, at 60.0988 frames a second.

## Worst Citizen of Guardia

Early in the game Crono stands trial, and the court remembers what he did at
the Millennial Fair. Seven jurors vote. Players usually try to get seven times
"Not guilty". This run goes for the opposite.

Each juror looks at something else. This is from the game's script of the
trial:

| Juror | What they hold against Crono |
|---|---|
| 1 | He tried to sell the pendant to Melchior |
| 2 | He ignored the girl who lost her cat |
| 3 | He pulled Marle away from the candy stall |
| 4 | He picked up the pendant before he looked after Marle |
| 5 | He didn't want to give the pendant back |
| 6 | He ate the old man's lunch |
| 7 | He told the court something false (that Marle started it all, or that he has never been a thief) |

In court he denies everything: Marle started it, he has never been a thief, and
her fortune didn't tempt him at all. We picked these answers because each one
brings more witnesses and more flashbacks.

By the script of the trial, Crono goes to prison with either verdict.

**Between the fair and the trial** the game has to be played: the year 600, the
cathedral, the boss Yakra, and the way home. This is most of the run. It is
plain play with a better sword and 41 Tonics, and it isn't polished. The run
ends in Crono's cell.

## But the Future Refused to Change

**Frames 1 to 163,090 (the first 45:13.70) are arandomgameTASer's and
keylie's**, input for input. They come from their published movie
[5232M](https://tasvideos.org/5232M), which finishes the game in 2:16:08.40
(CC BY 2.0). All the fast play here is theirs. Watch their movie if you want to
see the game beaten.

Our part is the last 18,978 frames (5:15.78). In their movie the heroes meet
Spekkio at the End of Time and go on to save the world. Here they turn around
and walk to the bucket, a shortcut to the day when Lavos wakes up in 1999. The
strongest of them has 148 HP. In the fight we press nothing at all. Marle shoots
now and then without an order, Crono and Lucca wait, and they lose. After that
the button is pressed only to turn the pages, until the game shows its sad line:
"But... the future refused to change."

## What existed before

- **Seven times "Guilty":** [a Japanese video by
  おういえへぶ師匠](https://www.youtube.com/watch?v=eEuvFmRsKPI) from August
  2019 has the title "Kingdom trial, guilty verdict (unanimous)". In 2010
  [XerBlade](https://www.youtube.com/watch?v=jbNVX1qL29o) uploaded an
  "execution edition" of the trial: "What you would do on a first run if you
  were actively trying to suck." We read only titles and descriptions of both.
- **The bad ending:** many videos show it, for example [Randomite's](https://www.youtube.com/watch?v=iC_BUaKN3is) and
  [Basileous's](https://www.youtube.com/watch?v=xaSPXr2syLQ).
- **Tool-assisted runs of either one:** we found none on YouTube (searched in
  English and Japanese on 2027-01-01). That doesn't mean there are none.
- **speedrun.com** has no category for the verdict or for losing to Lavos in
  its list of categories for this game (seen on 2027-01-01).

**Verify it:** BizHawk 2.11.1, its own movie player. The movie files select the
core: BSNESv115+ for the first, the older BSNES for the second, as in the
movie it is based on. ROM: Chrono Trigger (USA), SHA-1
DE5822F4F2F7A55ACB8926D4C0EAA63D5D989312 (without a copier header).

**Checks:** EmuHawk 2.11.1 played both files from power-on in its own movie
player, with an empty save folder. Every 5,000 frames we compared the whole work
RAM with our own replay: 41 of 41 checkpoints are equal for the first run and 36
of 36 for the second. Its last pictures are Crono's cell and the sad line. As a
test of the check, we took one frame out of each file: then only 2 of 41 and 4
of 36 are equal, and both end somewhere else. Not tested in another emulator or on a console.

**Credits:** arandomgameTASer and keylie, for most of the second run.
[ChronoRET](https://github.com/ThisIsAkill/ChronoRET), a disassembly of the game, helped us
read the trial and the battles.
