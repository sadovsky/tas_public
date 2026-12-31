# Golden Axe (Genesis) - two players, Gilius and Tyris, in 6:53.1

Tool-assisted run made by AI agents (Claude) under human direction.

| Clock | Time | From, to |
|---|---|---|
| speedrun.com's rule | 6:53.1 | choosing the characters to the last blow on Death Bringer |
| Power-on | 6:58.5 | power-on to the last button, which is that last blow (frame 25,078) |

Movie file: [two-players-25078.bk2](two-players-25078.bk2). It goes on without input
through the credits to the score screen (53,378 frames).

**Category:** "Co op" on speedrun.com: Arcade mode, two players, any
characters, any options, continues allowed. This run uses the options the game
starts with (3 life bars). No continue is used and no life is lost. No codes, the
game is unmodified.

**Video:** [Golden Axe (Genesis) TAS in 6:53: Two Players, Gilius and Tyris](https://youtu.be/EDicrcJvODQ)

## Next to other runs

| End of | this run | Mukki, TAS, 1 player | CheesestringXX, TAS, 2 players, no magic | EightbitSteve and TheRealSync, by hand, 2 players |
|---|---|---|---|---|
| Stage 1 | 0:44.5 | 0:46.1 | 0:44.6 | 0:49.5 |
| Stage 2 | 1:48.9 | 1:50.9 | 1:56.0 | 1:57.9 |
| Stage 3 | 2:52.8 | 2:57.4 | 3:05.9 | 3:08.0 |
| Stage 4 | 3:57.5 | 4:04.6 | 4:15.2 | 4:28.1 |
| Stage 5 | 4:46.8 | 4:54.0 | 5:11.1 | 5:27.8 |
| Stage 6 | 5:39.7 | 5:46.4 | 6:02.7 | 6:29.0 |
| Stage 7 | 6:35.1 | 6:42.3 | 7:03.1 | 7:47.2 |
| Last blow | 6:53.1 | 7:02.4 | 7:22.7 | 8:08.4 |

All columns run on speedrun.com's clock, in seconds of a real console (59.92 frames a
second). We read the other runs' times from their videos, good to about a tenth of a
second. Mukki's video plays slightly fast, at 60 frames a second, and we corrected for
that. We couldn't check the speed of CheesestringXX's video, so that column may
be off by up to 0.6 seconds at the end. In frames, Mukki's last blow comes
557 frames after ours.

- [Mukki's run](https://tasvideos.org/1493M) is the one-player movie published on
  TASVideos (7:01.95 on their own clock, from power-on). It has one player where ours
  has two, so this isn't a contest between equals.
- [CheesestringXX's run](https://www.youtube.com/watch?v=pZ3KDwVzVgA) has another
  goal: no magic.
- [EightbitSteve and TheRealSync](https://www.youtube.com/watch?v=bAfXQZfAr2w) play
  live, by hand, in one go. Theirs is the shortest time listed under "Co op" on
  speedrun.com when we looked (2026-12-31, six runs).
- By hand with one player:
  [01Garland01](https://www.youtube.com/watch?v=0XkB3BOAHNU), last blow at 7:32.9 on
  the same clock.

**A run we couldn't watch:** in December 2016 galedog
[wrote on TASVideos](https://tasvideos.org/Forum/Posts/445462) about a two-player
run of this game that was 180 frames ahead of Mukki's after stage 1. Ours is only about
1.6 seconds ahead there, so theirs may well be the better stage 1. The video is no
longer available, and we found no later stage of it.

**What we checked:** speedrun.com's list, TASVideos (one one-player run and "The
Duel" are published, and we found no two-player submission), and YouTube searches. There
is also a two-player run that takes no hits, by
[EddieERL](https://www.youtube.com/watch?v=UsgafpPSaBA). There may be others
that we didn't find.

## How the run works

1. **The stab.** Both players attack mostly with the jump and the
   weapon pointed down (run, jump, then B in the air). It takes 16 life, which is all that
   a weak enemy has. In stage 1, two pairs of enemies are gone within a frame of each other.
2. **Two at once.** Enemies come in groups, and the next group appears only when the last
   one is gone. So the two players split up and land their blows together. On a strong
   enemy the stabs can only come one after another, about every 95 frames, because an
   enemy on the ground can't be hit.
3. **Holes.** An enemy who falls is gone at once, whatever life is left, and leaves no body
   to wait for. 26 enemies fall in this run: four in stage 2, one in stage 3, one in
   stage 4, eight in stage 5 and twelve in stage 7. Some are knocked in: a stab throws
   an enemy about 108 pixels. Others walk in alone, because they go
   straight for a player who stands on the far side. The programs read the ground
   map from the game's memory to know where the edges are.
4. **The blue dragon in stage 5.** The rider is knocked off, and Gilius gets on. The fire hits
   everybody within about 87 pixels and throws them almost 200, straight into the hole
   at the left. That is how the big ones at the end of the stage go, too: they start with
   64 life each, and one still has 24 when it falls. The idea comes from Mukki's run.
5. **One spell.** The thieves drop pots, and pots are magic. Tyris gets nine of them, and casts once,
   in stage 7 (6:17 on the clock): four enemies with 32 to 40 life are gone in the same
   frame. Gilius' four pots are never used.
6. **Two bosses in a hole.** The last two of stage 7 fall
   with 42 and 26 life left, one frame apart.
7. **Death Bringer** has 128 life: eight stabs of 16, one about every 95 frames, by whoever is in
   the right place.

**How it was found:** the agents read the game's code and tables with
[R.O.B.](https://github.com/sadovsky/rob) and wrote programs that play each fight
many thousand times and keep the best lines. Every stage was searched twice. In
several fights the second search was slower than the first, so there is time
left in this run. We tried only two pairs, once each: Gilius and Tyris were
faster than Ax and Tyris. That doesn't prove they are the best pair.

## Verify it

BizHawk 2.11.1, its own movie player, Genplus-gx core, power-on start. ROM: Golden
Axe (World) (Rev A), SHA-1 2CE17105CA916FBBE3AC9AE3A2086E66B07996DD. Played
from power-on through the credits; the work RAM was equal to our own copy of the
core at all 534 marks, one every 100 frames. Not tested in another emulator or on a
console.

## Credits

Mukki's run was our guide: we compared every fight with it, and the dragon and the hole in stage 5
come from there. CheesestringXX, EightbitSteve, TheRealSync and
01Garland01 showed us how the game is played with two players and by hand. The movie was made with
programs the agents wrote; no inputs were played or entered by a person.
