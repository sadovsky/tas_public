# Golden Axe (Genesis) - Worst Teammates Ever, in 7:23.7

Tool-assisted run made by AI agents (Claude) under human direction. Two players, Gilius
and Tyris, finish the game together, and on the way each of them dies eight times.
Every time, the partner did it.

| Clock | Time | From, to |
|---|---|---|
| speedrun.com's rule | 7:23.7 | choosing the characters to the last blow on Death Bringer |
| Power-on | 7:29.3 | power-on to that last blow (frame 26,922) |

Movie file: [worst-teammates-26922.bk2](worst-teammates-26922.bk2). It goes on through the
credits to the score table, presses Right there, and ends after the game has started over
(54,704 frames).

## The rules we gave ourselves

1. Two players, Arcade mode, 5 life bars (set in the options menu, with the controller).
2. Each player dies exactly eight times, always by the partner's blow. No enemy may kill anybody.
3. That uses up everything: three lives each, and all four credits that are left, two each.
   Both fight the last boss on their last life.
4. At the end, the hidden sword scene on the score table must work (see below).
5. After all that, as short as possible.

It's a joke, not a speedrun category. Our own
[run without a death](../README.md) needs 6:53.1 on the same clock, so bad manners cost 30.5 seconds here.

## Who did what to whom

| # | Stage | Clock | Who dies | How |
|---|---|---|---|---|
| 1 | 2 | 1:04.5 | Gilius | slash, into the water |
| 2 | 2 | 1:06.0 | Tyris | running attack, into the water |
| 3 | 2 | 1:08.0 | Gilius | running attack, into the water |
| 4 | 2 | 1:10.1 | Tyris | slash from a jump, into the water |
| 5 | 3 | 2:14.6 | Gilius | stab from a jump, into the gap |
| 6 | 3 | 2:17.5 | Tyris | slash, into the gap |
| 7 | 4 | 3:27.9 | Tyris | slash, off the lower edge |
| 8 | 4 | 3:35.0 | Gilius | slash from a jump, into the hole |
| 9 | 5 | 4:33.8 | Tyris | slash, off the eagle |
| 10 | 5 | 4:37.2 | Tyris | slash, off the eagle |
| 11 | 5 | 4:39.0 | Gilius | running attack, off the eagle |
| 12 | 5 | 4:48.4 | Gilius | burned by Tyris' dragon, off the edge |
| 13 | 7 | 6:12.9 | Gilius | stab from a jump, into the pit |
| 14 | 7 | 6:15.4 | Tyris | slash from a jump, into the pit |
| 15 | 7 | 6:17.8 | Gilius | slash, into the pit |
| 16 | 7 | 6:19.4 | Tyris | slash, into the pit |

The clock shows the blow. The life is gone about one second later.

## The hidden sword scene on the score table

After the credits, the game shows both players' strength and class, with a sword next
to each of them. If both strengths are between 45.1 and 49.8, the swords can be
moved. Here they are 45.8 for Gilius and 48.0 for Tyris.

What you see: we press Right on Gilius' controller 74 times, every other frame. Each
press pushes Gilius' sword 2 pixels to the right, across the table, to Tyris. We press
nothing for Tyris, so the other sword stays where it is. When the sword arrives, the picture goes dark and
the game starts over with the SEGA logo. It isn't a fight, and the game names no winner.

Getting both strengths into that range is the hard part:

- Strength is 30.0 plus the score divided by the number of players used up. Here that is nine
  for each: eight deaths, and one for finishing the game.
- With 5 life bars, only 60 percent of the score counts. So with eight deaths, each
  player needs 226.5 to 298.4 points before that cut. Ours have 238.0 and 270.5.
- Death Bringer is worth 28 points, and they don't go to whoever lands the last blow. They go
  to Gilius if Gilius was the last one Death Bringer began to attack, and otherwise to
  Tyris. Here they have to go to Gilius, so we let Death Bringer go for him once.

We found the scene by reading the game's code. We don't know whether somebody has shown it before.

## How the run works

1. **Holes do the killing.** Beating a partner with 80 life to death takes long. But whoever falls
   into a hole or into the water loses the whole life at once, and is back after about
   20 frames. So every one of the 16 deaths is a fall.
2. **Partners take real damage.** A slash takes 2 life, a running attack 4, a slash from
   a jump 6, a stab from a jump 16, and the dragon's fire 8. More important
   here is that each of them throws the partner far enough.
3. **Continues in play.** After the third and the sixth death a player has no lives left.
   Pressing Start takes a credit, and the player drops back in with three lives while the other
   goes on fighting.
4. **The dragon.** It shows up late in stage 5. Tyris gets on, Gilius stands at the edge, and one breath
   of fire does the rest. This costs 126 frames more than a plain push. We kept it because it
   looks better.
5. **The rest is the normal run:** stabs from a jump, last blows landed together,
   and enemies thrown into the same holes. Tyris casts one spell, late in stage 7.

**How it was found:** the agents read the game's code with
[R.O.B.](https://github.com/sadovsky/rob) and wrote search programs that play every scene
many thousand times, with the partner as one more target. A second program
checked every death from power-on: whose blow touched the player last. We searched the whole game about twice,
so there is time left in this run.

## What we checked

- speedrun.com has six categories for Golden Axe, and none is about hurting the partner
  (2027-01-01).
- Web searches and four searches on YouTube itself for two-player videos of this game found
  normal playthroughs, and nothing built on this idea. There may be one that we didn't find.

## Verify it

BizHawk 2.11.1, its own movie player, Genplus-gx core, power-on start. ROM: Golden
Axe (World) (Rev A), SHA-1 2CE17105CA916FBBE3AC9AE3A2086E66B07996DD. Played from
power-on past the sword scene; the work RAM was equal to our own copy of the core at all
548 marks, one every 100 frames. As a test of the test, we left out one single press: that
movie is different from the next mark on. Not tested in another emulator or on a console.

## Credits

The idea of partners who hit back came up between the person directing this project and
the agents. The run stands on our normal two-player run, and that one on
[Mukki's one-player TAS](https://tasvideos.org/1493M): the dragon and the hole in stage 5
come from there. No inputs were played or entered by a person.
