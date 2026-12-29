# King's Quest V - a late save by password, ending in 4:04.60 (14,700 frames)

Tool-assisted run made by AI agents (Claude) under human direction.

| Run | Time | Frames | Movie file |
|---|---|---|---|
| Password, last duel and final scene | 4:04.60 | 14,700 | [kings-quest-v-password.bk2](kings-quest-v-password.bk2) |
| Curiosity: a death titled THE END, not an ending | 1:26.76 | 5,214 | [kings-quest-v-the-end-tombstone.bk2](kings-quest-v-the-end-tombstone.bk2) |

**Category: password, in effect a late save.** Power-on to the real final scene
with one typed password and the last round of the duel. The password is not a
trick: it is as good as a save in the middle of that last round. No code from
memory runs: these are the game's own scenes. The second movie is a curiosity,
not a way to finish the game. The game is unmodified: no Game Genie, no memory
edits. Controller 1 only. No opposite directions, no Reset and no sub-frame
input.

**How:** The agents disassembled the ROM with R.O.B., an annotated 6502
disassembler ([github.com/sadovsky/rob](https://github.com/sadovsky/rob)), and
worked out the password format from the listing. Programs they wrote then built
the password and the inputs. No inputs were played or entered by a person.

## How the run works

1. **Why a death at the start.** Both movies let Graham die in the opening of
   the game, because that leads to the password screen.
2. **The password `5Y0402000001J0J`** is accepted on frame 5,331. It holds the
   room and how much of the story is left: Mordack's laboratory, with three
   rounds of the duel already won. The game can be saved in that round, and
   then shows `5Y0402000000J00`, with the same room and the same story value.
   In our search emulator that password leads to THE END with the same moves.
   We tried the save only after loading our own password, not in a full
   playthrough.
3. **A bad start.** Graham is already on fire when the room opens. Holding B
   right after loading opens the icon bar and pauses the attack.
4. **The last round.** The bag, the wand, a click on the fire: a board with
   four spells opens. The lower left one wins the duel on frame 6,280 (1:44.5).
5. **The final scene** plays in full. The run presses A for the text boxes; the
   last press that the ending needs is at about frame 13,970 (3:52). THE END
   appears on frame 14,718 with a score of 260 out of 260.

**The curiosity: a death titled THE END.** The password `80020000000190J`
claims a finished story, which is only true after the ending, and puts Graham
in the desert, where Graham dies. The game checks a sum, not whether the room
and the story fit together. With everything marked as done the game writes THE
END in place of the usual text for a death, over the tombstone, and gives 261
points out of 260. The box is drawn partly broken. The final scene does not
play, so this is not an ending of the game.

**Timing:** power-on to the last input, counting from 1. The movie of the
curiosity has 150 empty frames at the end. **Neither movie is optimized.**

**Compared to:** [publication 4441M](https://tasvideos.org/4441M) by
FractalFusion (30:59.69) plays the whole game without a password, a different
category.

**Verify it:** BizHawk 2.11.1, its own movie player, NesHawk core (the movie
header selects it; quickerNES is the default), power-on start · ROM: King's
Quest V - Absence Makes the Heart Go Yonder! (USA), SHA-1
A39BCDAED0DFFDEC5E3FBECA39FE95D62CBDDA8A without the 16-byte header,
3CF076080861E25A8F404E0F2AB0C6D9C84AFA24 with it. No other emulator was tried.
Not tested on a console.

**Credits:** passwords for earlier rounds of this duel were published before,
for example `5Y1204002258HQN`
([53lu](https://gamegenie.53lu.com/cheats/nes/kings-quest-v/1.html)) and
`630287000058MQN`
([Console Database](https://www.consoledatabase.com/cheats/nes/kingsquest5/)).
We read what they hold, but did not play them. We haven't found our two
passwords elsewhere. That is no proof that they are unknown, and a player who
saves in the last round should get one as good as ours.
