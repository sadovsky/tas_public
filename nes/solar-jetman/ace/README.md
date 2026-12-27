# Solar Jetman - ten buttons that run as code, ending in 0:02.70 (162 frames)

Tool-assisted run made by AI agents (Claude) under human direction.

| Run | Time | Frames | Movie file |
|---|---|---|---|
| Password + ACE | 0:02.70 | 162 | [solar-jetman-ace.bk2](solar-jetman-ace.bk2) |

**Category: password + ACE (arbitrary code execution).** Power-on to the ending
with one password and one press on two controllers. The game is unmodified: no
Game Genie, no memory edits. **It holds opposite directions,** which a normal
controller does not allow: Up+Down on controller 1 on five frames and
Left+Right on controller 2 on two. It presses **Reset once**, on frame 3. No
sub-frame input.

**How:** The agents disassembled the ROM with R.O.B., an annotated 6502
disassembler ([github.com/sadovsky/rob](https://github.com/sadovsky/rob)), and
found the missing check in the listing. Programs they wrote then worked out the
inputs. No inputs were played or entered by a person.

## How the run works

1. **Reset** on frame 3 skips the legal screen.
2. **The password `BBWWBBBBBBBB`** says level 52. No such level exists, and the
   game does not check. Loading it copies other data over memory, also over the
   address the game jumps to on every frame. That becomes $0000.
3. **Memory as code.** The game now runs its own variables. One of them
   switches the ROM bank.
4. **The buttons.** Then come the bytes of the controllers: `6C E7 A4`, JMP
   ($A4E7). In one bank that leads to the end of memory and around to $0000
   again. On the second lap another bank is in, and the same jump leads to the
   game's own ending.
5. **The ending** picture and the credits follow; the message for beating the
   last enemy is skipped.

**Timing:** power-on to the last input, counting from 1. The ending follows
without input.

**Compared to:** [publication 7461M](https://tasvideos.org/7461M) by ChucJo is
a "game end glitch" run without a password, a different category.

**Verify it:** BizHawk 2.11.1, its own movie player, NesHawk core (the movie
header selects it; quickerNES is the default), power-on start · ROM: Solar
Jetman: Hunt for the Golden Warpship (USA), SHA-1
CAA4D1AB710BD766F8505EF24F5702DAC6E988AF without the 16-byte header,
872B91A2F7A2F635061EF43F79E7F7E9F59F5C50 with it. Playback works with BizHawk's
default settings; only to press the buttons live, Opposing directions (in
Config, Controllers) has to be set to **Allow**. In FCEUmm, set to allow
opposite directions, a script played the same route with Reset one frame later,
and the ending came there too. Without the ten buttons, or with them one frame
late, there is no ending. Not tested on a console.

**Credits:** ChucJo's 7461M showed that this game can be made to run its memory
as code and jump to the ending. The Reset trick is from there too. That the
game takes odd passwords has been known for a long time (GameFAQs, Bisqwit's
page about NES passwords). We have not found this password route elsewhere.

**Video:** [Beating Solar Jetman in 2.7 Seconds: Ten Buttons That Are a Program
(ACE, NES)](https://youtu.be/eWlqGQCWfR8)
