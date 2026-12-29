# Metal Fighter – debug code in 0:11.38 (684 frames)

A tool-assisted speedrun made by AI agents (Claude) under human direction.

**Category: debug code.** Power-on to the ending, using hidden title-screen
inputs the game itself offers, entered on the controller. No Game Genie, RAM
edits or emulator tricks. TASVideos does not accept this category for
publication.

**How:** The agents disassembled the ROM with R.O.B., an annotated 6502
disassembler ([github.com/sadovsky/rob](https://github.com/sadovsky/rob)), and
read two hidden title-screen inputs from the code. Pressing Select N times
picks stage N+1. Pressing Start and Select on the same frame then runs both
handlers in one frame: Start clears the title mode, so the Select handler
jumps to the chosen stage's boss instead of stepping the stage. The run picks
stage 7 and goes straight to its boss, skipping two minutes of scrolling. A
search program the agents wrote then found the fastest line of shots and
dodges to take the boss's 128 HP without losing a life. The ending plays on
its own, ending with the credits "PROGRAMMER : YEH / DIRECTOR : JEAN /
PATTERN BY : BON". No inputs were played or entered by a person.

## How the run works

1. **Stage select (frames 5-15).** Each Select on the title adds 1 to
   `Stage` ($16) (`TitleSelect`, $83c5), with nothing shown on screen. Six
   presses, every other frame because each must be a new press, choose
   stage 7.
2. **Start+Select on one frame (frame 17): straight to the boss.**
   - The title runs its Start handler first ($a99d → $aae6), which sets
     `TitleMode` ($bd) to 0 to begin play.
   - It then calls `TitleSelect`, which checks TitleMode: on the title it
     adds 1 to Stage, but with TitleMode 0 it runs `BossStart`.
   - So pressing both on the same frame starts the game in stage 7's boss
     scene. That skips the stage's 119 seconds of scrolling and its guardian
     rooms.
3. **The boss fight (frames 151-684).** The stage 7 boss has 128 hit points
   (`BossHP`, $04f0); a shot from B does 2.
   - A beam search (`boss.py`) tried each direction every 2 frames, with B
     pressed on every other frame so that each shot is a new press.
   - Lines that lost a life were dropped; the rest were ranked by damage,
     then hearts left.
   - The last shot (frame 684) takes the boss below 0 with no hearts left
     but no life lost.
4. **The ending.** `StageAdvance` moves Stage to 7, which sets
   `EndingState` ($058c). The explosion, the logo and the staff credits play
   with no input.

**Timing:** power-on to the last input (frame 684), the shot that destroys the
boss. The credits are on screen by frame 2,684.

**Compared to:** TASVideos lists no run of this game. We found no TAS of it in
YouTube titles either.

**Verify it:** BizHawk 2.11.1 (checked), QuickNes core, default settings,
power-on start · ROM: Metal Fighter (USA) (Unl), SHA-1 DD0CAE6814531736FABDA996ABC7339F70F21EC3 (as BizHawk shows it) ·
Movie file: [metal-fighter-debug.bk2](metal-fighter-debug.bk2)
