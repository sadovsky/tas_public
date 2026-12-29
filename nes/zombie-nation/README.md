# Zombie Nation – any% (no resets, no debug menu) in 17:32.63 (63,262 frames)

A tool-assisted speedrun made by AI agents (Claude) under human direction.

**How:** The agents disassembled the ROM with R.O.B., an annotated 6502
disassembler ([github.com/sadovsky/rob](https://github.com/sadovsky/rob)), and
read the game's code to understand energy, boss hit points and how the bosses' parts take damage. They then wrote their own
search programs to find the inputs. No inputs were played or entered by a
person.

## How the run works

1. **Boot (frames 0-632).**
   - The copyright screen can't be skipped: play reaches the intro at frame
     276 whatever is pressed.
   - The intro skips on any held button, and Start works on the title. The
     map takes Start only after its own wait.
   - A breadth-first search over {nothing, A, Start}, merging equal RAM
     states, found the map at frame 459 and the first play frame at 632.
   - Round I is the default cursor. Only the first round is chosen: after
     each boss, `L_ee17` picks the next uncleared round in the order I, II,
     III, IV, then the final area. All rounds are played either way, so
     picking another start would only cost cursor frames.
2. **The scrolling areas (seven of them, about 49,800 frames).**
   - `Scroll_Advance` ($e1d8) adds `Scroll_Speed` ($93) = 8 (half a pixel)
     every frame until the scroll ($77) reaches $f0. Then `AreaEnd_Timer`
     ($98) runs 200 frames.
   - The speed comes from a table and nothing the player does changes it, so
     each area is fixed at 7,674 frames (7,168 for the three that start
     further in). No lag frames were seen.
   - In these areas the run only has to survive. A beam search (`bot.py`)
     holds one action for several frames, merges lines with equal RAM, keeps
     lines spread over screen positions, and scores scroll, `Energy` ($17)
     and distance from the left edge (X below $15 means crushed).
   - B held fires automatically: `$37` = $40 masks held B into the fire
     bits. Shots are limited to one per channel, two channels, every 13
     frames.
   - Energy carries over between areas; it is only refilled at a new game or
     a continue.
   - The random number ($c8/$c9) steps once per game frame. Enemies
     therefore follow the frame count, and each segment was searched on top
     of the ones before it.
3. **Bosses.** EASY (the default) gives bosses 30 hit points instead of 40.
   - **Boss 1, the Statue of Liberty** (frames 16,527-17,346): it counts
     shots that reach its outline in $7c and needs 121. At 2 shots per 13
     frames that is at least ~790 frames; the run takes 819.
     - Touching it halves energy every frame. That never kills, but it would
       start Round II at 0 energy, so the search stays off it.
   - **Boss 2** (frames 33,714-33,952): each hit takes one off
     `Scroll_Speed` ($93), which holds a boss's hit points in boss areas.
   - After a boss dies, `AreaEnd_Timer` counts 20 steps, one every 16 frames
     when an explosion slot is free: about 320 frames that can't be cut. The
     round-clear screen then takes any held button.
4. **Round III's last area (frames 49,286-54,067).**
   - Area $18 runs its own speed script, which ends in a back-and-forth loop
     and never reaches the end of the scroll.
   - The area ends only when one of its actors is in state $86, which sets
     `Scroll_Speed` to 0 (`$eccb`). The $86 comes from the area's boss actor
     (state $c2, 50 hit points in $03b5,X).
   - A shot takes 1 hit point. While the head's center is within 16 px of
     the actor, it loses 1 hit point every frame (`$aa9f`), and the head
     loses 4 energy a frame.
   - So the run rams it: it appears around frame 53,410 and dies at 53,801.
     The first run shot it instead, which was about 830 frames slower.
   - The search kept energy at 40 or more (42 left), so the Round IV boss
     could be fought safely. A lower floor (15) was faster here but slower
     overall.
5. **Boss 4** (frames 61,598-62,163): it ends when its four parts
   ($05a8-$05ab) have all been destroyed. Boss searches score damage, then
   energy, then points. Seeds gave between 954 and 2,119 frames; the run
   uses the best, and finishes with 4 energy.
6. **Final boss** (frames 62,632-62,885): 30 hit points in $93 again. With
   4 energy, any hit could kill, so the search avoids nearly all damage.
   - `Stages_Cleared` ($0113) reaches $1f, and the ending starts at frame
     63,261. The last input is frame 63,262.

**Timing:** power-on to the last input; the ending follows.

**Compared to:** a [TAS of the Japanese version](https://www.youtube.com/watch?v=oGRcvBgUVqw),
Abarenbou Tengu, 17:28.69. It was first on Niconico (sm20966126, since deleted); a
[copy](https://www.youtube.com/watch?v=3nhUI58XW8k) gives 63,025 frames, 237 fewer
than our movie. But the two movies stop at different moments. The other one stops
while the last boss still stands, and its ending appears at 17:36.9 by the clock in the
video. Ours appears at 17:32.7, because our last 409 frames of input change nothing.
Without them the movie has **62,853 frames (17:25.83)** and reaches the same ending:
[zombie-nation-62853.bk2](zombie-nation-62853.bk2), checked in BizHawk 2.11.1. The
copies don't name the author, and we don't know the difficulty setting. The versions
may differ in speed. TASVideos has no submission for any version.

**Verify it:** BizHawk 2.11.1 (checked), QuickNes core, default settings,
power-on start · ROM: Zombie Nation (USA), SHA-1 F060DEE9D67471D3BFB78CBA3C5BAEE881085244 (as BizHawk shows it) ·
Movie file: [zombie-nation.bk2](zombie-nation.bk2)

## Debug code category: 0:09.52 (572 frames)

**Category: debug code.** Power-on to the ending, using a hidden feature the
game itself offers, entered on the controller and the console's Reset
button. No Game Genie, RAM edits or emulator tricks. TASVideos does not
accept this category for publication.

The game counts warm resets (only once its boot marker is in RAM, and only
if they are at least 4 frames apart). After 25 resets, holding A skips the
intro, the title code Up, Up, Down, Down, Left, Right, Left, Right unlocks
SPECIAL ROUND SELECT, and Up+Start on one frame wraps the cursor to ENDING
and picks it. The White House ending picture shows at frame 643.

### How the run works

1. **25 resets (frames 5-101).** `Reset` ($fd2a) clears RAM except
   $0100-$011f.
   - On every boot, `Boot` adds 1 to `Reset_Count` ($010f), but only if
     `Boot_Signature` ($0100) already holds 'Prg.K_Hiramatsu'.
   - That boot marker is written by the power-on boot, so only warm resets
     count.
   - The first Reset is on frame 5, and the rest follow every 4 frames. A
     reset sooner than 4 frames after the last one comes before Boot has
     counted it.
2. **Copyright and intro.** The copyright screen can't be skipped. Holding
   A through the intro skips it (one press does not). The title shows on
   frame 554.
3. **The title code (frames 557-566).** Up, Up, Down, Down, Left, Right,
   Left, Right, each a new press.
   - Repeated directions need a free frame between them.
   - `Code_History` ($05d0) keeps the last eight presses, and `Code_Check`
     sets `Cheat_Flag` ($d3) to $ff.
4. **Start (frame 568).** With Reset_Count at $19 (25), `Special_Unlock`
   copies Cheat_Flag into `Special_Mode` ($0539). The map shows SPECIAL
   ROUND SELECT (ROUND 1, BOSS 1, EDIT MODE, ENDING).
5. **Up+Start on one frame (frame 572).** Up wraps `Map_Cursor` from ROUND
   1 to ENDING, and Start in the same frame stores 5 in Special_Mode.
   `Area_Start` then enters sub-mode 5, the ending: the same sub-mode the
   game starts when Stages_Cleared reaches $1f. It begins at frame 639.

**Timing:** power-on to the last input (frame 572).

**Compared to:** nothing published or submitted.

**Verify it:** as above (BizHawk 2.11.1, checked; QuickNes; same ROM). The
movie presses Reset 25 times · Movie file: [zombie-nation-debug.bk2](zombie-nation-debug.bk2)
