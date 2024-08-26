In this article, you can find all the actions available in the game, along with their descriptions.

# Labor actions

Labor actions involve working in different locations to earn rewards, e.g., `labor farm`.

Detailed information on requirements as well as reward for each labor action is shown in the table below.

| Action name    | Required Level | AP Required | Gold Reward | Gold Per Level* | Materials Reward | Siege Contribution** |
| -------------- | -------------- | ----------- | ----------- | --------------- | ---------------- | -------------------- |
| **Mill**       | 0              | 6           | 40          | 2               | 0                | 0                    |
| **Workshop**   | 1              | 6           | 34          | 1               | 0                | 1                    |
| **Farm**       | 2              | 5           | 38          | 1               | 0                | 0                    |
| **Lumberyard** | 5              | 6           | 54          | 2               | 2                | 1                    |
| **Quarry**     | 6              | 7           | 78          | 3               | 3                | 1                    |
| **Forge**      | 7              | 6           | 61          | 2               | 0                | 2                    |


\* _Extra gold you receive for each level achieved (e.g., if you achieved 2nd level and **Gold Per Level** equals 2, you'll get extra 4 Gold)._   

\** _Points to consider during a fortress siege (the more points, the more reinforcements will be generated to support your fraction in the battle)._

# Craft actions

Using the craft action, you can upgrade the weapon or armor rank for your character. 

```
craft weapon
craft armor 
```

Your current weapon rank and armor rank are used in damage calculation. Additionally, each craft rank grants `+1 ATK` or `+1 DEF` respectively. There are 5 ranks currently available. 

The requirements for each rank are detailed in the table below.

| Rank | Gold Required | Materials Required |
| ----- | ------------- | ------------------ |
| 1     | 50            | 10                 |
| 2     | 150           | 30                 |
| 3     | 600           | 90                 |
| 4     | 1500          | 180                |
| 5     | 5000          | 400                |


# Buy-materials action

Using this action you can buy the required amount of materials, e.g. `buy-materials 10`. 

1 material base cost is `10 Gold`. However, holding a fortress  reduces the cost by 10% (the more fortresses you hold, the lower the cost will be). For example, if your fraction holds all 3 fortresses, 1 material will cost `7 Gold`.

# Siege actions

There are 3 fortresses to be besieged: northern, southern, and western.

However, when writing an action, you need to specify them as follows:

```
siege north
siege south
siege west
```

# Level-up actions

The actions allow you to level up your stats (HP, ATK, or DEF).

```
level-up hp 
level-up atk 
level-up def
```

The action grants `+1 ATK` or `+1 DEF` correspondingly. As for HP, it gives you `+10 MAX HP` as well as provides `+4 HP` regeneration before sieging a fortress.
