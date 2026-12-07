# Weapon Mastery

[Download on CurseForge](https://www.curseforge.com/hytale/mods/weapon-mastery)

A Hytale mod that levels mastery for each weapon separately as you defeat creatures. Mastery ranges from 1 to 500. Bonuses grow with mastery, and the later levels take longer to earn.

![Weapon Mastery menu](https://i.postimg.cc/wTxqT3TK/Screenshot-2026-01-20-023905.jpg)

| Mastery | Bonus |
| ---: | --- |
| 50 | +15% damage |
| 100 | +0.2 signature energy per hit |
| 150 | +20% damage |
| 200 | +0.4 signature energy per hit |
| 250 | +30% damage |
| 300 | +0.5 signature energy per hit |
| 400 | +50% damage |
| 500 | +0.8 signature energy per hit |

Mastery tracks direct damage. Secondary effects that cannot identify the responsible player, such as a fireball's lingering burning effect, do not award mastery.

### Commands

- `/wm`: open the mastery menu.
- `/wm_change <player_name> <weapon_id> <new_progress>`: change progress (operator only); use `current` for the held weapon.
- `/wm_reset_all <player> --confirm`: reset a player's masteries.
- `/wm_clean`: remove stored mastery for weapons the game no longer recognizes.

The menu hides unknown weapons but keeps their data, so their mastery returns if the corresponding pack or plugin is enabled again.

### Configuration

Edit `Hytale/UserData/Saves/<YourSave>/mods/ludwici_Weapon Mastery/WeaponMastery.json`.

| Option | Purpose |
| --- | --- |
| `ShowImproveMasteryNotification` | Toggle mastery notifications. |
| `MasteryRate` | Set the points awarded for kills. |
| `MasteryMode` | Use `"KILL"` (default) or `"DAMAGE"` to award progress on hits. |
| `MasteryChance` | Adjust the likelihood of mastery progress; 0.1–0.9 lowers it, and 1.1–2.0 raises it. |
| `IgnoredWeapons` | List weapon IDs to exclude, for example `"Weapon_Longsword_Flame"`. |
| `IgnoredRoles` | List entity roles to exclude, for example `"Boar"`. |
