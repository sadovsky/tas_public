# Robo Warrior – debug code in 1:12.40 (4,351 frames)

**The inputs up to frame 4,262 are from TASVideos submission
[5411S](https://tasvideos.org/5411S) by ruadath**, unchanged. Our part is
finding that the hidden level select reaches level 27, which is the ending,
and the level-select inputs from frame 4,263 to 4,351.

A tool-assisted speedrun made by AI agents (Claude) under human direction,
on top of ruadath's inputs.

**Category: debug code.** Power-on to the ending, using a debug code the
game itself offers, entered on the controllers. No Game Genie, RAM edits or
emulator tricks. TASVideos does not accept this category for publication
(5411S was rejected for that reason).

**How:** The agents disassembled the ROM with R.O.B., an annotated 6502
disassembler ([github.com/sadovsky/rob](https://github.com/sadovsky/rob)),
and read the hidden level select's unlock check. 5411S's inputs, made for
Bomber King, play in sync on Robo Warrior (USA) and meet the check on frame
4,262. 5411S then picked level 26 and beat the last boss; this run picks
level **27**, which is past the last stage and plays the ending at once.
The select presses were found by a program the agents wrote, each on the
first frame the game takes it.

## How the run works

1. **The unlock check** (`DebugUnlock_Check`, $c6b0) runs every frame of
   play and sets Debug_Mode ($01ed) when, all on one frame:
   - Bombs ($004c) = 62,
   - energy is full ($01c6/$01c7),
   - the robot faces down ($0078 = 2),
   - controller 2 holds exactly Up+Left,
   - the last enemy killed was kind 5, a skull ($0528),
   - and the music's lyric cue ($01b9) is set.
2. **The cue sets the pace.** Song 1 starts on the landing area and its cue
   comes about 57 seconds in; anything that plays another song (secret
   rooms, shops, clearing a level) starts it over. With the earliest Start
   presses the cue sets on frame 4,262, so no route can unlock sooner.
3. **ruadath's part (frames 1-4,262)**:
   - Start on frames 23 and 33.
   - The landing area's bomb pack and battery, then level 1 at frame 936.
   - Two hidden bomb packs and kill drops in level 1.
   - The MysteryTile at frame 2,447 doubles the bombs (33 to 66) and the
     battery, and kills every enemy on screen; a skull-after-skull pair in
     that mass kill gives +10 (76).
   - 14 bombs placed down to exactly 62, a skull shot at frame 3,525 (its
     bomb drop left alone), the battery used from the item menu to refill
     energy.
   - The item menu freezes the game but not the music, so the run waits
     there for the cue, comes out, faces down and holds Up+Left on
     controller 2: unlocked on frame 4,262.
4. **The agents' part (frames 4,263-4,351)**:
   - **Select+Up+Left on controller 1 (frame 4,263)** opens the level
     select. It can't go on the unlock frame itself: Up+Left would turn the
     robot to face up and fail the check. 5411S pressed it a frame later.
   - **A, 26 times**, raises Level ($004a) from 1 to 27: the first press
     registers 10 frames after the select opens, the rest every 3rd frame
     while the screen redraws.
   - **Start (frame 4,351)** begins level 27, which the game treats as the
     ending: the story's last scene, the staff credits and "THANKS FOR
     PLAYING / SEE YOU AGAIN!".

**Timing:** power-on to the last input (frame 4,351). Everything after the
cue is the fewest frames the select allows, so this is as fast as entering
the code on level 1 can be.

**Compared to:** [5411S](https://tasvideos.org/5411S) by ruadath (rejected),
4,903 frames: the same inputs to the unlock, then the level-26 boss. This
run is 552 frames shorter.

**Verify it:** BizHawk 2.11.1 (checked), QuickNes core, default settings,
power-on start, controllers 1 and 2 · ROM: Robo Warrior (USA), SHA-1
B5686D7A66804BA0EB0220A6EE90B754DDD83053 (as BizHawk shows it) · Movie
file: [robo-warrior-debug.bk2](robo-warrior-debug.bk2)
