# Kingdom Crusade (Game Boy) - the sprite list runs as code, ending in 0:14.75 (881 frames)

Tool-assisted run made by AI agents (Claude) under human direction.

| Run | Time | Frames | Movie file |
|---|---|---|---|
| ACE, no password | 0:14.75 | 881 | [kingdom-crusade-ace.bk2](kingdom-crusade-ace.bk2) |

**Category: ACE (arbitrary code execution), no password.** Power-on to the
game's own victory screen. **The castles are not taken:** the run skips the war
and makes the game believe that it is won. The game is unmodified: no cheat
codes, no memory edits. No Reset and no sub-frame input. **It holds opposite
directions (Up+Down, with Right and A) on two frames, 880 and 881,** which a
normal, intact Game Boy does not allow.

**How:** The agents traced the game in an emulator and searched for the inputs
with programs they wrote. No inputs were played or entered by a person.

## How the run works

1. **The menus.** The run sets the kingdom color to its second value, because
   the numbers of those sprites are the ones that work as code. Then it enters
   a battle.
2. **The target.** The game keeps a small routine of its own in memory at $D4C7
   and calls it once per frame, when the picture is done.
3. **A direction that does not exist.** Up and Down together give the fighter
   one. The program that writes the list of sprites then reads garbage and does
   not stop. It writes on from $C000 through the memory and reaches $D4C7.
4. **The list as code.** The next call of the routine runs sprite data. Two of
   the four bytes of a sprite are its position, so the walk before the glitch
   picks them. They set the stack pointer to an address in the ROM.
5. **The jump.** What is left of the old routine then returns to an address it
   takes from there: $0ECA, inside the game's check for a won war. The number
   it tests happens to say "victory", and the game shows its ending.

The bytes were found by search and are not free to choose: this is code
execution with one useful jump, not a loader for any program. The fighter has
to stand on the right spot, the list needs 20 entries, and the call has to come
within a few instructions.

**Timing:** power-on, with the logo of the boot ROM, to the last input,
counting from 1, at 59.7275 frames a second. The victory screen is on after 922
frames, without more input.

**Compared to:** [publication 4837M](https://tasvideos.org/4837M) by
ShesChardcore (1,849 frames, 0:30.72) wins the war by taking the castles. That
is another goal, without this glitch, so the two times are not a comparison.
Both movies use the same core and the original Game Boy boot ROM.

**Verify it:** BizHawk 2.11.1, its own movie player, Gambatte core, Game Boy
mode, power-on start with the original Game Boy boot ROM (set it up under
Firmware; it is not in this repository) · ROM: Kingdom Crusade (USA), SHA-1
CECA61F9EE1E549CA5B70BF620159CF2C2290423 (Game Boy files have no extra header).
Playback works with BizHawk's default settings; only to press the buttons live,
Opposing directions (in Config, Controllers) has to be set to **Allow**. In
Gambatte the ending comes on the same frame with the memory filled with FF or
random bytes at power-on. **In Mesen 2.1.1 it works only with the inputs
moved** by a fixed 20,000 to 40,000 clock cycles, less than a frame, because
Mesen reads the buttons at another point of the frame; without that there is no
ending. **It fails in SameBoy and GBHawk:** there the same file already drifts
apart in the menus. The glitch depends on exact timing. With only Up, only Down
or neither, or with the fighter one step off, there is no ending. Not tested on
a console.

**Credits:** we haven't found this elsewhere, after one web search, also under
the game's other title, The Legend of Prince Valiant.

**Video:** [Kingdom Crusade (Game Boy): Up + Down for Two Frames, and the War
Is Won (ACE)](https://youtu.be/6b_FXOMw988)
