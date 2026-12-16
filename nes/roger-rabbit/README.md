# Who Framed Roger Rabbit – any% in 3:44.88, password run in 2:02.55

Tool-assisted speedruns, made by AI agents (Claude) under human direction. The
any% run keeps the first 11,649 frames of Arc & Alyosha's published movie.

| Run | Category | Authors | Time | Frames |
|---|---|---|---|---|
| [No password](roger-rabbit-anypercent.bk2) | any% | Arc, Alyosha, sadovsky + Claude | 3:44.88 | 13,515 |
| [Password](roger-rabbit-password.bk2) | password | sadovsky + Claude (6,630 to 7,158 after Arc, Alyosha) | 2:02.55 | 7,365 |

**How:** The agents disassembled the ROM with R.O.B., an annotated 6502
disassembler ([github.com/sadovsky/rob](https://github.com/sadovsky/rob)), and
worked out how passwords are built and checked. Programs they wrote searched for
a password that is quick to type and useful, and then for the routes and the
fight. Apart from the parts credited to Arc & Alyosha, no inputs were played or
entered by a person.

# Any% in 3:44.88 (13,515 frames)

**Category: any%.** Power-on to the ending, no password, controller 1 only. No
Reset, Game Genie, RAM edits, emulator tricks or opposite directions. It is 119
frames (2.0 seconds) shorter than [submission 7354](https://tasvideos.org/7354S)
by Arc & Alyosha (3:46.86, 13,634 frames).

## Whose inputs

| Frames | Inputs |
|---|---|
| 1 to 11,649 | Arc & Alyosha, unchanged: the whole route, the four pieces of the will, the gorilla, and the first hit on Judge Doom |
| 11,650 to 13,515 | new: the other 71 hits, the dip cannon and the 16 drops |

## How the new part works

| Event | Arc & Alyosha | This run | Ahead |
|---|---|---|---|
| Hit 72 | 12,840 | 12,776 | 64 |
| Cannon touched | 13,378 | 13,306 | 72 |
| The drops can start | 13,541 | 13,433 | 108 |
| Last button press | 13,633 | 13,515 | 118 |

1. **A quicker rhythm.** B goes down one frame after each hit, not two. At the
   wall the hits then come 16 and 17 frames apart in turn.
2. **Two double hits.** If Eddie stands within 7 pixels, Doom isn't thrown back,
   and the same fist hits again a frame later.
3. **The last punch is cut short:** Select and Left turn the item wheel to the
   dynamite, and B on it ends the animation.
4. **The slide.** Taking the cannon freezes Eddie, but he keeps his speed for 20
   frames. Touching it on a down-left step slides him toward the ladder.
5. **The drops.** Eddie stands right next to Doom, so each drop lands at once and
   the next can leave.
6. **Frame 13,515, the last input:** B fires the last drop. The ending then plays
   by itself.

The fight is the best the searches found, not a proven minimum. The route before
it wasn't searched; its authors say that random numbers made it about 40 frames
slower to Doom than Arc's older movie, so there is probably time left there.

**Timing:** power-on to the last input (counting from 1). Arc & Alyosha's file is
one frame longer than its last button press.

**Credit:** most of this run is Arc & Alyosha's work, and they are its first
authors. The walk to the cannon also follows their path, timed anew.

**Verify it:** BizHawk 2.11.1 (checked), **NesHawk core** (the movie file selects
it), default settings, power-on start, controller 1. It will not play on
quickerNES: the random numbers depend on the emulator core · ROM: Who Framed
Roger Rabbit (USA), SHA-1 2D0637ADD8D84BE3E1CB754A91346AFA502904CD · Movie file:
[roger-rabbit-anypercent.bk2](roger-rabbit-anypercent.bk2)

# Password run in 2:02.55 (7,365 frames)

**Category: password.** From power-on to the ending, with a password typed on
controller 1: `NLGGDBB9 974400 00000023`. No Reset, no Game Genie, RAM edits or
emulator tricks, no controller 2 and no opposite directions.

**Time:** 2:02.55, 7,365 frames, power-on to the last input. This is version 2;
the first version took 7,400 frames (2:03.13).

## How the run works

1. **The password** holds all four pieces of the will, which open the factory.
   Normally they are hidden in buildings, in new places every game. It also
   gives five whistles, the detonator, three wallets and a baseball. The other
   items only make it quicker to type: 94 frames.
2. **Dynamite** can't be in a password, so Eddie buys it in a shop.
3. **Benny the Cab** does 2 pixels a frame, Eddie 1. The whistle calls him, and
   going into a building and out again parks him there at once.
4. **The wall to Toontown** opens if the dynamite and the detonator are in
   Eddie's pocket.
5. **Two shortcuts in Toontown** go on foot over ground the car can't cross,
   each followed by a new whistle.
6. **The gorilla** costs a life if he touches Eddie. He runs after the baseball.
7. **Judge Doom takes 72 punches**, frames 5,490 to 6,626. A fist lands 16
   frames after the press, which sets the rhythm. Twice, Eddie stands within 7
   pixels: Doom isn't thrown back, and the same fist hits again a frame later.
8. **The way to the cannon** uses the same two tricks as the any% run: the last
   punch is cut short with the dynamite, and Eddie slides toward the way back
   while he takes the cannon.
9. **The dip cannon:** 16 drops finish Doom. A new one leaves at once if none is
   in the air, so Eddie stands right next to him.
10. **Frame 7,365, the last input:** B fires the last drop. The ending then plays
   by itself.

The routes and the fight are the best the searches found, not proven minimums.

**The password was computed**, not copied from a game. All its item counts are in
the legal range, so the game could probably give it to a player with exactly
these items. That wasn't tried.

**Timing:** power-on to the last input (counting from 1).

**Compared to:** [submission 7354](https://tasvideos.org/7354S) by Arc &
Alyosha plays the game without a password in 13,634 frames (3:46.86). That is
another category, and this run does not replace it.

**Credit:** frames 6,630 to 7,158, the walk to the dip cannon, closely follow
Arc & Alyosha's (their frames 12,841 to 13,377), with new timing. Three route
ideas also come from their run: parking Benny by using a door, and the two
shortcuts in Toontown. Everything else was found by our own searches.

**Verify it:** BizHawk 2.11.1 (checked), quickerNES core (its default NES core),
default settings, power-on start, controller 1. It will not play on NesHawk: the
random numbers depend on the emulator core · ROM: Who Framed Roger Rabbit (USA),
SHA-1 2D0637ADD8D84BE3E1CB754A91346AFA502904CD · Movie file:
[roger-rabbit-password.bk2](roger-rabbit-password.bk2)
