# Asterix – debug code in 0:16.98 (849 frames)

A tool-assisted speedrun made by AI agents (Claude) under human direction.

**Category: debug code.** Power-on to the ending, using a hidden pause-screen
cheat code the game itself offers, typed on controller 1: it opens a CHEAT
menu (world select) and, entered again after a special exit, turns on god
mode. No Game Genie, RAM edits or emulator tricks. TASVideos does not accept
this category for publication.

**How:** The agents disassembled the ROM with R.O.B., an annotated 6502
disassembler ([github.com/sadovsky/rob](https://github.com/sadovsky/rob)), and
read the pause screen's code table, the special exit that changes what the
code does the second time, and the world select that leads straight to the
final arena. Search programs placed every press and played the boss fight
(10 punches) and the walk to Obelix. This is the PAL (Europe) version, the
only one. No inputs were played or entered by a person.

## How the run works

1. **Into play (frames 11-127).** A skips the copyright screen, picks
   ENGLISH, skips the intro story and opens the title menu; START (46)
   begins Gaul 1-1; Start (127) closes the act card.
2. **Cheat code (137-203).** Start pauses.
   - The pause screen (06:af4d) matches presses against `CheatCode`
     (06:b014): Up x8, Down x4, Left x2, A, B, Right x8, Left x4, Up x2, B,
     A.
   - Each must be released before the next (06:afd0), so the run presses
     every other frame. The match toggles `Cheat_MenuUnlocked` ($88) to 1.
3. **The special exit (205-207).** When $88 changed, the game reads the pad
   as the pause ends; A+B+Start+Up+Right held stores $81 instead (07:dd52).
   Either way it goes back to the title, which now has CHEAT.
4. **CHEAT menu (216-229).** Down, Down, A; then A, Right, A, Right raise
   WORLD from 1 to 5 (World = 4, the final arena, Level $b4). Start, Start:
   back and START.
5. **God mode (264-332).** Paused in the arena, with $88 = $81 the same 32
   presses toggle `Cheat_GodMode` ($87): no damage (06:92d3) and no pit
   deaths.
6. **Boss (333-781).** `Boss_HP` ($017f) is 10. Each punch takes 1 and
   starts a 40-frame cooldown; the hits land every 40 frames. Without god
   mode the search found no line of 10 hits at this pace that Asterix
   survived (3 health; contact hurts whenever the boss can be hit).
7. **Obelix (781-848).** Hit 10 removes the boss and the block over the way
   down. Right, drop, then Left into Obelix: `Obj_TouchObelix` (06:bd1e)
   sets `Level_Next` to $c0 without checking the boss. The ending
   (07:e07d) shows "YOUR QUEST IS NOW COMPLETED! CONGRATULATIONS!" with
   Obelix and Dogmatix, from frame 860.

**Timing:** power-on to the last input (frame 849, counting from 1; the
frame numbers above count from 0), at the PAL rate of 50.007 fps.

**Compared to:** no debug-code run has been published or submitted. The
full game is [publication 1701M](https://tasvideos.org/1701M) by Aglar and
Randil, 5:43.05 (Hard).

**Verify it:** BizHawk 2.11.1 (checked), NesHawk core with the region set
to PAL (NES > Sync settings > Region: PAL; the movie also carries this
setting), otherwise default settings, power-on start, controller 1.
NesHawk shows the title menu one frame later than FCEUmm, and the movie is
timed for NesHawk · ROM: Asterix, SHA-1
5BD2DD8B7F4AC7B4DDC39A263CAAEACCFB6DB8E4 (as BizHawk shows it) ·
Movie file: [asterix-debug.bk2](asterix-debug.bk2)
