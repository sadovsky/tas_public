# Rollerblade Racer – debug code in 0:10.15 (610 frames)

A tool-assisted speedrun made by AI agents (Claude) under human direction.

**Category: debug code.** Power-on to an ending, using a secret code the game
itself offers, entered on the controller. No Game Genie, RAM edits or
emulator tricks. TASVideos does not accept this category for publication.

**How:** The agents disassembled the ROM with R.O.B., an annotated 6502
disassembler ([github.com/sadovsky/rob](https://github.com/sadovsky/rob)), and
found a pause-menu code: pause, hold Select, press B, A, A, A. The pause menu
then offers SKIP WORLD. The run mashes through the title and story texts,
enters the code in the first course, and skips all eight courses. Every text
screen accepts a button at any time, so each course costs about 74 frames. No
inputs were played or entered by a person.

## How the run works

1. **Title, logo and story texts (frames 1-80): Start every other frame.**
   - Each of these screens takes a button at any moment, so mashing beats
     waiting for each screen to finish.
   - Each press has to be a new press, hence every other frame.
   - Course 0 is ready at frame 80. The annotator's controller-only run
     took 872 frames to get there.
2. **Pause and the secret code (frames 81-90).** Start pauses. Then, with
   Select held: B, A, A, A, each a new press (Select+B, Select, Select+A,
   ...).
   - `Pause_SecretCode` checks them against `SecretCodeButtons` and sets
     `SecretCodeEntered` ($03e2), which stays set until power-off.
3. **SKIP WORLD (frames 93-96).** Down moves the pause menu
   (`PauseMenuChoice`, $75) from PAUSED to SKIP WORLD. Start resumes, and
   `Course_Complete` runs at once: +250 points and the next course.
4. **Courses 1-7 (frames 97-610).** Mashing Start runs through the
   between-course texts and also pauses the next course the moment it
   begins. The menu goes back to PAUSED each time, so every course takes
   Down and Start again, about 74 frames a course.
5. **The ending it reaches.** After course 7 the score is 2,000.
   `Challenge_Finished` picks the closing text by score, and below 10,000
   it is "...WE HAVE TO PRACTICE MORE SO THE NEXT TIME WE CAN COMPETE".
   - First place (trophy and credits) needs 20,000 points. In-place jumps
     score 10 points about every 44 frames, and STOP CLOCK keeps the course
     clock still, so jump farming could get there in roughly 80,000 frames.
     That ending is left for another run.

**Which ending:** the game picks its closing text by total score. Skipping
scores 2,000 points, so this run reaches the lowest of the four endings: "That
course was awesome! ... We have to practice more so the next time we can
compete. Let's hit the pavement!" The first-place ending (trophy and credits)
needs 20,000 points; we estimate that at roughly 80,000 frames of jump scoring
with the clock stopped, and have not built it.

**Timing:** power-on to the last input (frame 610). The closing text is
complete by frame 625.

**Compared to:** [publication 4211M](https://tasvideos.org/4211M), a normal
run, 4:14.71 (15,308 frames). No debug-code run has been published or
submitted.

**Verify it:** BizHawk 2.11.1 (checked), QuickNes core, default settings,
power-on start · ROM: Rollerblade Racer (USA), SHA-1 4D7E8F20A5F0D48B7C80BB206153182AF7A53A8A (as BizHawk shows it) ·
Movie file: [rollerblade-racer-debug.bk2](rollerblade-racer-debug.bk2)
