# Rings of Power (Genesis) - one cut save to the ending in 3:14.73 (11,669 frames)

Tool-assisted run made by AI agents (Claude) under human direction.

**This is not a normal playthrough.** The console is reset once while the game
is saving. The damaged save makes the game believe that the hero has all eleven
rings and that the story is over up to the last fight.

| Run | Time | Frames | Movie file |
|---|---|---|---|
| One cut save | 3:14.73 | 11,669 | [nectar-v3.bk2](nectar-v3.bk2) |

**Category: save corruption with a console reset.** Not ACE, no password. The
game is unmodified: no cheat device, no memory edits.

**What it needs, said openly:**

- **One reset during saving** (movie frame 3,990).
- **Controller 2, once:** A, C and Start together on the map screen jump to the
  cursor. The combination was left in the game and is known.
- **Save memory filled with $FF at power-on**, as BizHawk does it for a new
  cartridge. What a real, never used cartridge holds was not checked.
- **The start point after the reset.** The emulator starts the processor at a
  slightly different moment after a reset. 33 start points, spread over the
  whole range, were tried on our copy of the core: all reach the ending. For the
  two latest ones 7 bytes of work RAM end up different.
- **Not tested on a console.**

## How the run works

1. **A bribe and two wins.** In the Lobotomy Club, Buc bribes a visitor and wins
   two short fights. The save needs this; step 3 says why.
2. **The cut.** The game saves on the map: a mark byte, one byte with 8 check
   bits, then 126 bytes of data. Reset comes after 8 of the data bytes. The rest
   is still $FF.
3. **Why the half save is accepted.** The only check is one bit for every 16
   bytes. At the start of the game two of the eight bits would be wrong for this
   cut. The bribe and the wins change Buc's experience (to 12) and the opinion of
   the visitors' group (to 20), and then all eight fit.
4. **What $FF means.** All eleven rings, 99 of the goods, every spell, all
   story events, and 16,380 experience, which makes Buc level 8.
5. **One Nectar** fills health and power.
6. **The map jump** (controller 2) leads to the place of the last fight.
7. **Darius and five others.** Buc's spell Master takes 70 health from all six,
   who have 125 to 140. The game chooses Buc's spells by chance. The start of the
   run after the reset and the use of the fight menu were searched so that Buc
   goes first and casts Master in both turns.
8. **The ending.** One press closes the last message. The rest plays without
   input: the Book of Buc, the finale and the staff.

**Timing:** power-on to the last input, at 59.9227 frames a second. Not proven
to be the shortest.

**Other runs, with another goal:** on speedrun.com, played by a person in real
time, the fastest we saw (2026-12-29) are 49:12 (Any%, map jump allowed) and
1:04:27 (Any% No Teleport), both by Anko. They play the story. Their clock runs
from the loaded game world to the end of the last fight. The Any% rules there
name the map jump and allow saves and console resets. We found no TAS of the
game and no use of a cut save on TASVideos, on speedrun.com or in a YouTube
search.

**Verify it:** BizHawk 2.11.1, its own movie player, Genplus-gx core, power-on
start. ROM: Rings of Power (USA, Europe), SHA-1
84851CE4527761B8D74CE581C19E15D0DD17F368. Played once from power-on to the end
of the credits (36,769 frames; everything after 11,669 is without input). Work
RAM was equal to our copy of the core at all 736 marks. Not tested in another
emulator or on a console.

**Credits:** The agents read how the game saves in the disassembly by Dayset,
https://github.com/Dayset/RoPSegaMD16. The movie was made with programs the
agents wrote; no inputs were played or entered by a person.
