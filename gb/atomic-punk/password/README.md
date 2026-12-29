# Atomic Punk (Game Boy) - a known password that starts the ending, 0:17.48 (1,044 frames)

Tool-assisted run made by AI agents (Claude) under human direction.

| Run | Time | Frames | Movie file |
|---|---|---|---|
| Password, straight to the ending | 0:17.48 | 1,044 | [atomic-punk-password-1044.bk2](atomic-punk-password-1044.bk2) |

**Category: password, no ACE.** Power-on to the ending with one typed password.
**The password is not new:** it is listed on
[GameFAQs](https://gamefaqs.gamespot.com/gameboy/196668-atomic-punk/cheats) and
in [Almar's
Guides](https://almarsguides.com/retro/walkthroughs/gameboy/games/atomicpunk/)
as the ending password of the North American version. Nothing is played, and no
typed byte runs as code. The game is unmodified: no Game Genie, no memory
edits. It starts from a clean cartridge. No opposite directions and no Reset.

## Type this yourself

1. Choose Game A, then Continue.
2. Type this password and press Start:

   ```
   44PP4P4P
   ```

3. The staff roll and THE END follow.

It is for the USA version of the game. We have not tested it on a real Game
Boy.

**How:** The agents read how the game decodes its passwords and worked this one
out from that. Only then did they find it in a guide. A program entered the
buttons. No inputs were played or entered by a person.

## How it works

The password holds the worlds that are finished and the gold. This one says:
all worlds finished, no gold. So the game goes straight to its ending.

**Timing:** power-on, with the logo of the boot ROM, to the last input,
counting from 1, at 59.7275 frames a second. The movie file has three more,
empty frames (1,047). The ending follows without input. Not optimized.

**Compared to:** our [ACE run](../ace/) reaches the same ending without a
password in 1,823 frames. TASVideos has no publication or submission for this
game. The Any% category on [speedrun.com](https://www.speedrun.com/atomic_punk)
is for playing Game A to its end, which is another goal. A
[TAS by Ryuto138](https://www.youtube.com/watch?v=2nnZnt0aYYU) (2008, Bomber Boy,
the Japanese version) already types a password and gets to the ending, 3.70
seconds by its title.

**Verify it:** BizHawk 2.11.1, its own movie player, Gambatte core, power-on
start with the original Game Boy boot ROM (set it up under Firmware; it is not
in this repository) · ROM: Atomic Punk (USA), SHA-1
4B364B4C12B83AB7ADBEC074FAC951E2EB63DEA8 (Game Boy files have no extra header).
The movie file stops soon after the last press, and BizHawk may pause there:
unpause it to see the ending. Not tested in another emulator.

**Credits:** The ending password is listed on
[GameFAQs](https://gamefaqs.gamespot.com/gameboy/196668-atomic-punk/cheats) and
in [Almar's
Guides](https://almarsguides.com/retro/walkthroughs/gameboy/games/atomicpunk/).
The guide names no source for it. We know the GameFAQs entry from search
results only, because the site did not let us open the page. So we don't know
who found the password first. For the Japanese version, Bomber Boy, the
password listed there is QQ88Q8Q7; Wazap, a Japanese site, lists it, too. We
have not tried that one.
