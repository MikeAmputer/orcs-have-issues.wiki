If you want to play the game for the very first time, get familiar with this article to learn all the important peculiarities. 

First, you need to create a [new issue](https://github.com/MikeAmputer/orcs-have-issues/issues/new/choose).

Then you need to choose a character to play as –– orc or human. As they have different abilities, the initial gameplay steps will be explained individually for each one.

# Starting as a human

To play as human, click **"Get started"** next to the corresponding line.

<p align="center">
<img src="https://github.com/user-attachments/assets/767631f9-b31f-44eb-b96c-5dc0e4167174" alt="Get started as human" width="80%"/>
</p>

Here, enter a name for your human character in the **Add a title** field, and optionally, write a short description.

<p align="center">
<img src="https://github.com/user-attachments/assets/7ee6e147-cb99-4557-95f4-39ad0108a2f3" alt="New human" width="55%"/>
</p>

> You can increase your max HP (health points) if others react with a heart emoji to your character description. 

You'll receive +1 max HP per each reaction up to the first 5 reactions. If you receive more than 5 hearts, you'll unlock extra perks. 

Additionally, if you star this repository, you'll gain +1 attack and +1 defense. 

> [!NOTE] 
> To see the full list of community perks, check out this article.

Once you've created the character, it will have the following stats: 

 - HP (health points): 100
 - AP (action points): 10
 - DEF (defense): 1 (for the human race only)
 - ATK (attacks): 1 (for the orc racw only)
 - Exp (experience) and the other stats: 0

In this case, the recommended actions to start with are mentioned in the character template. They are:

```
labor mill
fight spider-lair
siege west
```
Let's comment on each action:

 - `labor mill`: working on a mill, requires 6 AP.
 -  `fight spider-lair`: fighting with spiders, requires 4 AP and 66 HP.
 -  `siege west`: besieging the western fortress, requires no AP. However, after fighting with spiders, HP will be restored by 20 points. Since this is a multiplayer action, the required HP will depend on the number of participants.

Besieging the fortress is important as it can provide numerous perks. You can find a detailed description of all the sieging perks in this article.

Thus, once the actions have been executed, your character state will look as follows:

<p align="center">
<img src="https://github.com/user-attachments/assets/e73fb34b-acf5-4c63-a740-cb6c00a0fbc7" alt="First day stats" width="60%"/>

In the top block you may find your current character status after all the actions have been executed.

> [!IMPORTANT]
> All the actions are executed once a day at 00:00 UTC.

The **Logs** section shows what happens as the result of the actions.

Here, you may notice that `fight spider-lair` required 47 HP instead of 66 HP. This happened because the damage was partially mitigated by your character's defense.

Alternatively, if your character description received 1 heart reaction and you starred the repository, you may consider fighting goblins `fight goblin-camp 2` twice instead of working on the mill and fighting spiders as it will help you to reach the 1st level faster.

<p align="center">
<img src="https://github.com/user-attachments/assets/90aee72c-819a-4e16-9cb7-9dea95d921f6" alt="First day with goblins" width="60%"/>

With this action, you'll receive 18 Exp compared to 7 Exp from the previous option.

For day 2, it'd be more beneficial to include both `labor mill` and `fight goblin-camp`. Therefore, you'll achieve the 1st level in the most effective way:

```
labor mill
fight goblin-camp
siege west
```

> [!NOTE]
> To execute a next-day action, you can either put it in a new comment or edit the existing one.

<p align="center">
<img src="https://github.com/user-attachments/assets/fbf7b2d4-de6b-4ee9-8b03-996ef9807bb0" alt="1st levelup" width="60%"/>

Later on, it may be more advantageous to combine fighting with working on the mill, as it will develop all of your character's skills and abilities.

The list of all available actions can be found in this article.