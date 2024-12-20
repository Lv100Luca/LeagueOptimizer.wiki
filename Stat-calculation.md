# Overview Stats
For all stats in the game there are 3 variants of that stat:
- Base AD
- Bonus AD
- Total AD

for stats that reflect some sort of resource (e.g. Health or Mana) there are also variants for:

- Missing health
- Current health

Item or Spell effects can scale of any or multiple of these stats.

## Base Value
The `Base` value of a stat is a fixed value that cant be enhanced by things such as items or runes.
Most stats like Health and Attack Damage are champion specific and scale with the champions level, while stats like Movespeed is still champion specific but doesnt scale with level. 

Other stats like Ability Power or Crit Damage are universally set to 0 and 1.75 respetivly.

## Bonus Value
The `Bonus` Value is a sum of all increases to the stat from other sources like:

- Items
- Runes
- Champion Abilities

The Bonus value of a stat (ignoring any inate abilities) will have a defaukt of 0.

## Total Value
The `Total` Value of a stat is a sum of the `Base` and `Bonus` values.

Percent increases to a Stat (e.g. Rabadon's Deathcap) will take a percent of the `Total` stat and add it to the `Bonus` value.

## Current and Missing Stat

Current and Missing stats are used for stats that cna be lost and gained periodically (such as Health and Mana)

### Current Stat
The current stat is a snapshot of the stat at a given point in time. It is displayed as a number that usually is below the maximum of that stat.

The missing stat is calculated relative to the current and max stat.

# Calculation Formulas

## Stat Per Level
The value of a stat can be calculated using this formula:

$stat = base + bonus + (g * (n - 1) * (0.7025 + 0.0175 * (n - 1))$

- `base` = the starting value of the start. Saved as `base` in the champion.json. <br>
  Also the value this champ will have at level 1.
- `bonus` = the bonus value of that stat. From items runes and other sources.
- `g` = the growth statistic of the stat.
- `n` = current champion level.

This formula quadratically scales the growth stat so that higher levels give more of the `growth` stat.

```mermaid
xychart-beta
    title "Growth stat progression"
    x-axis "Level" [1, 2, 3, 4, 5, 6, 7, 8, 9, 10, 11, 12, 13, 14, 15, 16, 17, 18]
    y-axis "Stat total"
    line [0, 75.6, 157.425, 244.35, 336.225, 433.8, 537.825, 648.05, 766.15, 893.8, 1031.75, 1181.75, 1345.55, 1514.95, 1691.65, 1877.45, 2074.15, 2273.55]
```

- When leveling up from level 1 to level 2, the champion will gain 72% of the statistic's growth.
- When leveling up from level 9 to level 10, the champion will gain 100% of the statistic's growth.
- When leveling up from level 17 to level 18, the champion will gain 128% of the statistic's growth.

### Special Case: Attack Speed
The Attackspeed stat works a bit different. It calculates the `base` and `bonus` attack speed a bit differently while also factoring in the `AttackSpeedRatio`.

The AttackSpeed formula looks like this:

$TotalAttackSpeed = baseAs + (bonusAs + g * (n - 1) * (0.7025 + 0.0175 * (n - 1))) * AsRatio$

- `base` = The starting value of the start. Saved as `base` in the champion.json. <br>
  Also the value this champ will have at level 1.
- `bonusAs` = sum of any percent bonus attack speed gained explicitly from any source except leveling up
- `g` = percent bonus attack speed growth, gained explicitly from leveling up
- `n` = Current champion level.

## Resistances
### Calculating Effective Resistance
### Calculating Damage Reduction

```cs
public class Test {
{
```