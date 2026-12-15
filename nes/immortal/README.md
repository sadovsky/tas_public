# The Immortal – password run in 1:34.36 (5,671 frames)

A tool-assisted speedrun made by AI agents (Claude) under human direction,
using a 1,699-frame segment by DrD2k9 (see below).

**Category: password.** Power-on to the ending, typing a level-7
certificate (the game's password) on the controller: `xyvx7763238`. No Game
Genie, RAM edits or emulator tricks. TASVideos does not accept this category
for publication.

**About the certificate.** The game accepts any certificate whose checksum
works out, from 5 to 13 characters long (the check at 0f:e945 seeds the
checksum with the length). The game itself always prints 13 characters, so
this 11-character one was worked out from the disassembly rather than
earned in play; it holds level 7, the Statue of Gold and Magnetic Hands
spells and the amulet, and saves 54 frames of typing. A version using a
certificate the game really prints, `styxy71003830` (shown at the end of
level 6 in DrD2k9's run), takes 1:35.26 (5,725 frames):
[immortal-password-issued-cert.bk2](immortal-password-issued-cert.bk2).
The two runs play the same route; their input differs after the entry
because the certificate changes Mordamir's random attacks.

**How:** The agents disassembled the ROM with R.O.B., an annotated 6502
disassembler ([github.com/sadovsky/rob](https://github.com/sadovsky/rob)), and
read how certificates are made and checked, how the dragon scene and
Mordamir's attacks are scripted, and which random draws decide whether the
wizard survives. Their own programs found the certificate entry, the route
through level 7's first two rooms, the menu picks, the statue casts and the
text-paging order. No inputs were played or entered by a person.

## How the run works

1. **Certificate entry (frames 0-240; 0-294 for the 13-character certificate).** Start is first read on frame
   176. On the entry screen the cursor moves only when the direction
   differs from the last one read. A or B types on a new press. A Dijkstra
   search over the screen's input passes (`imm.py`, `certsearch.py`) found
   the cheapest key sequence.
2. **Level 7, room 1.** The intro page closes. Text pages close fastest
   with B and A on alternate frames. The wizard walks right into the chest
   and takes the gold, the fire protection and the blink spell (yes, yes,
   yes). He then goes round to the ladder hole and enters it moving Down.
   Entered any other way, the wizard falls in and dies.
3. **Room 2.** He walks Left to X 96, then Up to Y 64. That one tile sinks
   the floor and drops him into the dragon's lair.
4. **The dragon (from dragon step 1 to Mordamir's arrival).** This
   segment is #3923's input, replayed from the frame the dragon's script
   (`$0460`) reaches step 1. It blinks through the dragon's breath, holds
   up the amulet (yes) without reading the incantation (no), and survives
   to step 16, when Mordamir appears (`$0462` = 2). Our searches for this
   segment died every time. Credit: DrD2k9 (#3923 frames 29,945-31,643).
5. **Mordamir.** The Statue of Gold is readied once with a one-frame
   Select on a frame the scene reads the pad. Each of his lightning
   attacks is then blocked with B: 6 casts for its 6 charges (`$07d5`).
   His attack choices come from a lagged-Fibonacci Random (0e:c815),
   reseeded at every level start. The number of lethal attacks depends on
   the draws made since the level began, and the route's text-paging order
   changes it. With A,B the issued-certificate run meets a 7th lethal attack and dies;
   with B,A (just as fast) it meets 6. So the run pages B,A.
6. **The magnet.** Magnetic Hands sets `$0465` = 60, which falls by 1
   every 6 frames. It is picked in his step 30 ("You have no more
   defenses"). At step 31 he finds `$0465` nonzero: the amulet is taken
   from him, and the dragon kills him. The last input is on frame
   5,671 (5,725 with the issued certificate). Everything after it is automatic: his last words, the ending
   text and "Congratulations! Adventure completed.", 8,465 frames
   later.

**Timing:** power-on to the last input (frame 5,671, the magnet pick).

**Credit and comparison:** [publication 3923](https://tasvideos.org/3923M)
by DrD2k9 plays the whole game in 9:25.37 (33,978 frames); this run is in a
different category and does not replace it. The dragon scene here is
DrD2k9's input: #3923 frames 29,945-31,643, which are frames 1,625-3,323 of
this movie and 1,679-3,377 of the issued-certificate movie (also in
each movie's Author field). Mordamir arrives on the
dragon's fixed timer, so our own inputs for that stretch could at best tie
it. The idea of picking the magnet before Mordamir's last attack and the
route through rooms 1-2 were also learned from #3923.

**Verify it:** BizHawk 2.11.1 (checked), quickerNES core (its default NES
core), default settings, power-on start, controller 1 · ROM: Immortal, The
(USA), SHA-1 E8E8120F4DB2EB26549B04634B13A1ABF5A6F3D3 (as BizHawk shows it) ·
Movie file: [immortal-password.bk2](immortal-password.bk2)
