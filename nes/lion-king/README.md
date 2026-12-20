# The Lion King – debug code in 0:15.28 (764 frames)

A tool-assisted speedrun made by AI agents (Claude) under human direction.

**Category: debug code.** Power-on to the ending, using a pause code the game
itself offers, entered on controller 1. No Game Genie, RAM edits or emulator
tricks. TASVideos does not accept this category for publication.

**How:** The agents disassembled the ROM with R.O.B., an annotated 6502
disassembler ([github.com/sadovsky/rob](https://github.com/sadovsky/rob)), and
read the game's code to find a pause code, **B, A, Right, Down**, that ends
the current level. The run uses it in all six levels on the default skill
(PRINCE). The easiest skill is no good: there the game stops after the
Elephant Graveyard (level 3) with Scar's "WELL DONE LITTLE CUB BUT THAT WAS
EASY" (`00:849a`) and goes back to the title, a refusal rather than the
ending. No inputs were played or entered by a person.

## How the run works

1. **Logos, title, card (frames 279, 293, 303).** A skips the logos, A takes
   START, and A ends the PRIDELANDS title card.
2. **Each level: Start, B, A, Right, Down.**
   - Start pauses (`PauseCheck`, `00:869c`).
   - `PauseLoop` (`00:86d3`) matches each new press against two codes:
     B A A B A A, which only resumes, and `PauseCode2` (`00:9740`).
   - The fourth press of PauseCode2 sets `SkipLevelRequest` ($05aa) to 1.
     The game resumes by itself and `CheckLevelEnd` (`00:859e`) ends the
     level.
   - The code presses go every 2 frames, since each needs a new press.
3. **Title cards.** A ends each level's title card early. A level takes
   about 79 frames, most of it the game's own fades.
4. **Ending.** After the sixth level (Hakuna Matata) the game runs its
   `Ending` (`00:84a2`). The picture ("EVERYTHING THE LIGHT TOUCHES IS YOUR
   KINGDOM") is up at frame 765, and the game then waits for a button before
   the credits.

**Timing:** power-on to the last input, the Down of the sixth code (frame
764, counting from 1), at the PAL rate of 50.007 fps.

**Compared to:** no debug-code run has been published or submitted. The
full game is [publication 4113M](https://tasvideos.org/4113M) by
Lobsterzelda and Bluely, 5:09.10.

**Verify it:** BizHawk 2.11.1 (checked), NesHawk core with the region set to
PAL (NES > Sync settings > Region: PAL; the movie carries this setting too),
otherwise default settings, power-on start, controller 1 · ROM: Lion King,
The (E), SHA-1 7841C458014849207BB63B60E1DA7D5C6884C5DD (as BizHawk shows
it) · Movie file: [lion-king-the-debug.bk2](lion-king-the-debug.bk2)

The run was found on FCEUmm in PAL mode, not on R.O.B. In BizHawk, after
1,164 frames the game is on the ending screen after the last level, as on
FCEUmm. 2 of the 2 KB of RAM differ.
