# Damage formula

Damage is calculated according to the formula:

$$ Damage=Attack × (1.6+0.1× WeaponRank) + BaseDamage $$

Where

* `Attack` – your character's `ATK` stat, which can be leveled up throughout the game.
* `WeaponRank` – the rank of your weapon, which can be increased through the `craft weapon` action.
* `BaseDamage` – the base damage value, set at `4` for all characters.

> [!NOTE]
> The final damage value is rounded down.

# Defence formula

Post-mitigation damage is calcultaed according to the formula below:

<p align="center">
<img src="https://github.com/user-attachments/assets/35fea241-1631-41a5-95a5-aba88326cd7b" alt="Post Mitigation Formula" width="35%"/>

Where

* `Damage` – the value obtained from the above damage calculation.
* `Defence` – your character's `DEF` stat, which can be leveled up throughout the game.
* Damage<sup>1.2+0.1×ArmorRank</sup>&nbsp; represents the reduction in damage after applying the defense.
* `0.1 × ArmorRank` – adds `0.1` for each armor rank you’ve achieved..
  
> [!NOTE]
> The final post-mitigation damage value is also rounded down.