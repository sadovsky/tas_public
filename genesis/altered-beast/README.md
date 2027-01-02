# Altered Beast Without the Beast (Genesis) - no orbs, no transformation, in 17:16.1 (62,088 frames)

Tool-assisted run made by AI agents (Claude) under human direction.

In Altered Beast you collect orbs, grow muscles and turn into a beast. Here the
man leaves every orb behind and beats all five bosses as he is.

| Clock | Time | From, to |
|---|---|---|
| Power-on | 17:16.1 | power-on to the last input (frame 62,088) |
| First control | 17:09.2 | first control (frame 418) to the last blow on the last boss (frame 62,088) |

Movie file: [altered-beast-without-the-beast-62088.bk2](altered-beast-without-the-beast-62088.bk2).
It goes on without input into the credits (64,488 frames).

**Rule:** the one speedrun.com names for "Low % (No Orb run)": no blue orb is
collected, and all bosses are beaten with the default character. One player,
Normal, three lives, three health bars. That is what the game starts with; the
options aren't opened. No code, no continue, the game is unmodified.

## Next to other runs without orbs

| Run | Level | First control to last blow |
|---|---|---|
| this run, tool-assisted | Normal | 17:09 |
| [ZeeGee_](https://www.youtube.com/watch?v=wUWbhYV5xkQ), by hand | Normal | about 20:53 |
| [AOF Retro TV, 2021](https://www.youtube.com/watch?v=O7J0F50_saQ), tool-assisted | Normal | about 23:36 |
| [AOF Retro TV, 2022](https://www.youtube.com/watch?v=0Vda6qFu67g), tool-assisted | Hardest, one health bar | about 24:24 |
| [Eduardo Guardiola](https://www.youtube.com/watch?v=rF--7o5Hkp0), by hand | Normal | about 26:38 |

We read the other times from the videos with the same start and end points: about
half a second for ZeeGee_, a few seconds for the rest. ZeeGee_'s time on
speedrun.com is 20:59.16; that timer stops about six seconds after the last blow.
Where no options screen is shown, we tell the level from the enemies in round 1.

This isn't a contest between equals. ZeeGee_ and Eduardo Guardiola play in real
time. AOF Retro TV's 2021 run is a "perfect clear" that loses no life, and the
2022 run is on Hardest, with more enemies. Ours was put together by search
programs with saved states, and it spends two lives to save time.

**Where we looked (2027-01-01):** the speedrun.com rules and the leaderboard of that
category, which has one run; TASVideos, one search; YouTube, eight searches
(English and Japanese). We found no other runs that stay without orbs to the end,
but there may be some. Several videos called "no transformation" do take orbs and
only skip the last one.

## Round by round

| The boss falls in | ZeeGee_ | this run | ahead |
|---|---|---|---|
| Round 1 | 3:18 | 2:51.0 | 0:27 |
| Round 2 | 7:59 | 6:12.7 | 1:46 |
| Round 3 | 11:44 | 9:19.2 | 2:25 |
| Round 4 | 17:06 | 13:42.4 | 3:24 |
| Round 5 | 20:53 | 17:09.2 | 3:44 |

Both columns count from first control.

## How the run works

1. **Neff has to come three times.** Neff, the wizard in the robe, waits for a
   beast. For a plain man he flies away again, twice in every round. In the game's
   code only his third place forces the fight. So every round has to be walked to
   the end.
2. **The road is paced by enemies.** The more of them are alive, the slower the
   picture scrolls, and with too many it stands still. The programs look for
   the order of blows that keeps the road moving.
3. **32 orbs are left behind.** They fly across the whole screen, so he also has
   to dodge them.
4. **Every boss takes 54 blows.** Each has 108 life, and a blow of the plain man
   always takes 2.

How he beats them:

| Boss | Fight | How |
|---|---|---|
| 1, throws heads | 30.6 s | close to him, punches and kicks, standing and jumping |
| 2, the plant with eyes | 44.1 s | only jump kicks, up to three in one jump |
| 3, the snail | 24.3 s | every blow in the air, up to five in one jump |
| 4, the dragon | 87.2 s | single blows: it can be hit only about once a second, and it is hardly ever in reach |
| 5, the rhino | 31.6 s | punches from below and kicks from above, close to him |

**He dies twice, both times in round 4.** Health isn't refilled between rounds, and
the search traded it for time in rounds 1 to 3, so he comes to round 4 with 2
of 12 points. A goblin throws him down at 10:57 (from first control). The new
life brings full health, and that is part of why the search accepted it. The
second life goes in the fight against boss 4, at 13:05: its fire hits him eleven
times in all. We know no safe rhythm for this fight.

**The end is close.** From 14:21 on he has one point of health and no spare life,
with 2:48 still to play.

**An ending that wasn't one:** boss 5 can be killed by his own punch. Our programs
found that 27 seconds earlier, but the same punch took the last point of health:
game over. We didn't find a way to use it and live.

**How it was found:** the agents read the game's code with
[R.O.B.](https://github.com/sadovsky/rob) and wrote programs that play every
part many thousand times and keep the best lines. This is the first full
version. It is not proven to be the shortest, and there is time left in it.

## Verify it

BizHawk 2.11.1, its own movie player, Genplus-gx core, power-on start. ROM:
Altered Beast (USA, Europe), SHA-1 38945360D824D2FB9535B4FD7F25B9AA9B32F019.
Played from power-on into the credits; the work RAM was equal to our own copy of
the core at all 323 marks, one every 200 frames. As a counter-test we changed
eight frames at 40,000: the same check then fails from 40,200 on. The man's form
in memory stays 0 from start to end. Not tested in another emulator or on a
console.

## Credits

ZeeGee_ showed by hand that this can be done on Normal, and that run is the one
we measured against. AOF Retro TV made two tool-assisted runs of the same idea
before us. No inputs were taken from any of them. The movie was made
with programs the agents wrote; no inputs were played or entered by a person.
