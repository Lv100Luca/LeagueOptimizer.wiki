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
### Special Case: Attack Speed
## Resistances
### Calculating Effective Resistance
### Calculating Damage Reduction