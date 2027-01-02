# Streets of Rage 3 (Genesis) - beaten with the Sega Activator, one player, Skate, Hard, in 26:12 (94,214 frames)

Tool-assisted run made by AI agents (Claude) under human direction.

The Sega Activator is the ring on the floor: eight light beams around the player,
each with a low and a high field. Streets of Rage 3 knows it, and every blow of an
Activator player counts four times. This run uses the ring and nothing else, from
power-on to the good ending.

| Clock | Time | From, to |
|---|---|---|
| Power-on | 26:12 | power-on to the last input (frame 94,214) |
| speedrun.com's rule for Super Skate, Hard | 25:41 | Skate lands after the lost life (frame 2,259) to the start of "Stage 7 Clear" (frame 94,605) |

**Movie file:** `sor3-ring-hard-skate.bk2`, for **BizHawk 2.9.1**, left port "Activator".
It does not play in BizHawk 2.11.1: there the core gives the Activator the number 0x0B
while the rest of the program still expects 0x0A, so the game does not load. After the
last input the ending and the credits come by themselves.

**Category:** one player, one Activator in port 1, Skate, Hard, 2 spare lives, all seven
rounds, the general saved, good ending ("Factory" on speedrun.com). No codes, no
continue, the game is unmodified.

**Our rule for the ring:** never more than two fields at once, and never the low and the
high height of one field together. The speed is not human: up to 15 taps a second.

ROM: Streets of Rage 3 (USA), SHA-1 in the movie's header.

## Next to a run played by a person

We measured against [A1Major's 30:05](https://www.speedrun.com/sor3/runs/zp4r5nxz) with
Super Zan on Hard, the shortest time on speedrun.com's Hard board for Zan, Axel and Skate
with their secret blows when we looked (2027-01-01). For Super Skate the board's best is
[39:21](https://www.speedrun.com/sor3/runs/yl4gepnm). These are played by hand with a pad,
in real time, in one go. Ours was put together by search programs, scene by scene, with
saved states and with blows that count four times, so this is no contest between equals.

Frames of play inside the scenes (waits between scenes and rounds left out):

| Round | A1Major | this run | |
|---|---|---|---|
| 1 | 13,251 | 13,729 | 478 slower, the lost life is in it |
| 2 | 8,801 | 8,237 | 564 faster |
| 3 | 11,120 | 10,894 | 226 faster |
| 4 | 20,786 | 16,650 | 4,136 faster |
| 5 | 21,401 | 16,364 | 5,037 faster |
| 6 | 8,869 | 9,190 | 321 slower |
| 7, to the last blow | 18,172 | 12,123 | 6,049 faster |
| sum | 102,400 | 87,187 | 15,213 faster |

We read their times from the black frames of the video, good to a few frames a scene.

Other tool-assisted runs: [atro_city's 38:12.55](https://tasvideos.org/3984S) on TASVideos,
two players, Hard, with pads. On YouTube there are more, for example
[IVIr.Demonic's Axel in 42:39](https://www.youtube.com/watch?v=eRh5gSnOlpU) and
[GAME GENERATIONS' Super Skate without damage](https://www.youtube.com/watch?v=NEQaOxZrWPg)
(Very Hard, a video of 47:08). They have other goals. In four YouTube searches (2027-01-01) we saw no
run of this game with the Activator; there may be one.

## How the run works

1. **Four times the damage.** The game asks the port what is plugged in, and if it is an
   Activator it multiplies each blow by four (code at 0254E2). Our annotation of the
   game's code turned it up.
2. **Dying on purpose.** Skate has a secret blow: lose the first life in the first scene
   with no points, and his plain punch turns into a fast series. That is known from
   strategy guides. With the ring its hits take 32 and 64. It costs about 540 frames.
3. **Start through the ring.** Two high fields together (4 and 6) are the Start button. It
   ends the count after a cleared round in 43 frames instead of 3,086.
4. **Walls, scene 3.2.** Concrete walls stand in Skate's way while the bulldozer comes
   after him. Every blow takes the same from a wall, so what counts is how fast they
   follow each other. We learned from A1Major's run that the walls have to be beaten down.
5. **The gas clock, round 6.** Two machines have to break and the general has to be reached
   before 40 counts are over. The run gets there with 14 left. The clock stands still
   inside the rooms.
6. **The grabber, scene 7.4.** It hangs under the ceiling, follows Skate and can be hit
   only when it drops. The run breaks it in one drop.
7. **Waiting.** A beaten enemy's body lies there for about 163 frames, and many of the next
   ones come only when the floor is clear. That is why strength alone saves little in the
   early rounds.

## Checks

- EmuHawk 2.9.1, from power-on through the run and 12,000 frames without input into the
  credits: work RAM equal to our core at 1,063 of 1,063 marks (every 100 frames), and
  pictures of the right places up to the credits.
- The check can fail: with one tap left out at frame 40,012 only the 400 marks before it are
  equal, and the game is lost and back at its story text by frame 60,000.
- The rule for the ring was counted over all inputs: never more than two fields at once,
  never both heights of one field.
