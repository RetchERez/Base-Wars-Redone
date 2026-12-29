# Cyber Stadium Series: Base Wars Redone v1.1

<p align="center"><img src="screenshots/v1.1/gameplay.gif" width="512"></p>

Cyber Stadium Series: Base Wars (NES, USA), balanced vanilla-plus by RetchERezzed. Same robot baseball, same challenge; fewer cheap tricks, clearer screens, fairer fights.

Two separate patches, apply one:
- **Base Wars Redone**: base battles kept and rebalanced
- **Base Wars Baseball Only**: no fights; off-base runners are tagged out

Download the zip from [Releases](../../releases): both BPS patches and README.txt. No ROM is included.

## New in v1.1
- Team select no longer shakes for a frame when you move between logos

## Both editions
- Team Edit shows full position names (PITCH, CATCH, FIRST ... CENTER, RIGHT)
- Team select shows the city and a new robot team name as you move over a logo (San Francisco Tectonics, New York Gigawatts, Toronto Cryocores, Texas Flatliners, Minnesota Steelmanes, Detroit Assemblers, California Solar Cells, San Diego Coils, Boston Mainframes, Houston Thrusters, St. Louis Arcwelders, Chicago Girders)
- Pennant setup shows the city and robot team name as you move over a logo; the pennant menu and the Change screen show each robot team name under its city
- Wider highlight bar on the Team Edit menu
- Outfield camera leads the ball so fly balls stay on screen
- CPU vs CPU pennant games finish at once with a simulated result; hold Select at the first pitch to watch instead
- Simulated games write the full line score, wins, money, home runs, ERA and records
- A pitch that hits the batter can no longer destroy the robot (Redone: it still hurts, down to 1 HP)
- Pennant money: every team starts with 30000 (was 10000); a loss pays 10000 (was 5000), a win still pays 20000
- Cheaper top parts: Hyper Unit 10000, Hyper Engine 12000, Shoulder 3000/6000/12000

## Redone
- Base battles kept, with the original distance-to-base health drain
- No more charge stun-lock: a robot hit by a charge cannot be charged again for 40 frames
- Body charge damage retuned: Cyborg 22, Tank 18, Mcycle 12, Flybot 14 (was 20, 30, 8, 15); no body wins every fight any more
- Pennant teams start armed: all nine starters on every team carry a Hand Gun, so base battles are weapon fights from the first game
- Fire Gun hits harder (20 to 32); Iron Glove hits harder (15 to 24)
- Weapon prices follow strength: Iron Glove 3000, Hand Gun 5000, Fire Gun 8000, Battle Gimmick 9000, Laser Gun 10000, Muramasa 20000, Laser Sword 22000

## Baseball Only
- No base battles: the fielder with the ball tags an off-base runner out
- Hit-by-pitch does no damage; robots never lose HP
- Parts shop sells CATCH, SHOOT, UNIT and SHOULDER only
- CPU teams buy SHOOT and UNIT parts instead of weapons and engines
- BATTLE RANKING is now TAGOUT RANKING

## Team select: original vs Redone
The original shows nothing while you move over the logos. Redone shows the city and its robot team name, here and on the pennant setup screen.
<p align="center"><img src="screenshots/v1.0/team_select_original_vs_redone.gif" width="512"></p>
<p align="center"><img src="screenshots/v1.0/09_team_select_original.png" width="384"> <img src="screenshots/v1.0/10_team_select_redone.png" width="384"></p>
<p align="center">Original (left) and Redone (right)</p>

## Screenshots
<p>
<img src="screenshots/v1.0/01_title.png" width="256"> <img src="screenshots/v1.0/02_team_select.png" width="256"> <img src="screenshots/v1.0/03_batting.png" width="256">
<img src="screenshots/v1.0/04_fielding.png" width="256"> <img src="screenshots/v1.0/05_base_battle.png" width="256"> <img src="screenshots/v1.0/06_weapon_prices.png" width="256">
<img src="screenshots/v1.0/07_cpu_game_result.png" width="256"> <img src="screenshots/v1.0/08_baseball_only_shop.png" width="256">
</p>

## Patching
Apply ONE patch to `Cyber Stadium Series - Base Wars (USA).nes` (No-Intro, iNES header): 262,160 bytes, CRC32 `8B0BBA89`, SHA-1 `20cd6e0e64f1c91e453aec26bfd9461e1fc6587b`

| Patch | Patched CRC32 | Patched SHA-1 |
|---|---|---|
| Base Wars Redone v1.1.bps | `BB9CE97C` | `1beecd50b424f20b60700437686842d35999d113` |
| Base Wars Baseball Only v1.1.bps | `4ADDF7A4` | `656a7535b14b87dea3554ac3e4bd6a884ea0780b` |

Use Floating IPS, Rom Patcher JS or Beat. Start a new pennant; old pennant saves are not tested with the patches.

## Notes
- Simulated CPU games are a model calibrated on real CPU games: plausible, not replayed
- Tested in Mesen 2 by script: simulated pennants, full CPU games, 2-player games and base battles, shop, rankings, save and continue; not yet played start to finish by hand

Cyber Stadium Series: Base Wars is (c) Konami / Ultra. Unofficial fan project, made by RetchERezzed with Claude. No ROMs are distributed.

---

Unofficial fan project. Ownership, reuse and warranty: [legal notice](LEGAL.md)
