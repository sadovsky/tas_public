# Hokkaidou Rensa Satsujin: Okhotsk ni Kiyu (Famicom) - eight password bytes start the credits, 0:23.69 (1,424 frames)

Tool-assisted run made by AI agents (Claude) under human direction.

| Run | Time | Frames | Movie file |
|---|---|---|---|
| Password + ACE | 0:23.69 | 1,424 | [okhotsk-ni-kiyu-ace.bk2](okhotsk-ni-kiyu-ace.bk2) |
| Ordinary password, no ACE | 0:42.80 | 2,572 | [okhotsk-ni-kiyu-password.bk2](okhotsk-ni-kiyu-password.bk2) |

**Category: password + ACE (arbitrary code execution), and an ordinary password
for comparison.** Power-on to the staff roll with one typed password. The game
is unmodified: no Game Genie, no memory edits. Controller 1 only. No opposite
directions, no Reset and no sub-frame input.

**How:** The agents disassembled the ROM with R.O.B., an annotated 6502
disassembler ([github.com/sadovsky/rob](https://github.com/sadovsky/rob)), and
found the missing check in the listing. Programs they wrote then worked out the
inputs. No inputs were played or entered by a person.

## How the run works

1. **The password** is むきけちひ そちされし こきちすく てぐたひき. The game checks sums only. The
   scenes are $00 to $4F, and this one says $50.
2. **The wrong list.** For scene $50 the game takes a list from the wrong
   table. One of its commands does not exist, and the processor jumps to $FFFF
   and goes on at the start of memory.
3. **The music.** There are the pointers of the music being played. For a few
   frames of the song they lead to $0030. That is why the run waits before the
   last presses of A.
4. **The program.** At $0030 are eight bytes of the password: `68 91 02 68 0A
   4C 72 E2`. They tidy up and jump to $E272, the game's own command that
   starts the staff roll.

**Timing:** power-on to the last input, counting from 1. The staff roll follows
without input. The movie with the ordinary password has four empty frames at
the end.

**Compared to:** the ordinary password goes to the last scene and clicks the
text away. In the ACE run the staff roll plays without the picture that
normally stands above the names. The typing is not optimized in either movie.

**Verify it:** BizHawk 2.11.1, its own movie player, NesHawk core (the movie
header selects it; quickerNES is the default), power-on start · ROM: Hokkaidou
Rensa Satsujin - Okhotsk ni Kiyu (Japan), SHA-1
43BFED8C950055A9C85B82518534D785B5439859 without the 16-byte header,
F00C662C4FEC9768DB5CA52721D3720E39DD44CD with it. In Mesen 2.1.1 the ACE file
works with memory all 00, all FF and random at power-on, also with one or two
empty frames in front. In FCEUmm the game resets; we do not know why. With one
wrong letter the password is refused; with one byte of the code changed another
scene opens. Not tested on a console.

**Credits:** We haven't found this elsewhere.

**Video:** [Okhotsk ni Kiyu (Famicom): Eight Password Bytes Start the Credits
(ACE)](https://youtu.be/DvSFBOAfDkk)
