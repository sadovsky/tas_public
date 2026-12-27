# Vegas Dream - a typed message with $99,999,999, ending in 0:51.30 (3,083 frames)

Tool-assisted run made by AI agents (Claude) under human direction.

| Run | Time | Frames | Movie file |
|---|---|---|---|
| Password | 0:51.30 | 3,083 | [vegas-dream-password.bk2](vegas-dream-password.bk2) |

**Category: password.** Power-on to the ending and the credits with one typed
message. No code from memory runs, and nothing glitches. The game is
unmodified: no Game Genie, no memory edits. Controller 1 only. No opposite
directions, no Reset and no sub-frame input.

**How:** The agents disassembled the ROM with R.O.B., an annotated 6502
disassembler ([github.com/sadovsky/rob](https://github.com/sadovsky/rob)), and
worked out the password format from the listing. Programs they wrote then built
the password and the inputs. No inputs were played or entered by a person.

## How the run works

1. **The message `G050MF9T7KUJQF9T7MCPJ6CP7B`** (CONTINUE) holds a name and the
   money of each player. One sum is the only protection, and the money is not
   checked. This one sets $99,999,999 for a player named AB.
2. **One round.** The game ends when a player has $10,000,000 or more, and it
   looks at the end of a round. The run chooses blackjack and passes the
   opening hand.
3. **The ending** starts at about frame 1,940. The rest of the input turns its
   pages.

**Timing:** power-on to the last input, counting from 1. The movie has 17 empty
frames at the end. Not optimized.

**Compared to:** **a run without a password is faster:** [publication
7331M](https://tasvideos.org/7331M) by ninespaces, 2,945 frames, wins the money
at Keno. This run shows what the message can hold.

**Verify it:** BizHawk 2.11.1, its own movie player, NesHawk core (the movie
header selects it; quickerNES is the default), power-on start · ROM: Vegas
Dream (USA), SHA-1 CEE869B39C4154723FEF6184053DD37A9211BC23 without the 16-byte
header, 4A0362C56711B6B78CB10ED2A149DBE13CC891EB with it. In a second emulator
core of ours (memory filled with 00, FF and 55) the result is the same. Not
tested on a console.

**Credits:** We haven't found such a message elsewhere. The game is also said
to have a built-in debug mode that plays the ending (The Cutting Room Floor);
we have not tried it.
