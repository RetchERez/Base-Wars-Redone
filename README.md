# Base Wars Redone v1.0

<p align="center"><img src="screenshots/v1.0/gameplay.gif" width="512"></p>

Cyber Stadium Series: Base Wars (NES, USA), balanced vanilla-plus by RetchERezzed. Same robot baseball, same challenge; fewer cheap tricks, clearer screens, fairer fights.

Two separate patches, apply one:
- **Base Wars Redone**: base battles kept and rebalanced
- **Base Wars Baseball Only**: no fights; off-base runners are tagged out

Download the zip from [Releases](../../releases): both BPS patches and README.txt. No ROM is included.

## Both editions
- Team Edit shows full position names (PITCH, CATCH, FIRST ... CENTER, RIGHT)
- Team select shows the team name as you move over a logo
- Wider highlight bar on the Team Edit menu
- Outfield camera leads the ball so fly balls stay on screen
- CPU vs CPU pennant games finish at once with a simulated result; hold Select at the first pitch to watch instead
- Simulated games write the full line score, wins, money, home runs, ERA and records
- A pitch that hits the batter can no longer destroy the robot (Redone: it still hurts, down to 1 HP)

## Redone
- Base battles kept, with the original distance-to-base health drain
- No more charge stun-lock: a robot hit by a charge cannot be charged again for 40 frames
- Body charge damage retuned: Cyborg 22, Tank 18, Mcycle 12, Flybot 14 (was 20, 30, 8, 15); no body wins every fight any more
- Iron Glove hits harder (15 to 24) and costs 3000 (was 5000): the budget melee pick
- Weapon prices: Laser Gun 68000 to 15000; Muramasa 35000 to 28000; Laser Sword 60000 to 45000

## Baseball Only
- No base battles: the fielder with the ball tags an off-base runner out
- Hit-by-pitch does no damage; robots never lose HP
- Parts shop sells CATCH, SHOOT, UNIT and SHOULDER only
- CPU teams buy SHOOT and UNIT parts instead of weapons and engines
- BATTLE RANKING is now TAGOUT RANKING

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
| Base Wars Redone v1.0.bps | `277393C5` | `5f5e2c9fcbd9da2c9e7f051744393614cf6b1ad6` |
| Base Wars Baseball Only v1.0.bps | `2CDDE444` | `8f5f908832edd34986936269c38d3b9af89874bb` |

Use Floating IPS, Rom Patcher JS or Beat. Start a new pennant; old pennant saves are not tested with the patches.

## Notes
- Simulated CPU games are a model calibrated on real CPU games: plausible, not replayed
- Tested in Mesen 2 by script: simulated pennants, full CPU games, 2-player games and base battles, shop, rankings, save and continue; not yet played start to finish by hand

Base Wars is (c) Konami / Ultra. Unofficial fan project, made by RetchERezzed with Claude. No ROMs are distributed.
