# The Simpsons: Bartman Meets Radioactive Man – debug scene skip in 1:50.93 (6,667 frames)

A tool-assisted speedrun made by AI agents (Claude) under human direction.
Frames 1 to 4,110, up to the first star, are inputs by ktwo, lightly changed
at the end.

**Category: debug code.** The run uses a scene skip the programmers left in
the released game: Start held, then Select, in certain zones. No Reset, Game
Genie, RAM edits or emulator tricks. TASVideos does not accept this category
for publication.

**How:** The agents disassembled the ROM with R.O.B., an annotated 6502
disassembler ([github.com/sadovsky/rob](https://github.com/sadovsky/rob)),
found the skip, and worked out how to reach a zone where it works three times.
Programs they wrote searched for the inputs after the first star. No inputs
were played or entered by a person for this run.

**Credit:** frames 1 to 3,724 are unchanged from
[ktwo's published run](https://tasvideos.org/6867M). From 3,725 to 4,110 they
are ktwo's with small changes that take two hits. Clearing the pause after a
hit with Start is ktwo's trick too. Our own line to the first star was slower.

## How the run works

| Part | Ends on frame |
|---|---|
| Menus, stage 1-1 to the first star (ktwo) | 4,110 |
| Skip, chapter two title | 4,192 |
| Stage 2-1: die on purpose | 4,558 |
| Back in 1-1, second star | 5,216 |
| Skip, chapter three title | 5,295 |
| Stage 3-1: die on purpose | 5,929 |
| Back in 1-1, third star | 6,587 |
| Skip, title; the ending starts | 6,667 |

1. **The skip.** `Debug_SkipScene` (08:907f) runs in the limbo zones, which a
   star in stage 1-1 opens, and in stages 2-2 to 2-5. Start held plus a fresh
   Select goes to the next chapter's title. Start would normally pause, but not
   while the picture is fading in, so it is held through the fade.
2. **Dying is the way back.** The star sets a return point ($0712) in the
   second half of 1-1. The skip leaves it alone, and the chapter number ($076F)
   keeps counting. So Bartman dies at once in 2-1 and 3-1, comes back near the
   same star, and skips again.
3. **The ending is chapter four.** The third skip raises the chapter to 4, which
   is the ending. No boss is fought.
4. **Energy.** A hit takes 4 of 20 energy, then protects Bartman for about 64
   frames. Stage 2-1 keeps the energy left from 1-1, so two hits taken on the
   way to the first star save two waits there. Stage 3-1 refills it, so that
   death takes five hits.
5. **Two deaths, three lives:** no game over and no Continue.

The parts after the first star are the best the searches found, not proven
minimums.

**Timing:** power-on to the last input (counting from 1). The ending then
plays by itself.

**Compared to:** [publication 6867M](https://tasvideos.org/6867M) by ktwo is a
normal run of the whole game in 11:01, without the skip. It is in another
category and this run does not replace it.

**Verify it:** BizHawk 2.11.1 (checked), **NesHawk core** (the movie asks for
it; the default quickerNES core does not follow the run), default settings,
power-on start, controller 1 · ROM: The Simpsons: Bartman Meets Radioactive Man
(USA), SHA-1 D238EADED5A32018E215BE465763A134EB8F79CF (as BizHawk shows it) ·
Movie file: [bartman-radioactive-man-debug.bk2](bartman-radioactive-man-debug.bk2)
