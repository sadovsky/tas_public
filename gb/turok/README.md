# Turok: Battle of the Bionosaurs (Game Boy) – password run in 1:28.35 (5,277 frames)

A tool-assisted speedrun made by AI agents (Claude) under human direction.

**Category: password.** The run types one of the game's own cheat words and then a
password that starts in the last world. Everything is entered on the controller,
with no Game Genie, RAM edits or emulator tricks. The password is built from the
game's checksum rule: the game accepts it but can't print it. TASVideos does not
accept this category for publication.

| Run | Time | Frames | Movie file |
|---|---|---|---|
| Fly cheat and password | 1:28.35 | 5,277 | [turok-password.bk2](turok-password.bk2) |

**How:** The agents disassembled the ROM with R.O.B., an annotated disassembler
([github.com/sadovsky/rob](https://github.com/sadovsky/rob)), and worked out the
password format. Programs they wrote chose the password and searched for the
inputs. No inputs were played or entered by a person.

## How the run works

Names are ours, addresses are the console's memory. The game reads the buttons
once every 2 frames in play; that is a "step" below.

1. **Typing.** A letter changes once for each new press. Up and A both mean "next
   letter", Down and B "the one before", so alternating them changes a letter on
   every frame.
2. **`ZYDRTRKBRD`**, the game's fly cheat. Select+A then turns flying
   (`wFlying`, `$DF95`) on and off: 4 pixels a step in any direction and through
   walls, against 2.25 on foot.
3. **`RSQYVQDBRD`**, the password: easy, seven worlds done, all seven pieces of the
   Chronoscepter, 12 lives. It is typed over the letters of the cheat, which stay
   on the screen, and was picked as the quickest one for typing and fighting
   together. **Why the game can't print it:** every normal game owns the bow
   (`wWeaponOwned`, `$C1AE`), and this password has none.
4. **Doors** want his feet at the height of the sign, less than 16 pixels to the
   side, and a new press of Up. So he comes from just below, and the last move up
   is also the press that opens the door.
5. **The T-Rex** locks the screen and can't be passed, not even in flight. Six
   minigun shots, the most that can be in the air, are fired before he wakes up
   and all land after it. Then B on every second step, the minigun's best rate,
   and a grenade as the last shot: 18 damage at once.
6. **The last boss** has 320 energy (`wBossEnergy`, `$DCAF`). 14 minigun shots and a
   grenade take 102. The Chronoscepter takes the other 220: hold B for 50 steps
   and let go. Letting go fires it, so the last input is the last frame of holding
   B, frame 5,277.

| Part | Ends on frame |
|---|---|
| Logos and language, to the title menu | 1,010 |
| Fly cheat typed | 1,302 |
| Password typed | 1,595 |
| T-Rex beaten | 4,278 |
| Last boss, last input | 5,277 |

**Known to be left:** the T-Rex fight is the best of four searches, not a proven
minimum. Four flights miss a door by one pixel, which costs 2 frames each.

**Timing:** power-on to the last input, frame 5,277, at 59.7275 frames a second:
1:28.35. The ending needs no input; THE END stops moving on frame 10,234.

**Compared to:** the cheat word was known before, as "Free-Movement Mode", and so
were passwords for level 8, one of them with all seven pieces of the
Chronoscepter ([Cheating Dome](http://cheatingdome.com/gameboy/turokbattleofthebionosaurs-cheats.htm),
[World of Nintendo](https://www.world-of-nintendo.com/game_boy/turok_battle_bionosaurs.shtml)).
The password here is our own. The
[speedrun.com](https://www.speedrun.com/) record for the whole game on hard,
without codes, is 23:48 (looked up 2026-12-23). We found no TAS of the Game Boy
game.

**Verify it:** BizHawk 2.11.1 (checked with this movie, through THE END), Gambatte
core, Game Boy mode, power-on start with the original Game Boy boot ROM (set it up
under Firmware) · ROM: Turok - Battle of the Bionosaurs (USA), SHA-1
8DCECC535909EF9D1B6DAC658FA41DDCBB75C208
