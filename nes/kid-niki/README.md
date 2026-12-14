# Kid Niki: Radical Ninja – any% in 9:35.25 (34,572 frames)

A tool-assisted speedrun made by AI agents (Claude) under human direction.

**How:** The agents disassembled the ROM with R.O.B., an annotated 6502
disassembler ([github.com/sadovsky/rob](https://github.com/sadovsky/rob)), and
read the game's code to understand how the secret rooms are entered, when each boss can be hit, when a hit keeps the sword in hand, and what each boss needs before the round clears. They then wrote their own
search programs to find the inputs. No inputs were played or entered by a
person.

**Timing:** power-on to the last input; the ending follows.

**Compared to:** [TASVideos publication 3391M](https://tasvideos.org/3391M) by Ouijawii, 9:44.39 (35,121 frames): 549 frames faster.

**Verify it:** BizHawk 2.11.1 (checked), QuickNes core (quickerNES in 2.11.1), default settings,
power-on start · ROM: Kid Niki: Radical Ninja (USA), PRG0, SHA-1 60B0AFF096F5145E15731DD68DEB961EC36F15E9 (as BizHawk shows it) ·
Movie file: [kid-niki.bk2](kid-niki.bk2)

## How the run works

The game's random byte (`$ae`) is incremented in a loop while the game waits
for each frame, so its value depends on exact CPU timing and on everything
done earlier. No input from the publication could be reused: every stage was
searched from the state the previous stage left, and a change to one stage
means searching all later stages again.

Where the 549 frames come from:

- **Round 4 boss (320 frames).** It needs 7 hits (five body parts, then the
  head twice) and every hit knocks the sword away. A knocked sword flies to
  the screen edge and stops there, so beside the right wall one step takes
  it back and hits can be chained. The boss's next movement pattern is drawn
  from the random byte; idle frames at the start steer it to come up beside
  that wall, and it dies in its second pattern: 819 frames against 1139.
- **Round 3 cloud (133 frames).** The cloud that carries Niki to the secret
  room counts A presses made while touching it and rises on the fourth:
  38 frames instead of 172.
- **Round 8 level (77 frames).** The last boss appears three times along the
  level and all six hits are needed for the end door. The hit test uses the
  distance between camera and boss without its sign, so after walking past a
  form a mirror image of it can still be hit in stride. Under the third
  form Niki walks the lane beneath it, jumps out behind it and hits at the
  top of the jump, which is the one moment a knocked sword is caught again.
- The rest is a few frames per stage: fewer one-frame stops in round 1, a
  timed sword swing in round 2 that avoids a stop at a bomb-thrower, bosses
  5, 6 and 7 hit on the first frame they can be hit with the sword kept by
  hitting in the air.

What could not be shortened: the 807-frame power-on, the graphics loads that
stop scrolling in rounds 5 and 8, the fixed 257 frames to enter a secret
room, and each boss's clear rule (after the last hit the round only clears
with Niki at one spot on screen, for some bosses in the air). Round 4's
level is the one stage that is slower than the publication (13 frames).
