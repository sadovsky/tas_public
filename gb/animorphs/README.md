# Animorphs (Game Boy Color) - a password that jumps to the ending, 0:32.43 (1,937 frames)

Tool-assisted run made by AI agents (Claude) under human direction.

| Run | Time | Frames | Movie file |
|---|---|---|---|
| Password, straight to the ending | 0:32.43 | 1,937 | [animorphs-password.bk2](animorphs-password.bk2) |

**Category: password (glitch).** Power-on to the ending with one typed
password. No mission is played. **The typed bytes become two return addresses,
one after the other, so the game runs its own code at places we chose; no typed
byte runs as an instruction.** That is why we list it with the password runs
and not with the ACE runs. The game is unmodified: no cheat codes, no memory
edits. No opposite directions, no Reset and no sub-frame input.

**Try it yourself:** choose CONTINUE, enter

```
120lt310
y010110y
```

and press A. Anybody can type this password: the timing does not matter. Then A
clicks through the text boxes.

**How:** The agents disassembled the ROM and read how the game decodes a
password. Programs they wrote then searched for the password and the inputs. No
inputs were played or entered by a person.

## How the run works

1. **The password** is 16 characters for 12 bytes: five animals with their
   health, a progress byte, and a byte that is key and sum. The game checks the
   sum and half of the progress byte. It does not check the numbers of the
   animals. It is accepted at about frame 1,447 (0:24.2).
2. **The wrong bank.** The game puts the five pairs on the stack and adds the
   animals one by one. This password says mission three, where the player has
   number 2, and its third animal has number 2 as well. When the fourth is
   added, the game takes that animal for the player and leaves early, without
   switching its own part of the ROM back in.
3. **Data as code.** The game goes on at the same address in the wrong part of
   the ROM. The bytes there are data of the mission. They do no harm and end in
   a return.
4. **Two returns.** The fourth pair, `37 7F`, is next on the stack and works as
   an address: $377F, the end of the routine for the list of animals. It turns
   the screen on and switches the right part of the ROM back in. Its return
   takes the last pair, `5B 33`: $5B33, the game's own jump to the ending.
5. **The ending.** The rest of the input, about 490 frames, clicks through its
   text boxes. The congratulations, the picture of the cast and the credits
   then run without input.

**Timing:** power-on to the last input, counting from 1, at 59.7275 frames a
second.

**Compared to:** the game has a fixed password of its own for a hidden fifth
mission. Typed in the same way it takes until frame 2,465, and the mission
still has to be played. TASVideos lists no movie for this game. On YouTube,
[Fizztastic](https://www.youtube.com/watch?v=k3Scsw79i60) has a TAS of the whole
game, 20:13.779 (72,496 frames, 2020). That is another goal.

**Verify it:** BizHawk 2.11.1, its own movie player, Gambatte core, Game Boy
Color mode, power-on start with the original Game Boy Color boot ROM (set it up
under Firmware; it is not in this repository) · ROM: Animorphs (USA), SHA-1
B3E5B34D5E97C49720861FABB6A29D557029279C (Game Boy files have no extra header).
The password also works in Mesen 2.1.1 with random memory at power-on, with the
input one frame earlier or later, and typed slowly. In our own Gambatte 40 of
40 tries with random pauses between the presses reached the ending. With the
last character one step off the password is refused; with animal 3 in place of
2 mission three starts and there is no ending. Not tested on a console.

**Credits:** the hidden fifth mission was found by others; a wiki talk page
describes that, and we know it only from a search result. We haven't found this
glitch elsewhere (one web search).

**Video:** [Animorphs (Game Boy Color): Type This Password and You Are at the
Ending](https://youtu.be/4R-BLe6rtZ4)
