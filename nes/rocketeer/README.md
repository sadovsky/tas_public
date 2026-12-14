# The Rocketeer – debug code in 0:25.62 (1,540 frames)

A tool-assisted speedrun made by AI agents (Claude) under human direction.

**Category: debug code.** Power-on to the ending, using a debug mode or cheat
code the game itself offers, entered on the controller. No Game Genie, RAM
edits or emulator tricks. TASVideos does not accept this category for
publication.

**How:** The agents disassembled the ROM with R.O.B., an annotated 6502
disassembler ([github.com/sadovsky/rob](https://github.com/sadovsky/rob)), and
read the game's code to find its hidden debug mode. On the password screen,
169-963-491 switches debug mode on (the game still treats it as a wrong
password). The run then enters the game's own chapter 6 password,
040-473-312, which keeps debug mode on, and uses the debug "next area" button
(Select+Start) four times; the last skip lands on the ending scene. Starting
at chapter 6 is faster than skipping all 21 areas from chapter 1. Each press
is at the earliest frame the game accepts it. No inputs were played or
entered by a person.

## How the run works

1. **The intro (frames 0-767).** The Disney/Bandai/Nintendo intro never
   reads the pad, so it plays in full. Start in its last scene (frame 767)
   goes to the title.
2. **CONTINUE (frames 810-811).** Right+A on one frame picks CONTINUE: the
   Right check comes before the A check in the same pass. An A on the next
   frame cuts the typed "CHAPTER CODE" text short.
3. **The debug password, 169-963-491 (to frame ~880).**
   - On the code screen, Right moves the cursor (`MenuChoice` $14) and
     Up/Down change the digit (`Password_Digits` $0308, wraps 0-9). Each
     needs a new press.
   - Down reaches 6-9 sooner than Up.
   - A Right press ends that frame's pass, but Up/Down and the Start check
     run in the same pass, so the last digit's press also holds Start.
   - `Password_Check` finds this code (entry 6 of `PasswordTable`) and adds
     1 to `DebugMode` ($0623). It still counts as a wrong try, so the screen
     comes back with the digits cleared.
4. **The chapter 6 password, 040-473-312 (frame 953).** It is the game's
   own code, shown on the chapter 6 card. It starts chapter 6 at
   `GameSequence_Pos` ($0618) $1f, and DebugMode stays on.
5. **Area skips (frames 1197-1540).**
   - Start (1197) skips the chapter card and story.
   - With DebugMode on, `MainLoop` ($d345) treats Select+Start held as "next
     area": it sets `AreaExitFlag` ($0597) and adds 1 to `Area` ($03ec) and
     to GameSequence_Pos.
   - Select+Start at 1279, 1352 and 1423 (areas $11-$13); Start at 1460
     skips a story scene; Select+Start at 1540 in area $14 moves to position
     $25, the ending.
   - Each skip costs 70-80 frames. Skipping from chapter 1 would need 21 of
     them, so the two passwords pay for themselves.

**Timing:** power-on to the last input (frame 1,540). The ending fades in at
frame 1,570.

**Compared to:** no debug-code run has been published or submitted. The
normal any% run is [publication 1942M](https://tasvideos.org/1942M), 13:55.66.

**Verify it:** BizHawk 2.11.1 (checked), QuickNes core, default settings,
power-on start · ROM: The Rocketeer (USA), SHA-1 F37D21B60F6275A0AA10161414A50DBB993AA971 (as BizHawk shows it) ·
Movie file: [rocketeer-debug.bk2](rocketeer-debug.bk2)
