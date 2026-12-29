# Might and Magic III: Isles of Terra (SNES) - the mirror password BLASTOFF, 0:33.28 (2,000 frames)

Tool-assisted run made by AI agents (Claude) under human direction. **Played
with the SNES Mouse in port 2, no gamepad.**

**This is not a normal run of the game.** A published password, spoken to a
magic mirror in the first town, starts the ending. Nothing of the quest is
played, and the final score is 0.

| Run | Time | Frames | Movie file |
|---|---|---|---|
| Password BLASTOFF | 0:33.28 | 2,000 | [blastoff-mouse-2000.bk2](blastoff-mouse-2000.bk2) |

**Category: password run.** Power-on to the last input before the ending. No
saved game, no Reset, no memory edits; the game is unmodified. It is not ACE
and not a glitch: the game does what its own program says.

**The mouse:** the game supports the SNES Mouse in its menus and for walking.
The movie has a gamepad in port 1, but no button on it is ever pressed.

**The password is not ours.** See Credits.

**How:** The agents read the code and the scripts of the game in the ROM.
Programs they wrote then searched for the way and the clicks. No inputs were
played or entered by a person.

## How the run works

1. **New game.** The game does not read the buttons before the title, so the
   first 760 frames are fixed. Then "Start new game", and "Yes" to the question
   whether the saved game may be erased. The game always asks that, even if
   there is no saved game. The ready-made party stands in Fountain Head. The
   first view is drawn until about frame 1,350, and nothing can be done in that
   time.
2. **The walk,** 8 moves. The short way leads over a square with a fountain,
   which asks "Throw in a coin?". Clicking "No" costs about 20 frames; the way
   around it is two moves longer, about 70 frames.
3. **The door** in front of the mirror is locked. The run clicks the bash icon
   while the last step is still being drawn, and the party breaks through.
4. **The word.** The mirror asks for a destination. With the mouse, each letter
   is one click, 8 frames apart: BLASTOFF.
5. **The number.** Now the game asks for the "initialization sequence":
   645231.
6. **Five pages of text,** each one waits for a click. The last click is on
   frame 2,000. The rest of the ending plays by itself, up to "YOUR FINAL SCORE
   IS: 0000000000".

**What the mirror checks:** the typed word against a list of 13 entries. Most
of them are places: HOME, SEADOG, FREEMAN, DOOMED, REDHOT and so on. For
BLASTOFF, the game jumps to the routine that asks for the number, compares it
with 645231 and plays the ending. On this path it checks nothing else: no
items, no quests, no levels.

**What a normal game needs:** the same routine is also started from one square
deep in the last dungeon, and there the party must carry six hologram cards,
one from each of six dungeons. The way there needs a Gold Key Card for one
pyramid, and the last door asks for the Ultimate Adventurer award and the Blue
Priority Pass. Then comes the same question for the number. We read this in the
code and the scripts and did not play it.

**Timing:** power-on to the last input, counting from 1, at 60.0988 frames a
second. By the SNES timing rule of [speedrun.com](https://www.speedrun.com/mam3)
(from selecting new game to skipping the last text box before the ending), it
is frame 764 to 2,000: 1,236 frames, 20.6 seconds. Not proven to be the
shortest: the way was searched step by step, not completely.

**Compared to:** nothing like for like. For scale: the fastest any% times on
speedrun.com, played by people, are 17:53 on SNES by Moo_Moony and 3:59 on DOS
by Karsto (seen on 2026-12-29). Playing the game to its end is another goal. We
found no TAS of the SNES version on TASVideos or YouTube, but searched only
briefly.

**Verify it:** BizHawk 2.11.1, its own movie player, BSNESv115+ core (the movie
header selects it and the mouse), power-on start, empty save memory · ROM:
Might and Magic III - Isles of Terra (USA), SHA-1
F09ADDFC729C6C3A000CE5ABED4B13EA3BBFDD6B (without a copier header). **The
movie file stops at the last click, on frame 2,000. BizHawk pauses there:
unpause it to see the ending.** The score comes about 11 seconds later.

**Checks:** played in BizHawk to the score screen. In our own copy of the bsnes
core it also reaches the score screen with other memory at power-on: save
memory all 00 or random, and work memory all 00, all FF or random (three
fillings). Not tested in another emulator or on a console.

**Credits:** BLASTOFF is a published password and well known to runners. We
don't know who found it. CapnClever describes it in the text of a DOS run from
2016, ["Might and Magic III No
Blastoff%"](https://www.youtube.com/watch?v=XcgaJTUp76w): it "would instantly
send you to the end-game sequence". Cheat pages list it for the SNES version
([World of
Nintendo](https://world-of-nintendo.com/super_nes/might_and_magic_3.shtml)) and
for PC, both as a way to see the ending. The number 645231 is the one that the
end of the normal game asks for, too; we took it from the game's code. That the game works with the SNES Mouse was also known:
Moo_Moony [played it that way](https://www.youtube.com/watch?v=yVAW2ofu0Gk) in
a stream in 2023.
