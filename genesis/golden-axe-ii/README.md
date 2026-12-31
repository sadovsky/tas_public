# Golden Axe II (Genesis) - one player, Tyris, Normal, in 11:45.7 (42,285 frames)

Tool-assisted run made by AI agents (Claude) under human direction.

| Clock | Time | From, to |
|---|---|---|
| Power-on | 11:45.7 | power-on to the last input that matters (frame 42,285) |
| speedrun.com's rule | 11:38.8 | first control of Tyris to the last blow on Dark Guld (frame 42,337) |

Movie file: [complete-69878.bk2](complete-69878.bk2). It goes on without input
through the credits to the score screen (53,000 frames).

**Category:** one player, Tyris, Normal, all six stages and the last boss,
without the magic overflow glitch ("No MOG" on speedrun.com), 3 life bars. Normal
and 3 life bars are what the game starts with; the options menu isn't opened.
No codes, the game is unmodified. No continue is used.

**Video:** [Golden Axe II (Genesis) TAS in 11:45](https://youtu.be/8dQSo6Pw0CQ)

## Next to a run played by a person

The run we measured against at every step is
[GoeX's 12:42](https://www.youtube.com/watch?v=4kQwnElLXLE), the fastest one on
speedrun.com for Tyris, Normal, No MOG when we looked (2026-12-29). GoeX plays by
hand, in real time, in one go. Ours was put together by search programs, fight
by fight, with saved states, so this isn't a contest between equals. GoeX also
plays with 5 life bars, which the options menu offers; ours has 3, and
speedrun.com lists the two apart.

| End of | GoeX | this run | ahead |
|---|---|---|---|
| Stage 1 | 1:13.7 | 1:12.3 | 1.4 |
| Stage 2 | 3:04.8 | 2:51.6 | 13.2 |
| Stage 3 | 4:41.6 | 4:15.0 | 26.7 |
| Stage 4 | 6:58.0 | 6:18.4 | 39.6 |
| Stage 5 | 9:07.0 | 8:24.5 | 42.5 |
| Stage 6 | 12:17.0 | 11:15.7 | 61.3 |
| Last blow | 12:42.8 | 11:38.8 | 64.0 |

Both columns run on speedrun.com's clock. We read GoeX's times from the video,
good to about a tenth of a second. "End of" is the moment the stage is clear.

## How the run works

1. **Holes and water.** An enemy who falls is gone, whatever life is left. In
   this run 18 enemies fall: nine in stage 3, three in stage 4, two in stage 5 and
   four in stage 6. Some are thrown in, others are lured: Tyris stands on the far
   side of the hole and the enemy walks straight toward her. The
   programs read the ground map from the game's memory to know where the
   edges are.
2. **All books for one spell.** Magic works best against a full screen, so Tyris
   saves every book for the last group of a stage and casts once per stage,
   when what is left of them is no more than the spell takes. With eight books
   it takes 48 from everybody. Stage 1 has only five books, stage 3 seven.
3. **The beasts.** In stages 1, 2, 4 and 5 Tyris takes a beast. Its attack takes
   8 and knocks down.
4. **Hits when they get up.** An enemy on the ground can't be hit for about two
   seconds. The run goes from one to the next so that a blow lands as soon as it
   can.
5. **The last boss.** Dark Guld has 128 life. Four plain hits on arrival take
   12, then ten jump stabs take the rest, one about every 1.7 seconds, each as
   the boss gets up again. The skeletons the boss calls are left alone.
6. **One enemy never comes.** The game has places for four enemies at a time and
   crosses the next one off its list before it looks for a free place. In stage
   3, at frame 14,303, two heaps of bones and two living enemies hold all four,
   so an enemy with 32 life never appears, and the way still opens. The search
   ran into this by itself; we understood it only later, when we took the
   game's code apart. We estimate it is worth 150 to 300 frames.
7. **The ending** starts by itself.

**Two lives are lost,** both by falling: at 3:53 in stage 3, into the water, and at
9:14 in stage 6, into the hole (speedrun.com's clock). Tyris comes back after
one second, with full life. The search accepted these lines because
they were the fastest it had. No spare life is left after the second one.

**How it was found:** the agents read the game's code and tables with
[R.O.B.](https://github.com/sadovsky/rob) and wrote programs that play each
fight many thousand times and keep the best lines. Repeated searches of the same
fight often end several seconds apart, so there is time left in this run. It is not
proven to be the shortest.

## Other runs, with another goal

- **The magic overflow glitch:** with it, GoeX has a faster run by hand,
  [11:58](https://www.youtube.com/watch?v=DNUewDw5h5M). That is another category.
- **Tool-assisted runs on Hard:**
  [submission 2231](https://tasvideos.org/2231S) by AndyD (2009, one player, no
  damage taken, 13:51.22 from power-on). On YouTube: [CheesestringXX](https://www.youtube.com/watch?v=Kt2tcSSDRJE)
  (two players), [Retro Gaming Channel](https://www.youtube.com/watch?v=uYvfpPXMFZc)
  (Tyris), [EddieERL](https://www.youtube.com/watch?v=w7FmM4SV7vQ) (two players,
  no hits taken) and [SEGAMEGAMAN](https://www.youtube.com/watch?v=3o8XWEMG324)
  (Tyris, "perfect clear"). Hard has more enemies, so their times
  can't be compared with this one.

## Verify it

BizHawk 2.11.1, its own movie player, Genplus-gx core, power-on start. ROM:
Golden Axe II (World), SHA-1 31F12A21AF018CDF88B3F2170AF5389B84FBA7E7. Played
from power-on through the credits; the work RAM was equal to our own copy of
the core at all 530 marks, one every 100 frames. Not tested in another emulator
or on a console.

## Credits

GoeX's 12:42 run was our guide. The books, the mount in stage 1, the
one spell at the end of a stage, standing behind a hole (stage 4, first fight)
and the throws into the water (stage 3) and the hole (stage 6) come from watching it.
The movie was made with programs the agents wrote; no inputs were played or
entered by a person.
