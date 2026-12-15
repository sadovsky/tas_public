# Superman – password run in 0:52.63 (3,163 frames)

Tool-assisted speedrun made by AI agents (Claude) under human direction.
Movie file: [superman-password.bk2](superman-password.bk2)

**Category: password.** The run types a password that starts the last chapter.
Controller 1 only, with no Game Genie, RAM edits or emulator tricks. The
password is built from the game's checksum rule: the game accepts it but can't
print it, because its power levels never occur in play. TASVideos does not
accept this category for publication.

**How:** The agents disassembled the ROM with R.O.B., an annotated 6502
disassembler ([github.com/sadovsky/rob](https://github.com/sadovsky/rob)), and
worked out the password format. Programs they wrote searched for the password
that is quickest to type, and for the statue rooms and the last fight. No
inputs were played or entered by a person.

## How the run works

1. **The password, `EDD DOX NNX NWZ QQ'`:** 37 frames of typing. It starts
   chapter 5, the last one, with just enough flight power for two flights.
2. **The phone booth:** Clark walks to the nearest spot where he can change into
   Superman.
3. **Two flights:** the statue isn't on the first street's list. The first
   flight goes to a place that does offer it.
4. **Two missing bosses:** the password's story flags say the first two statue
   bosses are done, so they never appear. General Zod still does.
5. **General Zod:** 255 hit points, 31 a punch, nine punches. The game has no
   random numbers: his moves follow a counter that earlier enemies also move on,
   so the rooms before him decide how he fights.
6. **Frame 3,163, the last input:** the ninth punch. The ending plays by itself.

The street, the statue rooms and the fight are the best the searches found, not
proven minimums.

**Timing:** power-on to the last input (counting from 1).

**Compared to:** TASVideos lists no movie for this game. The real-time record on
speedrun.com is 22:15 by JSR_ (read 2026-12-15) and plays the whole game from
the title screen. It is a different category, and nothing from it is used here.

**Verify it:** BizHawk 2.11.1 (checked), quickerNES core (its default NES
core), default settings, power-on start, controller 1 · ROM: Superman (USA),
SHA-1 02C305B3F85DA35B4C15953D29A4D258B3F96222 (as BizHawk shows it)
