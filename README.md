# Tool-assisted speedruns

Movie files for tool-assisted speedruns made by AI agents (Claude) under
human direction. The agents read each game's code with R.O.B., an annotated
disassembler ([github.com/sadovsky/rob](https://github.com/sadovsky/rob)),
and wrote search programs to find the inputs; no inputs were played or
entered by a person, except where a README credits another TASer's inputs. Every movie here was played back in BizHawk to the end
of the run.

Layout: `<system>/<game>/`, with the BizHawk movie (.bk2) and a README giving
the category, time, timing rule, comparison and how to verify it.

| Game | Category | Time | Frames | Compared to |
|---|---|---|---|---|
| [Palamedes](nes/palamedes/) | Tournament mode, 3 SET | 5:12.44 | 18,777 | [submission #5104](https://tasvideos.org/5104S) (rejected), 23,232 frames: 4,455 faster |
| [Dash Galaxy in the Alien Asylum](nes/dash-galaxy/) | any% (baseline, no level select) | 6:07.35 | 22,077 | [publication 4254M](https://tasvideos.org/4254M), 22,133 frames: 56 faster |
| [Hollywood Squares](nes/hollywood-squares/) | baseline (one player vs. the computer, win the car) | 0:50.70 | 3,047 | [publication 4915M](https://tasvideos.org/4915M), 3,275 frames: 228 faster |
| [Godzilla: Monster of Monsters!](nes/godzilla/) | new game, all eight planets (no passwords) | 49:42.41 | 179,239 | none published for the full game ([publication 5003M](https://tasvideos.org/5003M) uses a password to the last planet); an unpublished user file (Godzilla only, NesHawk) is 281,942 frames: 102,703 faster |
| [Godzilla: Monster of Monsters!](nes/godzilla/#password-mode-destr0y-all-m0nsters-in-63864-23958-frames) | password mode "Destr0y All M0nsters" | 6:38.64 | 23,958 | [publication 5003M](https://tasvideos.org/5003M) by SpaceColonizer, 24,515 frames: 557 faster. Its inputs up to frame 431 (the password) |
| [Zombie Nation](nes/zombie-nation/) | any% (no resets, no debug menu) | 17:32.63 | 63,262 | none published |
| [Kid Niki: Radical Ninja](nes/kid-niki/) | any% | 9:35.25 | 34,572 | [publication 3391M](https://tasvideos.org/3391M), 35,121 frames: 549 faster |
| [Fun House](nes/fun-house/) | any% | 18:34.20 | 66,962 | none found on TASVideos in any category; four hidden warp holes, 22 of 72 rooms played |
| [Mad Max](nes/mad-max/) | any% (no password) | 5:53.05 | 21,218 | [publication 2197M](https://tasvideos.org/2197M), 47,390 frames: 26,172 faster. **Plays on BizHawk's NesHawk core, not the default quickerNES** |
| [Toobin'](nes/toobin/) | any% (warps, no codes) | 7:24.77 | 26,730 | [publication 2453M](https://tasvideos.org/2453M), 26,899 frames: 169 faster (the two run on different emulator cores) |
| [Robin Hood: Prince of Thieves](nes/robin-hood/) | any% (no codes, no passwords) | 22:32.09 | 81,259 | none published; [submission 1524S](https://tasvideos.org/1524S) (2007, cancelled) is 85,332 frames: 4,073 faster |
| [Crystal Mines](nes/crystal-mines/) | any%, no code (levels 81 to 100) | 43:06.09 | 155,421 | none published; the game itself lets a new game start at level 81. No deaths |
| [Who Framed Roger Rabbit](nes/roger-rabbit/) | any% (no password) | 3:44.88 | 13,515 | [submission 7354](https://tasvideos.org/7354S) by Arc & Alyosha, 13,634 frames: 119 faster. Their inputs up to frame 11,649, new fight with Judge Doom. **Plays on BizHawk's NesHawk core, not the default quickerNES** |
| [Superman](nes/superman/) | any% (no password) | 20:40.26 | 74,538 | none published; the real-time record is [22:15 by JSR_](https://www.speedrun.com/superman_nes/runs/m3nedjdy) (Japanese version, played live); by that board's timing ours is 20:39.33 |
| [The Addams Family](nes/addams-family/) | any% (no codes) | 9:01.89 | 32,567 | [publication 4904M](https://tasvideos.org/4904M) by ktwo, 38,882 frames: 6,315 faster, with a treasury trick instead of the million dollars. Much of the route follows ktwo's. **Plays on BizHawk's NesHawk core, not the default quickerNES** |
| [Barbie](nes/barbie/) | any% | 11:58.93 | 43,207 | [publication 2984M](https://tasvideos.org/2984M) by link_7777, 43,591 frames: 384 faster. About 90% of the inputs are theirs. **Plays on BizHawk's NesHawk core, not the default quickerNES** |
| [Star Trek: The Next Generation](nes/star-trek-tng/) | any% (no password) | 9:09.28 | 33,011 | none that we know of. The game has no ending; the goal is the Borg mission's success text, 14 wins from Ensign to Captain first |
| [The Adventures of Rocky and Bullwinkle and Friends](nes/rocky-bullwinkle/) | any%, controller 1 only | 3:45.53 | 13,554 | [publication 2756M](https://tasvideos.org/2756M) by TASeditor, 14,073 frames: 519 faster, same route and rules |
| [The Adventures of Rocky and Bullwinkle and Friends](nes/rocky-bullwinkle/) | any%, controller 2 stall glitch | 3:06.39 | 11,202 | [publication 2756M](https://tasvideos.org/2756M) by TASeditor, 14,073 frames: 2,871 faster, but that movie doesn't use the stall. Holds a button of the debug code on controller 2 without ever completing the code |
| [G.I. Joe: The Atlantis Factor](nes/gi-joe-2/) | any% | 7:03.64 | 25,460 | [publication 3017M](https://tasvideos.org/3017M) by Alyosha, 26,160 frames: 688 faster on the same core. About 79% of the inputs are Alyosha's; ours kill base D's boss in its first window |
| [Championship Pool](nes/championship-pool/) | Tournament, Speed Pool warp | 5:00.21 | 18,042 | none known (speedrun.com has only Speed Pool). The game's secret warp starts the Tournament at round 5; all 20 racks won on the break |
| [The Ren & Stimpy Show: Buckaroo$!](nes/ren-stimpy/) | any%, no codes | 11:19.36 | 40,829 | speedrun.com Any%: IluvMario 11:35 real time; 17.7 s faster on its clock (11:17.80). First TAS (none on TASVideos) |
| [Muppet Adventure: Chaos at the Carnival](nes/muppet-adventure/) | any% | 23:08.85 | 83,468 | speedrun.com Any%: NESCardinality 24:33 real time; 1:52.59 faster on its clock (22:40.41). First TAS (none on TASVideos) |
| [Motor City Patrol](nes/motor-city-patrol/) | tour of duty, secret warps | 3:08.51 | 11,329 | none in this category (speedrun.com's 3:03:53 plays all 35 days). One arrest on day 1 buys the bullets for the game's five secret warps on day 2 |
| [Peter Pan & The Pirates](nes/peter-pan/) | any% | 5:24.12 | 19,479 | first TAS; speedrun.com record 6:57 (shatty). Every warp-mushroom roll is won by timing the third landing, so no pirate is ever fought |
| [Batman Returns](nes/batman-returns/) | any% | 21:52.72 | 78,893 | first TAS; speedrun.com record 23:14 (KEENO_SCOPE). Two planned game overs: one reopens a mansion window that leads straight to 3-2, one refills energy for the 3-3 bosses |
| [Championship Rally](nes/championship-rally/) | Win the Monte Carlo (in-game time) | 5:42.60 in-game | 19,088 | first TAS; speedrun.com record 6:21.46 in-game (Edo_87). TURBO intake, on days drawn below zero so the engine never overheats. **PAL cartridge: plays on BizHawk's NesHawk core with Region: PAL** |
| [Kick Off](nes/kick-off/) | Win% (pitch-side press to FULL TIME) | 6:30.99 | 19,552 | first TAS; speedrun.com record 6:46 (Oreb7), whole seconds. **PAL cartridge: plays on BizHawk's NesHawk core with Region: PAL** |
| [Solaris](a2600/solaris/) (Atari 2600) | any% | 7:05.8 | 25,516 | no earlier completion found on TASVideos or speedrun.com (looked up 2026-12-22). Leaves quadrant 10 with 85 on the clock and empties the tank on purpose. **Plays on BizHawk's Atari2600Hawk core** |
| [Vanguard](a2600/vanguard/) (Atari 2600) | 1 Loop, maps skipped with SELECT (RESET to the 1 on the map) | 2:14.6 | 8,066 | speedrun.com record 5:24 (Joe Pulito), which keeps the maps: with them ours is 2:28.3. Two ships lost on purpose. **Plays on BizHawk's Atari2600Hawk core** |
| [Motocross Maniacs](gb/motocross-maniacs/) (Game Boy) | all eight courses, level A, solo | 10:03.02 | 36,017 | none published. In-game total 6:27.22; speedrun.com's best glitched times add up to 7:13.84, each course beats them, and courses 1 to 5 also beat MUGG's unpublished tool-assisted times (none known for 6 to 8). **Plays on BizHawk's Gambatte core** |
| [Tail 'Gator](gb/tail-gator/) (Game Boy) | any% (no passwords, no refill code) | 25:26.78 | 91,191 | none published. speedrun.com record 32:17, played by a person in real time; by its clock (Start to the last hit on the dragon) ours is about 25:19. **Plays on BizHawk's Gambatte core** |
| [Dig Dug](gb/dig-dug/) (Game Boy) | New Dig Dug, all 40 rounds | 44:52.5 | 160,814 | none published. speedrun.com record 1:31:38, played by a person in real time. Two lives lost on purpose. **Plays on BizHawk's Gambatte core** |
| [Ghostbusters II](gb/ghostbusters-ii/) (Game Boy) | any% | 18:20.36 | 65,722 | none known (no TAS and no speedrun.com board found). **Plays on BizHawk's Gambatte core** |
| [Adventure Island](gb/adventure-island/) (Game Boy) | warpless, all 40 stages and 8 bosses | 28:06.0 | 100,702 | none published. speedrun.com record 33:58, played by a person in real time. **Plays on BizHawk's Gambatte core** |
| [Adventure Island](gb/adventure-island/) (Game Boy) | any%, three key warps | 23:21.6 | 83,713 | none published. speedrun.com record 25:58, played by a person in real time. **Plays on BizHawk's Gambatte core** |
| [Dragon Warrior I](gb/dragon-warrior-1/) (Game Boy Color) | any% | 17:33.40 | 62,917 | none published. speedrun.com record (English) 1:25:48, played by a person in real time. One death on purpose. **Plays on BizHawk's Gambatte core** |
| [BreakThru](nes/breakthru/) | pacifist (nothing destroyed, no shot fired) | 6:35.98 | 23,798 | [publication 2789M](https://tasvideos.org/2789M) by MESHUGGAH, 23,778 frames: 20 **slower**, but that run destroys 378 targets and this one none |
| [Final Command: Akai Yousai](nes/final-command/) (Famicom Disk System) | any%, one player | 6:28.94 | 23,375 | no TAS found. speedrun.com record 6:43 with loads, 6:05 without; by its clock (jeep control to the last hit) ours is 5:52.92 and 5:08.89. **Disk game: plays on BizHawk's NesHawk core and needs the disk BIOS** |
| [The Quest of Ki](nes/quest-of-ki/) (Famicom) | Good Ending, all special floors (61 to 100) | 16:49.85 | 60,691 | speedrun.com record 18:12 (nico, 2010), played by a person in real time; by its clock (Normal Start to the congratulations screen) ours is 16:47.9. The published tool-assisted run, [3363M](https://tasvideos.org/3363M), stops at floor 60. One Reset after floor 60, which the category allows. **Plays on BizHawk's NesHawk core, not the default quickerNES** |
| [Gradius](nes/gradius/) | pacifist (one loop, no kills; 7 shots, all at scenery) | 17:22.90 | 62,677 | [publication 711M](https://tasvideos.org/711M) by adelikat, 39,141 frames: 23,536 **slower**, but that run uses two warps that need kills and a deliberate death. The bosses here blow themselves up when their time runs out |
| [Indiana Jones and the Temple of Doom](nes/temple-of-doom/) | pacifist (Indy kills nobody and loses no life; 59 guards fall by themselves and Mola Ram burns by himself, for no points) | 7:44.6 | 27,921 | first TAS as far as we know (none found on TASVideos). **Not a fastest run:** the human any% record is 3:13 on speedrun.com, with kills. **Plays on BizHawk's NesHawk core, not the default quickerNES** |
| [Bokosuka Wars](nes/bokosuka-wars/) (Famicom) | one kill (the fewest possible: King Ogreth has to die, so this is as close to pacifist as the game allows) | 3:41.62 | 13,319 | [user file](https://tasvideos.org/userfiles/info/41323980399663048) by Takanawa, 13,461 frames and 2 kills: 142 faster, but that movie wins only in FCEUmm, not in BizHawk. At most one turn (20 frames) is left. **Plays on BizHawk's NesHawk core, not the default quickerNES** |
| [Binary Land](nes/binary-land/) (Famicom) | pacifist, all 99 rounds (no enemy, bird or penguin harmed, no life lost) | 22:40.53 | 81,766 | no other run of all 99 rounds known. [Publication 7370M](https://tasvideos.org/7370M) by JahHaze plays rounds 1 to 16, kills allowed: it is done with them on frame 13,487, this run on frame 13,010. There is no ending. **Plays on BizHawk's NesHawk core, not the default quickerNES** |

## Debug code category

Runs that use a debug menu, level select or cheat code the game itself offers, entered on the controller (no Game Genie or RAM edits). TASVideos does not publish this category; they are here to show what the games hide.

| Game | Time | Frames | Compared to |
|---|---|---|---|
| [Ghoul School](nes/ghoul-school/) | 0:03.51 | 211 | [submission 3533S](https://tasvideos.org/3533S) (rejected), same inputs, 213 frames on FCEUX |
| [The Rocketeer](nes/rocketeer/) | 0:25.62 | 1,540 | none published |
| [Menace Beach](nes/menace-beach/) | 0:03.13 | 188 | none published (no run of this game in any category) |
| [Raid 2020](nes/raid-2020/) | 0:01.71 | 103 | none published (no run of this game in any category) |
| [Vice: Project Doom](nes/vice-project-doom/) | 0:00.32 | 19 | none published |
| [Commando](nes/commando/) | 2:13.35 | 8,014 | none published (the final area is played) |
| [Destination Earthstar](nes/destination-earthstar/) | 1:43.38 | 6,213 | none published (no run of this game in any category) |
| [Space Shuttle Project](nes/space-shuttle-project/) | 0:39.14 | 2,352 | none published |
| [Robodemons](nes/robodemons/) | 0:00.90 | 54 | none published (no run of this game in any category) |
| [Metal Fighter](nes/metal-fighter/) | 0:11.38 | 684 | none published (no run of this game in any category) |
| [Shockwave](nes/shockwave/) | 0:02.66 | 160 | none published (no run of this game in any category) |
| [Castle of Deceit](nes/castle-of-deceit/) | 0:00.93 | 56 | none published (no run of this game in any category); needs the header-fixed ROM |
| [King Neptune's Adventure](nes/king-neptunes-adventure/) | 0:00.25 | 15 | none published (no run of this game in any category) |
| [Rollerblade Racer](nes/rollerblade-racer/) | 0:10.15 | 610 | [4211M](https://tasvideos.org/4211M) is 15,308 (normal run); lowest-score ending |
| [Zombie Nation](nes/zombie-nation/) | 0:09.52 | 572 | none published (uses 25 console resets) |
| [Crystal Mines](nes/crystal-mines/) | 0:55.54 | 3,338 | none published (title code, then the last level at once) |
| [Moon Ranger](nes/moon-ranger/) | 0:20.17 | 1,212 | none published (no run of this game in any category); skips, then loses 3 lives for the game-over-to-ending skip |
| [Robo Warrior](nes/robo-warrior/) | 1:12.40 | 4,351 | inputs to frame 4,262 from [submission 5411S](https://tasvideos.org/5411S) by ruadath (rejected, 4,903); ours: level 27 is the ending, and the select inputs |
| [Ultimate League Soccer](nes/ultimate-league-soccer/) | 0:00.33 | 20 | none published (no run of this game in any category) |
| [Whomp 'Em](nes/whomp-em/) | 0:42.88 | 2,577 | [publication 6807](https://tasvideos.org/6807M) by Exonym is 39,642 (baseline any%, all stages) |
| [Wurm](nes/wurm/) | 0:22.91 | 1,377 | none published (no run of this game in any category); final boss beaten through its talk tree |
| [Dudes With Attitude](nes/dudes-with-attitude/) | 0:21.08 | 1,267 | none published (no run of this game in any category); password opens only level 28, played |
| [Dynowarz](nes/dynowarz/) | 0:00.52 | 31 | none published (no run of this game in any category); password 9425 |
| [The Flintstones: The Surprise at Dinosaur Peak!](nes/flintstones-2/) | 0:06.29 | 378 | [publication 5872](https://tasvideos.org/5872M) (normal run, 14:06.74); title debug code, pad 2 area clear |
| [The Jungle Book](nes/jungle-book/) | 0:18.95 | 1,139 | [publication 5292](https://tasvideos.org/5292M) (normal run, 16:31.85); sound-test cheat menu, level 12, one Reset |
| [Pesterminator: The Western Exterminator](nes/pesterminator/) | 0:01.38 | 83 | none published (no run of this game in any category); two-pad debug code, ten scene skips |
| [Secret Scout in the Temple of Demise](nes/secret-scout/) | 0:03.13 | 188 | none published (no run of this game in any category); two-pad debug code, room skips and a door |
| [The Immortal](nes/immortal/) | 1:34.36 | 5,671 | [publication 3923](https://tasvideos.org/3923M) (full game, 9:25.37); level-7 certificate worked out from the checksum; dragon scene by DrD2k9 |
| [Dr. Jekyll and Mr. Hyde](nes/jekyll-hyde/) | 0:18.90 | 1,136 | [publication 3011](https://tasvideos.org/3011M) (normal run, 16:51.25); two-pad title code, six pad-2 stage skips |
| [Trolls on Treasure Island](nes/trolls-on-treasure-island/) | 0:10.90 | 655 | none published (no run of this game in any category); password to level 31, Up+Down level pass. **Presses Up+Down together, which a real pad can't** |
| [Predator](nes/predator/) | 1:29.80 | 5,397 | [publication 6861](https://tasvideos.org/6861M) (normal run, 13:28.97); leftover stage-pass combos. **Presses Left+Right and Up+Down together, which a real pad can't** |
| [The Terminator](nes/terminator/) | 0:55.16 | 3,315 | [publication 1725](https://tasvideos.org/1725M) (normal run, 6:18.39); pad-2 code, level skip to 16; start of level 16 by AKheon |
| [The Punisher](nes/punisher/) | 1:36.19 | 5,781 | [publication 4269](https://tasvideos.org/4269M) (normal run, 59:00.50); pad-2 code, Select ends every stage and boss |
| [The Last Ninja](nes/last-ninja/) | 0:33.18 | 1,994 | [publication 4761](https://tasvideos.org/4761M) (normal run, 7:55.67); password to the last level, built from the checksum (the game can't print it) |
| [Toobin'](nes/toobin/) | 6:26.95 | 23,255 | [publication 2453](https://tasvideos.org/2453M) (normal run with warps, 7:27.58); pause code to class 8, last 12 rivers played |
| [Mad Max](nes/mad-max/) | 2:52.65 | 10,376 | [publication 2197](https://tasvideos.org/2197M) (normal run, 47,390 frames); password to the last stage, dynamite glitch. **Plays on BizHawk's NesHawk core, not the default quickerNES** |
| [Robin Hood: Prince of Thieves](nes/robin-hood/) | 1:51.77 | 6,717 | none published (a cancelled 2007 submission plays the whole game); hidden code and password, last chapter played. Also the password straight to the ending: 0:14.99, 901 frames |
| [Wacky Races](nes/wacky-races/) | 1:30.30 | 5,427 | [DreamYao](https://tasvideos.org/7818S), 18:02.08 (no codes, Japanese version); hidden title code and room skip |
| [Superman](nes/superman/) | 0:52.63 | 3,163 | none on TASVideos (whole game in real time: 22:15 by JSR_); built password to the last chapter |
| [Gremlins 2: The New Batch](nes/gremlins-2/) | 1:05.14 | 3,915 | [publication 3002](https://tasvideos.org/3002M) by Aglar (full game, 6:55.58); password to stage 5-1, route after Aglar |
| [Linus Spacehead's Cosmic Crusade](nes/linus-spacehead/) | 0:10.28 | 618 | [publication 1719](https://tasvideos.org/1719M) (normal run, 28:43.59); built password to the last scene. With one Reset: 0:07.42, 446 frames |
| [The Simpsons: Bartman Meets Radioactive Man](nes/bartman-radioactive-man/) | 1:50.93 | 6,667 | [publication 6867](https://tasvideos.org/6867M) by ktwo (normal run, 11:01); leftover scene skip, two planned deaths. Frames 1-4,110 by ktwo, lightly changed. **Plays on BizHawk's NesHawk core, not the default quickerNES** |
| [Who Framed Roger Rabbit](nes/roger-rabbit/) | 2:02.55 | 7,365 | [submission 7354](https://tasvideos.org/7354S) by Arc & Alyosha (normal run, 3:46.86); built password with the whole will, 72-punch fight |
| [Star Trek: The Next Generation](nes/star-trek-tng/) | 0:26.72 | 1,606 | none that we know of (the game has no ending; goal is the Borg mission's success text); words OVERRIDE and VASH, developers' key. Also VASH alone, with the Borg beaten the normal way: 1:21.65, 4,907 frames |
| [The Adventures of Rocky and Bullwinkle and Friends](nes/rocky-bullwinkle/) | 0:28.49 | 1,712 | [publication 2756](https://tasvideos.org/2756M) by TASeditor (normal run, 3:54.16); controller 2 code, ten stage skips, stage 11 played |
| [James Bond Jr](nes/james-bond-jr/) | 4:33.30 | 16,425 | [publication 2212](https://tasvideos.org/2212M) by feos & X2poet (normal run, 18:29.84); cheat 200888 and the code for the last mission, route after feos & X2poet |
| [G.I. Joe: The Atlantis Factor](nes/gi-joe-2/) | 2:29.02 | 8,956 | [publication 3017](https://tasvideos.org/3017M) by Alyosha (normal run, 7:15.28); built password to the last four stages |
| [Heavy Shreddin'](nes/heavy-shreddin/) | 3:50.15 | 13,832 | [publication 4897](https://tasvideos.org/4897M) (normal run, 17:18.61); level select to the last trail, no falls. **Plays on BizHawk's NesHawk core, not the default quickerNES** |
| [The Smurfs](nes/smurfs/) | 0:17.06 | 853 | [publication 4233](https://tasvideos.org/4233M) by ViGadeomes and Tomygood (full game, 8:10.65); password YJPQ to the last level, Gargamel fight played. **PAL cartridge: plays on BizHawk's NesHawk core with Region: PAL** |
| [Little Ninja Brothers](nes/little-ninja-brothers/) | 0:40.10 | 2,410 | [publication 6275](https://tasvideos.org/6275M) by Acmlm (full game, no passwords, 33:24.55); developer password ENDING |
| [Shingen the Ruler](nes/shingen-the-ruler/) | 0:03.66 | 220 | none published (no TAS of this game); power-on debug combo, pad 2 picks the win ending. **Presses Left+Right together, which a real pad can't** |
| [Asterix](nes/asterix/) | 0:16.98 | 849 | [publication 1701](https://tasvideos.org/1701M) by Aglar and Randil (full game, 5:43.05); pause code and world select to the final arena, boss fight played. **PAL cartridge: plays on BizHawk's NesHawk core with Region: PAL** |
| [The Lion King](nes/lion-king/) | 0:15.28 | 764 | [publication 4113](https://tasvideos.org/4113M) by Lobsterzelda and Bluely (full game, 5:09.10); pause code B, A, Right, Down ends all six levels. **PAL cartridge: plays on BizHawk's NesHawk core with Region: PAL** |
| [Noah's Ark](nes/noahs-ark/) | 0:49.23 | 2,462 | none published (no run of this game in any category); title cheat, start in land 6, three stage skips. **PAL cartridge: plays on BizHawk's NesHawk core with Region: PAL** |
| [Trolls in Crazyland](nes/trolls-in-crazyland/) | 1:12.67 | 3,634 | [publication 3121](https://tasvideos.org/3121M) is of the Japanese original (full game); password "DW \*" to the end screen. **PAL cartridge: plays on BizHawk's NesHawk core with Region: PAL** |
| [Aladdin](nes/aladdin/) | 1:32.13 | 4,607 | none published for this cartridge (speedrun.com Any% Normal: 12:55); pause code, nine stage skips. **PAL cartridge: plays on BizHawk's NesHawk core with Region: PAL** |
| [The Legend of Prince Valiant](nes/legend-of-prince-valiant/) | 2:08.12 | 6,407 | none published (no run of this game in any category; speedrun.com Any% PAL: 23:16); attract-screen cheat ends all five levels. **PAL cartridge: plays on BizHawk's NesHawk core with Region: PAL** |
| [Casino Kid](nes/casino-kid/) | 0:54.38 | 3,268 | none on TASVideos (speedrun.com Any%: 35:03 by TascoDLX); password phrase I WANNA SEE THE KING, debug menu's WIN PLAYER |
| [Over Horizon](nes/over-horizon/) | 0:54.65 | 2,733 | none on TASVideos (speedrun.com Any%, Japanese cartridge: 26:47 by Darthclops); pad-2 stage select, one Reset, final boss fought. **PAL cartridge: plays on BizHawk's NesHawk core with Region: PAL** |
| [Mission: Impossible](nes/mission-impossible/) | 0:49.04 | 2,947 | [publication 3178](https://tasvideos.org/3178M) by Zakem66 (normal run, 23:27.52); pad-2 password YGKX to the final terminal, board game drawn twelve times |
| [Baby Boomer](nes/baby-boomer/) | 1:45.34 | 6,331 | none on TASVideos (speedrun.com Any% Controller: 12:21 by mooware); A+B+Up switch, ten level skips, level 10 played with the controller sight |
| [Turok: Battle of the Bionosaurs](gb/turok/) (Game Boy) | 1:28.35 | 5,277 | none published (speedrun.com, whole game on hard without codes: 23:48); fly cheat and built password to the last world. **Plays on BizHawk's Gambatte core** |
| [Gex: Enter the Gecko](gb/gex-enter-the-gecko/) (Game Boy Color) | 1:30.98 | 5,434 | none published; password with every remote and 99 lives, last level played. **Plays on BizHawk's Gambatte core** |
| [Galaga: Destination Earth](gb/galaga-destination-earth/) (Game Boy Color) | 0:39.01 | 2,330 | none published; password _JDHWM (first place blank), wave 80 of 80 played. **Plays on BizHawk's Gambatte core** |
| [Earthworm Jim: Menace 2 the Galaxy](gb/earthworm-jim-menace-2/) (Game Boy Color) | 0:38.61 | 2,306 | none published; built password, last boss fought. Also a password straight to the ending: 0:08.59, 513 frames. **Plays on BizHawk's Gambatte core** |
| [Q\*bert](gb/q-bert-gbc/) (Game Boy Color) | 0:11.94 | 713 | none published; built password (round 21 of 20) straight to the ending. **Plays on BizHawk's Gambatte core** |
| [X-Men: Wolverine's Rage](gb/x-men-wolverines-rage/) (Game Boy Color) | 0:17.91 | 1,070 | [publication 2496](https://tasvideos.org/2496M) (normal run, 11:31.19); password 3-7-0-5 straight to the ending. **Plays on BizHawk's Gambatte core** |
| [Spawn](gb/spawn/) (Game Boy Color) | 0:17.46 | 1,043 | none published; four-skulls code on Hard, full ending. Also on Easy, with the short ending: 0:13.31, 795 frames. **Plays on BizHawk's Gambatte core** |
| [The Smurfs' Nightmare](gb/smurfs-nightmare/) (Game Boy Color) | 0:39.45 | 2,356 | none published; title skip code and the last password. **Plays on BizHawk's Gambatte core** |
| [Spider-Man](gb/spider-man/) (Game Boy Color) | 0:58.75 | 3,509 | none published; built password MXYZY straight to the ending. **Plays on BizHawk's Gambatte core** |
| [Overlord](nes/overlord/) | any%, hardest enemy (no codes) | 3:39.70 | 13,204 | [publication 4239M](https://tasvideos.org/4239M) by FatRatKnight & link_7777, 14,268 frames: 1,064 faster. The route idea is theirs, all inputs are new; timed on different versions of the same core. **Plays on BizHawk's NesHawk core, not the default quickerNES** |
| [Break Time: The National Pool Tour](nes/break-time/) | whole tour, shoot-offs skipped by holding Start (no codes) | 11:44.84 | 42,360 | [publication 4854M](https://tasvideos.org/4854M) by ShesChardcore, 55,476 frames: 13,116 faster, but **not like for like**: that run plays the five shoot-offs, which are about 8,780 of those frames. **Plays on BizHawk's NesHawk core, not the default quickerNES** |
| [Willow](nes/willow/ace/) | 0:05.52 | 332 | **debug code + ACE:** a password turns on the debug switch, and the hit points on the screen run as code. [Publication 5147M](https://tasvideos.org/5147M) by TDrop (normal run, 52:52.66). Uses two controllers. **Plays on BizHawk's NesHawk core, not the default quickerNES;** works in Mesen 2.1.1, too |

## Arbitrary code execution and game end glitches

Runs that make an unmodified game execute its own memory, a typed password or the controllers as code, or that send it to its ending by a glitch. Controllers only: no Game Genie or RAM edits. These are categories of their own and are not compared with runs that play the game. Each README says which emulators a run was checked in; none was tested on a console.

| Game | Category | Time | Frames | Notes |
|---|---|---|---|---|
| [Godzilla: Monster of Monsters!](nes/godzilla/ace/) | password + ACE showcase, playing as Angilas | 0:27.69 | 1,664 | a showcase, not a record: two computed passwords and the controllers type in a program, and Angilas plays a stage; the known password START T0 END shows the ending much sooner |
| [Godzilla: Monster of Monsters!](nes/godzilla/ace/) | password + ACE, straight to the ending | 0:09.85 | 592 | the known password START T0 END is faster, 335 frames in our run, without ACE. **Presses Left+Right together** on one frame. **Plays on BizHawk's NesHawk core, not the default quickerNES** |
| [Godzilla: Monster of Monsters!](nes/godzilla/ace/) | demo typed in with ACE: ManVsMIDI | 0:24.59 | 1,478 | not a speedrun; the show repeats and has no ending. **Plays on BizHawk's NesHawk core, not the default quickerNES** |
| [Godzilla: Monster of Monsters!](nes/godzilla/ace/) | demo typed in with ACE: Pong with a small neural network | 0:39.53 | 2,376 | not a speedrun; the game goes on by itself. **Plays on BizHawk's NesHawk core, not the default quickerNES** |
| [Metroid](nes/metroid/ace/) | password + ACE, fewest frames | 0:01.68 | 101 | Samus keeps her suit on, dark picture. Three more in the same folder: right colors in 0:01.86 (112), best ending in 0:02.23 (134), and an older run with the best ending in 0:33.48 (2,012). All four are ACE. **Presses opposite directions together.** **Plays on BizHawk's NesHawk core, not the default quickerNES** |
| [Solar Jetman](nes/solar-jetman/ace/) | password + ACE, one Reset | 0:02.70 | 162 | [publication 7461M](https://tasvideos.org/7461M) by ChucJo is a game end glitch without a password. **Presses opposite directions together.** **Plays on BizHawk's NesHawk core, not the default quickerNES** |
| [Tantei Jinguuji Saburou: Yokohamakou Renzoku Satsujin Jiken](nes/jinguuji-yokohama/ace/) (Famicom) | password + ACE, to the closing sequence | 0:05.99 | 360 | an ordinary password took 9,598 frames in our run, not optimized. Depends on the memory at power-on. **Plays on BizHawk's NesHawk core, not the default quickerNES** |
| [Dragon Scroll: Yomigaerishi Maryuu](nes/dragon-scroll/ace/) (Famicom) | password + ACE | 0:06.56 | 394 | none known. **Plays on BizHawk's NesHawk core, not the default quickerNES** |
| [Rambo](nes/rambo/ace/) | password + ACE | 0:07.85 | 472 | [publication 4216M](https://tasvideos.org/4216M) plays the whole game; the plain code 049 is faster, 392 frames in our run, without ACE. **Plays on BizHawk's NesHawk core, not the default quickerNES** |
| [Tombs & Treasure](nes/tombs-and-treasure/ace/) | password + ACE | 0:08.30 | 499 | none known. **Plays on BizHawk's NesHawk core, not the default quickerNES** |
| [Snake's Revenge](nes/snakes-revenge/ace/) | password + ACE | 0:08.52 | 512 | [publication 1171M](https://tasvideos.org/1171M) plays the whole game. **Plays on BizHawk's NesHawk core, not the default quickerNES** |
| [Dr. Chaos](nes/dr-chaos/ace/) | password + ACE | 0:08.55 | 514 | none known. **Plays on BizHawk's NesHawk core, not the default quickerNES** |
| [Ripple Island](nes/ripple-island/ace/) (Famicom) | password + ACE | 0:11.35 | 682 | an ordinary password is faster (same folder, 610 frames, no ACE). **Plays on BizHawk's NesHawk core, not the default quickerNES** |
| [Zoids: Chuuou Tairiku no Tatakai](nes/zoids-chuuou-tairiku/ace/) (Famicom) | password + ACE | 0:11.86 | 713 | same folder: 649 frames with a garbled parade (ACE), and an ordinary password, 1,267 frames (no ACE). **Plays on BizHawk's NesHawk core, not the default quickerNES** |
| [Captain Tsubasa Vol. II: Super Striker](nes/captain-tsubasa-2/ace/) (Famicom) | password + ACE | 0:12.28 | 738 | the time stops at the last input; our code runs at 0:38.60, and the ending starts then. No exact timing needed: 120 of 120 simulated players got the ending. None on TASVideos. **Plays on BizHawk's NesHawk core, not the default quickerNES;** works in Mesen 2.1.1, too |
| [Championship Pool](nes/championship-pool/ace/) | ACE, no password | 0:12.46 | 749 | our [normal run](nes/championship-pool/), 18,042 frames. **Presses Left+Right together.** **Plays on BizHawk's NesHawk core, not the default quickerNES** |
| [Princess Tomato in the Salad Kingdom](nes/princess-tomato/ace/) | password + ACE | 0:12.68 | 762 | a plain chapter 8 password took 57.7 s in our run. **Plays on BizHawk's NesHawk core, not the default quickerNES** |
| [Kingdom Crusade](gb/kingdom-crusade/ace/) (Game Boy) | ACE, no password, castles not taken | 0:14.75 | 881 | [publication 4837M](https://tasvideos.org/4837M) by ShesChardcore takes the castles, another goal, 0:30.72. **Needs Up+Down on two frames. Plays on BizHawk's Gambatte core;** in Mesen 2.1.1 only with the inputs moved by part of a frame, fails in SameBoy and GBHawk |
| [Akira](nes/akira/ace/) (Famicom) | password + ACE, to the staff roll | 0:15.61 | 938 | a plain password is faster by 4 frames (934 in our run), without ACE. **Plays on BizHawk's NesHawk core, not the default quickerNES** |
| [Bomberman](nes/bomberman/ace/) | password + ACE | 0:16.84 | 1,012 | none known. **Plays on BizHawk's NesHawk core, not the default quickerNES** |
| [Legends of the Diamond](nes/legends-of-the-diamond/ace/) | ACE, no password, to the winner's ending | 0:16.91 | 1,016 | none known. Two-player game, no tournament is won. **Presses opposite directions together** on both controllers. **Plays on BizHawk's NesHawk core, not the default quickerNES** |
| [Rackets & Rivals](nes/rackets-rivals/ace/) (PAL) | password + ACE, four controllers | 0:19.00 | 950 | none known. **Presses Up+Down together** on two controllers. **Plays on BizHawk's NesHawk core, not the default quickerNES** |
| [Mad Max](nes/mad-max/ace/) | ACE, no password | 0:20.33 | 1,222 | our [any% run](nes/mad-max/), 21,218 frames. **Presses Up+Down together** on two frames. **Plays on BizHawk's NesHawk core, not the default quickerNES** |
| [Hokkaidou Rensa Satsujin: Okhotsk ni Kiyu](nes/okhotsk-ni-kiyu/ace/) (Famicom) | password + ACE, to the staff roll | 0:23.69 | 1,424 | an ordinary password took 2,572 frames (same folder, no ACE); neither is optimized. **Plays on BizHawk's NesHawk core, not the default quickerNES** |
| [Tecmo NBA Basketball](nes/tecmo-nba-basketball/ace/) | ACE, no password, no season played | 0:24.46 | 1,470 | champion Atlanta Hawks. Same folder: 1,416 frames with a garbled champion name. A season that the game works out by itself, without a glitch, took 9,543 frames in our run. **Needs two controllers, with opposite directions, and a cartridge without a saved season. Plays on BizHawk's NesHawk core, not the default quickerNES;** not in Mesen 2.1.1 |
| [The Lone Ranger](nes/lone-ranger/ace/) | password + ACE | 0:30.70 | 1,845 | [submission 3345](https://tasvideos.org/3345S) (cancelled) plays the whole game, 49:31.16. **Works in BizHawk's NesHawk core only:** it runs the answers of the picture chip's registers, fails in FCEUmm and Mesen, and is not expected to work on a console |
| [Star Trek: 25th Anniversary](nes/star-trek-25th-anniversary/ace/) | access code + ACE | 0:40.18 | 2,415 | an ordinary access code is faster (same folder, 1,000 frames, no ACE). **Plays on BizHawk's NesHawk core, not the default quickerNES** |
| [Roger Clemens' MVP Baseball](nes/roger-clemens-mvp-baseball/ace/) | password + ACE, at the first batter | 0:41.35 | 2,485 | none on TASVideos. The time stops where the ending starts; the staff roll needs one more press. **Presses Left+Right together. Plays on BizHawk's NesHawk core, not the default quickerNES;** works in Mesen 2.1.1, too |
| [Little Ninja Brothers](nes/little-ninja-brothers/ace/) | password + ACE, two controllers | 0:42.20 | 2,536 | the developer password ENDING is faster: our [run](nes/little-ninja-brothers/), 2,410 frames. **Presses Up+Down together.** **Plays on BizHawk's NesHawk core, not the default quickerNES** |
| [Superman](nes/superman/ace/) | password + ACE | 0:44.04 | 2,647 | our [ordinary password run](nes/superman/) takes 0:52.63 (3,163 frames). None on TASVideos. **Plays on BizHawk's NesHawk core, not the default quickerNES;** works in Mesen 2.1.1, too |
| [WCW World Championship Wrestling](nes/wcw/ace/) | password + ACE, to the credits | 0:46.12 | 2,772 | a plain password with 22 wins took 80.7 s in our run. **Plays on BizHawk's NesHawk core, not the default quickerNES** |
| [Crackout](nes/crackout/ace/) (PAL) | password + ACE, no round played | 0:47.71 | 2,386 | none known. The known final code MERRYCHRISTMAS is typed as well. **Plays on BizHawk's NesHawk core, not the default quickerNES** |
| [Tecmo Bowl](nes/tecmo-bowl/ace/) | password + ACE, one quarter played, won 3-0 | 1:25.51 | 5,139 | no run to this ending on TASVideos. **Needs two controllers, with Left+Right.** The page with the CHAMPION text is garbled. Not optimized. **Plays on BizHawk's NesHawk core, not the default quickerNES;** works in Mesen 2.1.1, too |
| [Kid Icarus](nes/kid-icarus/ace/) (European version, Rev 1, PAL) | password + ACE | 1:39.99 | 5,000 | **not the fast way:** passwords that ask for the ending directly have been public since 2021 (Appeniclaic); one of that kind needs 308 frames in our test. **Plays on BizHawk's NesHawk core, not the default quickerNES;** works in Mesen 2.1.1 set to PAL, too |
| [Catrap](gb/catrap/ace/) (Game Boy) | ACE typed as three passwords, no round solved | 2:04.16 | 7,416 | **you can type it yourself,** no exact timing needed. Not the fast way: the ordinary password R61H opens round 100, and solving that is probably faster. [Publication 4461M](https://tasvideos.org/4461M) by MattyXB and Alyosha solves all 100 rounds, another goal, 57:17.61. Plays on BizHawk's Gambatte core; works in Mesen 2.1.1, too |
| [Child's Quest](nes/childs-quest/ace/) (Famicom) | password + ACE | 3:06.01 | 11,179 | the ending starts at 0:39.8. The known debug code is much faster: the ending starts on frame 249. **Plays on BizHawk's NesHawk core, not the default quickerNES** |
| [Mr. Gimmick](nes/mr-gimmick/game-end-glitch/) (PAL) | game end glitch with sub-frame input, not ACE | 0:00.64 | 32 | none known. Changes the buttons many times within a frame, which no normal controller can. **Plays on BizHawk's SubNESHawk core** |

ACE with a debug code: [Willow](nes/willow/ace/), see the debug code table above.

## Password runs

Runs that type a password the game accepts, built from its own checksum rule, with no ACE. They are a category of their own and are not compared with runs that play the whole game. Older password runs are in the debug code table above.

| Game | Category | Time | Frames | Notes |
|---|---|---|---|---|
| [Little League Baseball: Championship Series](nes/little-league-championship/) | password for the final, played by the computer | 0:03.11 | 187 | none known. **Plays on BizHawk's NesHawk core, not the default quickerNES** |
| [Power Punch II](nes/power-punch-2/) | password that skips all 13 fights | 0:14.36 | 863 | [submission 7063](https://tasvideos.org/7063S) by DJ Incendration (rejected), 2,829 frames on FCEUX, a password and a skip code. **Plays on BizHawk's NesHawk core, not the default quickerNES** |
| [Dr. Franken](gb/dr-franken/password/) (Game Boy) | password, straight to the ending | 0:21.85 | 1,305 | **you can type it yourself.** A code called "The End" was known before; in our test it starts on floor 4, not at the ending. [Publication 3519M](https://tasvideos.org/3519M) by Flip plays the whole game, 13:03.27. **Plays on BizHawk's Gambatte core;** the code works in Mesen 2.1.1, too |
| [Montezuma's Return!](gb/montezumas-return/) (Game Boy) | password, straight to the ending | 0:22.05 | 1,317 | **the trick is not new:** cheat pages have listed the password 6JYBSPPJ for years, for the Game Boy Color version. Ours is quicker to type, and the README explains why it works. **Plays on BizHawk's Gambatte core** |
| [Animorphs](gb/animorphs/) (Game Boy Color) | password glitch, straight to the ending | 0:32.43 | 1,937 | none known. The typed bytes become two return addresses; no typed byte runs as an instruction. Can be typed by hand. **Plays on BizHawk's Gambatte core;** the password works in Mesen 2.1.1, too |
| [Bugs Bunny in Crazy Castle 4](gb/crazy-castle-4/) (Game Boy Color) | password, straight to the ending | 0:34.36 | 2,052 | **you can type it yourself,** no exact timing needed. None known; published password lists stop at the last stage. [Publication 6629M](https://tasvideos.org/6629M) by Winslinator plays the whole game, 2:47:59.92. **Plays on BizHawk's Gambatte core;** the code works in Mesen 2.1.1, too |
| [Vegas Dream](nes/vegas-dream/) | password (message) with $99,999,999 | 0:51.30 | 3,083 | [publication 7331M](https://tasvideos.org/7331M) by ninespaces wins without a password and is faster: 2,945 frames. **Plays on BizHawk's NesHawk core, not the default quickerNES** |
| [The Guardian Legend](nes/guardian-legend/) | password to corridor 22, last corridor played | 1:15.59 | 4,543 | [publication 2990M](https://tasvideos.org/2990M) by ZakkyDraggy plays the whole game, 42:38.15. Uses ideas of FatRatKnight's password [submission 2614](https://tasvideos.org/2614S), which holds one button after 199 frames, so the lengths are not comparable. **Works in BizHawk's NesHawk core only:** the fight drifts in Mesen 2.1.1 |
| [Swords and Serpents](nes/swords-and-serpents/) | password, dungeon data typed in, last fight played | 2:09.79 | 7,800 | none known. **Plays on BizHawk's NesHawk core, not the default quickerNES** |
| [Times of Lore](nes/times-of-lore/) | password, story state typed in | 2:21.10 | 8,480 | none known. Not optimized. **Plays on BizHawk's NesHawk core, not the default quickerNES** |
| [King's Quest V](nes/kings-quest-v/) | password, in effect a late save: last round of the duel played, final scene | 4:04.60 | 14,700 | [publication 4441M](https://tasvideos.org/4441M) by FractalFusion plays the whole game, 30:59.69. Not optimized. Same folder: a curiosity, a death titled THE END with 261 out of 260 points. **Plays on BizHawk's NesHawk core, not the default quickerNES** |
| [The Adventures of Rad Gravity](nes/adventures-of-rad-gravity/) | password, last two fights played | 5:00.36 | 18,051 | [publication 2850M](https://tasvideos.org/2850M) by Blublu and Alyosha plays the whole game, 16:45.69. Not optimized. **Plays on BizHawk's NesHawk core, not the default quickerNES** |

Times count frames from power-on at the NES rate (60.0988 fps), or at
the PAL rate (50.007 fps) for PAL cartridges, except where a row says
"in-game": that time is the game's own clock, as the category it is
compared with uses; and except where a row names its own start and end
points, which are counted between those. ROMs are not included.
