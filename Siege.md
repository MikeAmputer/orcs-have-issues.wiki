# Simulation
There are 3 fortresses (Southern, Northern, and Western) to besiege. Fortress sieging takes place at the end of each day, after all other actions have been executed, provided you’ve selected the corresponding action for the day. 

Before the siege begins, each participant recovers 20% of their MAX HP and `+4 HP` for every level-up they've achieved.

Certain `labor` actions grant you siege contribution points which generate reinforcements (units) to support your faction in the battle. 

Check [this table](#reinforcement-types) to see how many contribution points are needed to recruit units for each faction.

Additionally, the stats for all types of Human faction units can be found in [this table](#human-faction-reinforcements). The stats for Orc faction units is shown in [this table](#orc-faction-reinforcements).

Once units for each faction have been recruited, all players and units are organized into battles consisting of 5. The winners of these battles then face off again in groups of 5 and so on until a faction wins.


In these battles, participants are grouped by their levels: top-level Humans face top-level Orcs, middle-level Humans battle middle-level Orcs, and so on.

For odd-numbered battles, the sorting is based on level. However, in even-numbered battles, the sorting is random.

# Reinforcement

## Reinforcement types

| Points Required | Orc Unit           | Human Unit         |
|--------------------|-------------------------|-------------------------|
| 2                  | Raider                | Militia            |
| 4                  | Headhunter            | Footman            |
| 7                  | Berserker             | Knight             |
| 12                 | Blademaster           | Paladin            |
| 20                 | Chieftain             | Captain            |


## Human faction reinforcements

| Unit       | Level | HP  | Damage | Defense |
|-----------------|-------|-----|--------|---------|
| **Militia**    | 1     | 80  | 6      | 1       |
| **Footman**    | 3     | 95  | 9      | 4       |
| **Knight**     | 5     | 105 | 14     | 6       |
| **Paladin**    | 7     | 115 | 18     | 8       |
| **Captain**    | 10    | 135 | 24     | 11      |


## Orc faction reinforcements

| Unit        | Level | HP  | Damage | Defense |
|------------------|-------|-----|--------|---------|
| **Raider**        | 1     | 80  | 6      | 1       |
| **Headhunter**    | 3     | 90  | 11     | 3       |
| **Berserker**     | 5     | 100 | 16     | 5       |
| **Blademaster**   | 7     | 110 | 20     | 7       |
| **Chieftain**     | 10    | 130 | 26     | 10      |

When you defeat any unit, you'll earn EXP calculated using the formula:

$$
\text{EXP Reward} = 5 + \text{Reinforcement Level} \times 3 
$$

EXP for defeating real players from the opposing faction is also calculated using this formula.


# Fortress Perks

There're 3 fortresses, each granting unique perks to those who besiege them::

* **Southern**: grants `+15 HP` and a `-10 %` decrease in material cost.
* **Northern**: grants `+1 ATK` and a `-10 %` decrease in material cost.
* **Western**: grants `+1 DEF` and a `-10 %` decrease in material cost.

As fortress sieging occurs at the end of the day, perks for fortress holding are applied on the next day (including the next-day seige).