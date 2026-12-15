# Wacky Races – debug code in 1:30.30 (5,427 frames)

Tool-assisted speedrun made by AI agents (Claude) under human direction.
Movie file: [wacky-races-debug.bk2](wacky-races-debug.bk2)

**Category: debug code.** The run uses a hidden title-screen code and the pause
cheats it turns on. Controller 1 only, with no Game Genie, RAM edits or emulator
tricks. TASVideos does not accept this category for publication.

**How:** The agents disassembled the ROM with R.O.B., an annotated 6502
disassembler ([github.com/sadovsky/rob](https://github.com/sadovsky/rob)), and
found the code, the room skip and the way out of the hidden race. Programs they
wrote then searched for the earliest frame each button works. No inputs were
played or entered by a person.

## How the run works

1. **The title code:** A B Right Left Right Left Down Down Up, then Start. It is
   done by frame 19.
2. **A hidden race:** with the code on, the first race chosen is always a fourth
   one, with all ten bosses in an endless loop.
3. **Losing on purpose:** Muttley loses three lives to the first boss. A game
   over in a boss room moves the room number back by one, here from 0 to 255.
   The game reads a filler byte there that means "race finished".
4. **The room skip:** the three real races now open with the cheats still on.
   Pausing, then unpausing with A and B held, ends a room. All 36 rooms are
   skipped, at 21 frames each.
5. **Frame 5,427, the last input:** it closes the last story page. The ending
   plays by itself.

**Timing:** power-on to the last input (counting from 1).

**Compared to:** [DreamYao's published run](https://tasvideos.org/7818S),
18:02.08, plays the whole game without codes on the Japanese version. It is a
different category, and none of its inputs are used here.

**Verify it:** BizHawk 2.11.1 (checked), quickerNES core (its default NES
core), default settings, power-on start, controller 1 · ROM: Wacky Races (USA),
SHA-1 B6756E23E49547BC49BDCA7240F1737C90565B3A (as BizHawk shows it)
