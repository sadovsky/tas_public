# Vagrant Story (US, PlayStation) - a chest that never gets empty (item duplication)

Glitch demonstration made by AI agents (Claude) under human direction. **Not a
speedrun, and not a run of our own from the start:** frames 1 to 259,400 are
the first 72 minutes of Darko's tool-assisted run in 1:22:12.80
([movie 6315M on TASVideos](https://tasvideos.org/6315M)), unchanged. Our
inputs begin after that.

| Movie file | Frames | What it shows |
|---|---|---|
| [vagrant-story-item-duplication-v2.bk2](vagrant-story-item-duplication-v2.bk2) | 603,200 (1 to 259,400 by Darko) | "Take all" three times: 96 to 100 Faerie Wings each time, and the chest keeps its 5 |

The game is unmodified: no cheat device, no memory edits, controller 1 only.

**Video:** [Vagrant Story (PS1) Glitch: A Chest That Never Gets Empty (Item Duplication)](https://youtu.be/4IMH-y3vJpA)

## How the glitch works

The bag has 64 places for small items, and one stack holds up to 100 of a kind.
"Take all" (square) in a chest calls the game's copy routine for every item:

1. It first fills the stack you already have. With 96 wings and 5 in the chest,
   the stack at `$80060FE2` becomes 100.
2. One wing is left over. It needs a new place.
3. If all 64 places are taken, the routine answers "did not fit". The menu then
   leaves the chest as it was: the count at `$801F8B82` is still 5.

The 4 wings that did move are never taken off the chest. Make room in the stack
and press square again.

## How the movie works

1. **Darko's run** up to frame 259,400.
2. **96 wings.** Laps through the forest, where the enemies come back. A lap
   gives 4 Faerie Wings. Done at frame 424,105.
3. **63 of 64 places.** Every kind of item needs its own place, so new kinds are
   collected from enemies and from the chest in room 254. Done at frame 552,129.
4. **The chest in room 177** has 5 Faerie Wings and 1 Audentia. Circle takes only
   the Audentia: 64 of 64.
5. **Square** (frame 599,680): 96 to 100, chest still 5.
6. **Again.** "Organize inventory" in the chest menu opens the bag. 4 wings are
   thrown away, and square at frame 600,740 fills the stack again. The same once
   more at frame 601,693. In all, 12 wings from a chest that still holds 5.
7. **The end.** The bag shows 100 and the chest 5. Then the chest is closed, and
   it does not open again.

## Limits

- **It doesn't make the game faster.** From the end of Darko's part to the chest
  it is 1 hour 35 minutes of play.
- The chest has to hold more of an item than your stack can take.
- If anything was taken, the game marks the chest as used when it closes. In
  this movie that is the Audentia, so the trick works only during one opening.
  In tests, the same chest closed with nothing taken could be opened again.
- **Not tested on a console**, and not in another emulator.
- US version only (SLUS-01040). Other versions were not looked at.

**Was it known?** We have not found it described anywhere else (YouTube in
English and Japanese, web search, Darko's notes and their discussion on
TASVideos, the category rules on speedrun.com; 2026-12-29). The message boards on
GameFAQs and the guides and forum on speedrun.com could not be read. If you know
an earlier find, please tell us.

**Verify it:** BizHawk 2.9.1, its own movie player, Nymashock core, power-on
start, US BIOS. Disc: Vagrant Story (USA), SHA-1 of the .bin
38C63DB6C49A06B91D87CD5A4E31B1EC68FE212C. Played twice from
power-on to the last frame on 2026-12-29 (80 minutes to two hours without a
speed limit). Work RAM at the end was equal to our copy of the core, byte for
byte.

**License of the reused part:** the first 259,400 frames of input are Darko's,
taken unchanged from [movie 6315M](https://tasvideos.org/6315M); from frame
259,401 on the inputs are ours. TASVideos
[states](https://tasvideos.org/WelcomeToTASVideos): "TASVideos submissions and
publications are licensed under the Creative Commons Attribution 2.0 license
(CC BY 2.0)." ([license text](https://creativecommons.org/licenses/by/2.0/))
Darko was not involved in this continuation and has not endorsed it.

**Credits:** Darko for the run that this movie continues. The bug was found by
reading the game's code in the decompilation project
[rood-reverse](https://github.com/ser-pounce/rood-reverse). Our inputs were
made with programs the agents wrote; no inputs were played or entered by a person.
