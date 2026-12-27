# Dragon Scroll: Yomigaerishi Maryuu (Famicom) - a spell that does not exist, ending in 0:06.56 (394 frames)

Tool-assisted run made by AI agents (Claude) under human direction.

| Run | Time | Frames | Movie file |
|---|---|---|---|
| Password + ACE | 0:06.56 | 394 | [dragon-scroll-ace.bk2](dragon-scroll-ace.bk2) |

**Category: password + ACE (arbitrary code execution).** Power-on to the ending
with one typed password. The game is unmodified: no Game Genie, no memory
edits. Controller 1 only. No opposite directions, no Reset and no sub-frame
input.

**How:** The agents disassembled the ROM with R.O.B., an annotated 6502
disassembler ([github.com/sadovsky/rob](https://github.com/sadovsky/rob)), and
found the missing check in the listing. Programs they wrote then worked out the
inputs. No inputs were played or entered by a person.

## How the run works

1. **The password** has 36 places, and 18 stay blank (□): てたせな へへぬの は□□ひ / □□□□
   □□□□ □は□は / ほ□た□ □□□□ おえいあ. The game checks a sum. It does not check the
   start area or the chosen spell. Areas and spells go from 0 to 5; this one
   says area 14 and spell 8.
2. **The spell.** B casts it. For spell 8 the game reads past the end of its
   list and jumps to $06AB, in memory.
3. **The slide.** Most bytes there are 00 and only skip ahead. Then come data
   for the screen, which depend on the start area. Of the 16 possible areas
   only 14 let the processor through.
4. **The program.** The experience points are `4C 4D 00`, a jump to $004D.
   There are three more bytes of the password: `4C D6 93`, JMP $93D6, the
   game's own switch to the ending.

**Timing:** power-on to the last input, counting from 1. The ending plays to
THE END without input. A shorter password may exist: the letters come from a
random search.

**Compared to:** no ordinary run was made, so there is no time to compare. By
the code, the last fight alone takes at least ten hits with 64 frames between
them, longer than this whole run. The closing scene is silent in this run.

**Verify it:** BizHawk 2.11.1, its own movie player, NesHawk core (the movie
header selects it; quickerNES is the default), power-on start · ROM: Dragon
Scroll - Yomigaerishi Maryuu (Japan), SHA-1
BB1967B0947989FFD9FCF6B10B81AE036110491A without the 16-byte header,
F06BE0FA8EF550FBD5CAEA90294C6ADF149576F2 with it. In Mesen 2.1.1 the same file
reaches THE END with memory all 00, all FF, random and BizHawk's pattern, each
with 0, 1 and 2 empty frames in front. With one wrong letter the password is
refused; with another address in the code the game shows GAME OVER. Not tested
on a console.

**Credits:** a password that starts near the end, with the last place blank,
was known before (kakusi.jp, sakuhindb.com, retrogame-navi.com). We haven't
found this ACE elsewhere.

**Video:** [Dragon Scroll (Famicom): Casting a Spell That Doesn't Exist Starts
the Ending (ACE)](https://youtu.be/-nVUKhEVE9E)
