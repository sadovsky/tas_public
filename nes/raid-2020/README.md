# Raid 2020 – debug code in 0:01.71 (103 frames)

A tool-assisted speedrun made by AI agents (Claude) under human direction.

**Category: debug code.** Power-on to the ending, using a debug feature the
game itself offers, entered on the controllers. No Game Genie, RAM edits or
emulator tricks. TASVideos does not accept this category for publication.

**How:** The agents disassembled the ROM with R.O.B., an annotated 6502
disassembler ([github.com/sadovsky/rob](https://github.com/sadovsky/rob)), and
read the game's code to find the level skip in Color Dreams' engine (the same
switch as in Menace Beach): during the story text, A+B+Up on controller 1
with Up on controller 2 turns it on, and each B+Select moves to the next
scene. The game numbers its text screens alongside its levels, so seven
skips from the story land on the last text screen, the ending
("CONGRATULATIONS SHADOW!"), without playing a level. No inputs were played
or entered by a person.

## How the run works

1. **Start on the title (frame 10)** asks for a new game: `Level_Request`
   ($0500) = $80, the story text.
2. **The level-skip switch (frame 20).** A+B+Up held on pad 1 and Up on pad
   2, with B new on pad 1, sets `Debug_Enabled` ($05cf) to $ff.
   - It works during the story text, so no level has to load first.
   - That is why the movie uses both controllers.
3. **B+Select, seven times (frames 21-103, one every 13 frames).**
   `Pad_Select` ($fd7d) sets Level_Request to `Level` ($0501) + 1.
   - Its wrap rule (15 → $80, $8c → $80) is meant for the 14 levels. But
     the text screens are scenes $80 + n, so the same +1 steps through
     them: $81 to $86, then **$87, the ending text**.
   - Each press goes in as soon as the previous text scene has loaded.
4. Scene $87 is the text normally shown after Pitbull falls in level 14
   ("CONGRATULATIONS SHADOW!"). `NextAfterText_Table` ($a86d) sends it to
   the title after its 10-second wait. No level is played.

**Timing:** power-on to the last input (frame 103). The ending text is on
screen in full from frame 114.

**Compared to:** TASVideos lists no run of this game. We found no TAS of it in
YouTube titles either.
[speedrun.com](https://www.speedrun.com/raid_2020) has real-time runs.

**Verify it:** BizHawk 2.11.1 (checked), QuickNes core, default settings,
power-on start, controllers 1 and 2 · ROM: Raid 2020 (USA), SHA-1 38E3580D7750263495E0639C703C974D5F3B0074 (as BizHawk shows it) ·
Movie file: [raid-2020-debug.bk2](raid-2020-debug.bk2)
