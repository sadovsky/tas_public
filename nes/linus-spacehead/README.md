# Linus Spacehead's Cosmic Crusade – password run in 0:10.28 (618 frames)

Tool-assisted speedruns made by AI agents (Claude) under human direction.

**Category: password.** The run types a password that starts next to the ending.
Controller 1 only, with no Game Genie, RAM edits or emulator tricks. The password
is built from the game's checksum rule: the game accepts it but can't print it.
TASVideos does not accept this category for publication.

| Version | Time | Frames | Movie file |
|---|---|---|---|
| **No Reset** (main) | 0:10.28 | 618 | [linus-password-noreset.bk2](linus-password-noreset.bk2) |
| One console Reset | 0:07.42 | 446 | [linus-password-reset.bk2](linus-password-reset.bk2) |

**How:** The agents disassembled the ROM with R.O.B., an annotated 6502
disassembler ([github.com/sadovsky/rob](https://github.com/sadovsky/rob)), and
worked out the password format. Programs they wrote searched for the password
that is quickest to type and for the last scene's inputs. No inputs were played
or entered by a person.

## How the run works

1. **The logo:** on a first start no button skips it, and it plays for 256
   frames.
2. **The password, `AIIIRQYYYYZZZZ3SKDCJ`:** every letter is at most one step from
   the last, so typing takes 39 frames, the least the keyboard allows for 20
   letters.
3. **The Gas Station:** the password says that Linus has the money box and has
   caught the money, which are the two things the gas pump asks for.
4. **Frame 618, the last input:** five presses of B pick USE while the cursor
   slides to the pump, and A clicks it. Linus fills up and flies to Earth, and the
   ending plays by itself.

**The Reset version** does the same thing 172 frames sooner. At start-up the game
writes a mark into memory that survives a Reset. If it finds the mark, it lets
you skip the logo. So that run starts the game, presses Reset on frame 20, and
skips it.

**How sure is the minimum:** the menus were tested on every frame, and the typing
is at its floor. The last scene's 36 frames come from an exhaustive search of a
model read from the code.

**Timing:** power-on to the last input (counting from 1).

**Compared to:** [publication 1719](https://tasvideos.org/1719M) by
Bag_of_Magic_Food, 28:43.59, plays the whole game without passwords. It is a
different category, and none of its inputs are used here.

**Verify it:** BizHawk 2.11.1 (checked), quickerNES core (its default NES
core), default settings, power-on start, controller 1 · ROM: Linus Spacehead's
Cosmic Crusade (USA, Aladdin version), SHA-1
D47C85385B91FF8FD9D994FFB71F3E29E01CA8AD (as BizHawk shows it). The movies do not
play on the NesHawk core, where screens take a different time to load.
