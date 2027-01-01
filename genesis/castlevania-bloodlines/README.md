# Castlevania: Bloodlines (Genesis) - Straight to Dracula, a password run, in 2:50.59 (10,222 frames)

Tool-assisted run made by AI agents (Claude) under human direction.

**This is not a normal playthrough.** One password starts the game in the last
room (stage 6-11). Five stages and most of the sixth are skipped. What is left is the
fight against Dracula, and then the game's own ending.

Movie: [dracula-password-v2.bk2](dracula-password-v2.bk2)

**Video:** [Castlevania: Bloodlines (Genesis) TAS: One Password, Straight to Dracula in 2:50](https://youtu.be/DtFun4YyWCo)

**Category: password run** (John Morris, Easy). The password is typed on
controller 1. No cheat device, no memory edits, no ACE, no reset. TASVideos does
not accept runs that start from a password, so this belongs in a table of its own.

## The password

| | 1 | 2 | 3 | 4 |
|---|---|---|---|---|
| **1** | . | . | . | Wings |
| **2** | . | . | . | Axe |
| **3** | . | Gem | Axe | . |
| **4** | . | . | Gem | Axe |

A dot is an empty square. It says: Easy, John, 0 extra lives, 0 continues, stage
value 15.

- **What stage value 15 does:** a password holds a value from 0 to 15. In the code,
  the game itself makes only 0 to 11, for the places where it gives out a password.
  Value 15 starts in Dracula's room, so the game never shows this password to
  a player.
- **Why this one:** there are 640 passwords for this room, hero and difficulty.
  This one has only 6 symbols and takes 11 frames to type, the fewest of all. The price:
  no extra life and no continue.
- **Not our discovery.** J R Ares showed the late passwords in a
  [video in June 2021](https://www.youtube.com/watch?v=vGxW-TyN2Pc), with 9 lives and 7
  continues. The 1UP fan site had a list for the Japanese version in 2009.

## How the run works

1. **Menus and typing.** PASSWORD is chosen on frames 128 and 129, the password is typed on
   frames 223 to 233, and Start follows on 234. C changes the symbol, A puts it down, and
   both can be pressed together with a direction.
2. **The walk.** John walks right until the fight starts on frame 823.
3. **First form, 48 life, 13 hits.** The plain whip takes 4. Dracula falls only when his
   life is below 0, so 48 life needs 13 hits. Each visit allows one hit, then he leaves.
   One round takes 332 frames, and all 13 hits come at that pace.
4. **Second form, 48 life, 13 hits.** He flies and can be hit again 30 frames after a hit.
   The 13 hits take 11.5 seconds.
5. **Last form, 144 life, 37 hits.** He changes his attack below 96 and below 48.
   John has 8 of 80 life left from frame 9,328 on: one more hit would end the run.
6. **The orb.** The last hit lands on frame 10,160. John walks below the place where the orb
   will fall, and the last button is on frame 10,222. The orb comes down on John around frame
   11,552, the ending starts on frame 12,512, and the title screen is back on frame 22,332.

**Timing:** power-on to the last input, at 59.9227 frames a second. Not proven to be
the shortest. Programs built the fight hit by hit from saved states, and the finished
movie was then played from power-on.

## Other runs

We found no other run that starts from such a password: not in the categories and rules on
[speedrun.com](https://www.speedrun.com/castlevania_bloodlines) (Any% for John and Eric, looked up
2027-01-01), not in six YouTube searches, and not in a web search. For scale, the whole game:
[27:36.17 by VANDAL and Truncated](https://tasvideos.org/1220M) (TAS, John, Expert), and 27:40 by
Klaige on speedrun.com (John, Easy, played by a person in real time).

## Verify it

BizHawk 2.11.1, its own movie player, Genplus-gx core, power-on start. ROM: Castlevania:
Bloodlines (USA), SHA-1 4809CF80CED70E77BC7479BB652A9D9FE22CE7E6. Played from power-on to the title
screen after the ending (22,392 frames). The work RAM was equal to our own copy of the core at all
224 marks, one every 100 frames. Not tested in another emulator or on a console.

**Credits:** J R Ares and the 1UP fan site for the late passwords. Inputs found with programs the agents
wrote, using [rob](https://github.com/sadovsky/rob); no inputs were played or entered by a
person.
