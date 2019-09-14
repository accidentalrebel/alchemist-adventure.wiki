Welcome to the alchemist-adventure wiki!
-----
<br />

**Pseudo Code**
1. Player selects a quest.
2. Prep Phase -
    * Player buys ingredients.
    * Random party is generated, Player may reroll twice OR reroll for a fee.
3. Player enters Battle -
    * Turn order is established.
    * Each hero attacks on their individual turns.
    * Monster attacks on its turn.
4. Player crafts potions - 
    * select ingredients from the inventory and combine them.
    * _add a minigame for mixing, like tapping OR select the procedure of alchemy OR measure ingredients.*_
    * cooldown for creating potions while cauldron is cleaned.
5. Player gives a hero a potion by double tapping their icon.
6. Repeatedly support heroes until enemy is defeated.
7. Show rewards screen and obtain -
    * cash for buying ingredients.
    * fame for unlocking new heroes.
    * items for _discovering new potions_*.

-----
**Quests**
<br />
* Select a quest from the Quest Board
<table style="width:100%">
  <tr>
    <th>ID</th>
    <th>Name</th>
    <th>Description</th>
    <th>Party</th>
    <th>Rewards</th>
  </tr>
  <tr>
    <td>dungeon_1</td>
    <td>"Dark-ish Dungeon"</td>
    <td>"a pretty dark dungeon"</td>
    <td>Hero Class</td>
    <td> - cash<br />
- fame<br />
- items<br />
</td>
  </tr>
</table>

-----
**Ingredients**
* Base - used in all potions and determines the quality.
    * Water - the cheapest base, adds nothing to the potion effects.
    * Wine - a fine wine, adds +2 to the potion effects.
    * Oil/Blood - obtained from the monster, adds either a positive, normal or negative potion effect. 
* Herb - a healing herb used for medical purposes.
* Mushroom - a mysterious mushroom with strengthening properties.
* Venom - obtained from poisonous creatures, highly toxic.

**Prices**
* Water 2G
* Wine 7G
* Herb 5G
* Mushroom 7G

**Potions**
* HP Potion - replenishes HP by +2.
* Atk Potion - increases Atk for a turn by +1.
* Cure Poison - cures poison status.

**Potion Recipes** 
* HP Potion - Base + Herb.
* Atk Potion - Base + Mushroom.
* Cure Potion - Base + Herb/Powder + Venom.
 <br> _e.g. </br>
 <br>   water + herb = HP +2 potion.  </br>
 <br>   wine + mushroom = Atk +3 for 1 turn.  </br>
 <br>   oil + herb + venom = failed cure._</br>
-----

**Heroes**
 _stat values still subject to change*_
<table style="width:100%">
  <tr>
    <th>Job Class</th>
    <th>HP</th>
    <th>ATK</th>
    <th>Status</th>
    <th>Speed/Timer</th>
  </tr>
  <tr>
    <td>Mage</td>
    <td>3</td>
    <td>7</td>
    <td>-</td>
    <td>20secs</td>
  </tr>
  <tr>
    <td>Knight</td>
    <td>6</td>
    <td>5</td>
    <td>-</td>
    <td>15secs</td>
  </tr>
  <tr>
    <td>Archer</td>
    <td>5</td>
    <td>6</td>
    <td>-</td>
    <td>10secs</td>
  </tr>
</table>

* Players will unlock more classes with their _fame_.

<br />

**Enemies**
 _stat values still subject to change*_
<table style="width:100%">
  <tr>
    <th>Monster Type</th>
    <th>HP</th>
    <th>ATK</th>
    <th>Status</th>
    <th>Speed/Timer</th>
  </tr>
  <tr>
    <td>Slime</td>
    <td>20</td>
    <td>1</td>
    <td>-</td>
    <td>18secs</td>
  </tr>
  <tr>
    <td>Snake</td>
    <td>50</td>
    <td>2</td>
    <td>-</td>
    <td>18secs</td>
  </tr>
</table>

-----


