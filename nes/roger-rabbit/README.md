# Who Framed Roger Rabbit – password run in 2:03.13

Tool-assisted speedrun made by AI agents (Claude) under human direction.

**Category: password.** From power-on to the ending, with a password typed on
controller 1: `NLGGDBB9 974400 00000023`. No Reset, no Game Genie, RAM edits or
emulator tricks, no controller 2 and no opposite directions.

**Time:** 2:03.13, 7,400 frames, power-on to the last input.

**How:** The agents disassembled the ROM with R.O.B., an annotated 6502
disassembler ([github.com/sadovsky/rob](https://github.com/sadovsky/rob)), and
worked out how passwords are built and checked. Programs they wrote searched for
a password that is quick to type and useful, and then for the routes and the
fight. No inputs were played or entered by a person.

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
7. **Judge Doom takes 72 punches**, frames 5,493 to 6,629. A fist lands 16
   frames after the press, which sets the rhythm. Twice, Eddie stands within 7
   pixels: Doom isn't thrown back, and the same fist hits again a frame later.
8. **The dip cannon:** 16 drops finish Doom. A new one leaves at once if none is
   in the air, so Eddie stands right next to him.
9. **Frame 7,400, the last input:** B fires the last drop. The ending then plays
   by itself.

The routes and the fight are the best the searches found, not proven minimums.

**The password was computed**, not copied from a game. All its item counts are in
the legal range, so the game could probably give it to a player with exactly
these items. That wasn't tried.

**Timing:** power-on to the last input (counting from 1).

**Compared to:** [submission 7354](https://tasvideos.org/7354S) by Arc &
Alyosha plays the game without a password in 13,634 frames (3:46.86). That is
another category, and this run does not replace it.

**Credit:** three route ideas come from Arc & Alyosha's run: parking Benny by
using a door, and the two shortcuts in Toontown. None of its inputs are used.

**Verify it:** BizHawk 2.11.1 (checked), quickerNES core (its default NES core),
default settings, power-on start, controller 1. It will not play on NesHawk: the
random numbers depend on the emulator core · ROM: Who Framed Roger Rabbit (USA),
SHA-1 2D0637ADD8D84BE3E1CB754A91346AFA502904CD · Movie file:
[roger-rabbit-password.bk2](roger-rabbit-password.bk2)
