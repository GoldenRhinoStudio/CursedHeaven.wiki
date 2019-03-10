This section is a living document about the design of our videogame. Here, you can find our game plot, mechanics explained, maps, enemies, items... Everything we include from now on will be added here.

*IMPORTANT: The art used in all the examples of displays is not the one we will use in the game*
# Content of the section
* [Overview](#overview)
* [Plot](#plot)
* [Game pillars](#game-pillars)
* [Game flow](#game-flow)
    * [Dungeon exploration](#target-hardware)
    * [Boss fight](#target-software)
    * [Outside the dungeon](#outside-the-dungeon)
* [Gameplay](#gameplay)
    * [Objectives](#objectives)
    * [Win/Loss conditions](#win/loss-conditions)
    * [Gameplay systems](#gameplay-systems)
* [Elements and features](#elements-and-features)
    * [Characters](#characters)
         * [Playable characters](#playable-characters)
         * [NPCs](#npcs)
    * [Enemies](#enemies)
         * [Common enemies](#common-enemies)
         * [Bosses](#bosses) 
    * [Items](#items)
    * [Balancing the game](#balancing-the-game)
* [Map](#map)
    * [Levels](#levels)
         * [Open Land](#open-land)
         * [Greenmount](#greenmount)   
         * [Skycrown](#skycrown)
         * [Angelica](#angelica)
* [Tutorial](#tutorial)
* [Controls](#controls)


# Overview
![Cursed Skies](https://github.com/GoldenRhinoStudio/CursedHeaven/blob/master/Images/GDD/Cursed_skies.jpg)
Cursed Heaven is an isometric dungeon crawler game that uses the Final Fantasy art style adapted to our new mechanics and plot. It is a dynamic game of dungeon exploration and combat that can be replayed several times to complete the 100% of the quests. It will take 20/25 minutes to complete the main quest.

The player will have to do different strategies for every character he chooses, think new strategies every time and adapt to the environment. When the main story is over, the player will be able to replay the maps to complete secondary quests and upgrade its character.

# Plot
Our hero, Uriel, the story takes place in the remote kingdom of Bishopcastle. He is a subordinate of the kingdom army captain. He fought and won many battles. But one year, the blue bane appeared a strange disease that killed almost everybody. Uriel was one of the fallen. But, luckily, Bishopcastle people don't stop existing when they die. Their energy materializes in Angelica, the Heaven Reign.

When Uriel enters the lower level of Angelica, a strange old man approaches him and hands him a red stone surrounded by fire. He tells him that this stone is the heart of the Heaven reign and the fact that it's missing is causing trouble in Bishopcastle and in Angelica. The only option to save the world is to place the stone in the city king throne. The old man complains that he is too old to take care of that mission so Uriel accepts it.

With that, a journey to the capital city of Angelica begins. The dead hero has to face numberless monsters and demons while he ascends but finally, he gets to his goal. When he enters the throne room, he sees a familiar silhouette, the old man who entrusted him the mission of saving the world. When he removes his hood and reveals his face, Uriel realizes who that man is. He is Exodus, the demon king, who for centuries have been trying to conquer Heaven. To do so, he needed to destroy the Heart of the Realm that his minions had stolen for him in the throne room. But he couldn't get it there himself so he tricked Uriel to do so. When the hero finds out, a fierce combat starts and Uriel is victorious, saving the destiny of the world. But there still are some monsters around Heaven so he is sent by the King to kill them all.

# Game pillars
- **Dungeon exploration:** the main pillar of the game is dungeon exploration, finding items, defeating enemies, completing quests...
- **Real-time combat:** in this game, we have fast, frenetic combat. It is really important to dodge projectiles, move around enemies, using abilities, managing your mana resources...
- **Replayability:** even when the main plot is over, you can go back to the lower levels to complete quests and find hidden objects. Replaying the game will allow the player to upgrade the character beyond its' possibilities. 
# Game flow
## Dungeon exploration
<table>
<tbody>
<tr>
<td rowspan="2" align="center"><img src="https://raw.githubusercontent.com/GoldenRhinoStudio/CursedHeaven/master/Images/GDD/Merveille.png" width="1000" /></td>
  <td>
    Every time a new dungeon floor is entered, the player appears in the floor starting room. From that room, there will be some bridges that connect to other islands. Each island will contain different enemies, items and secrets. Once the island is clear, new bridges will spawn to take the player to another island. The player can choose between finding the right path to the boss room or exploring everything. Once the boss room is found, the next game step starts.
  </td>
</tr>
</tbody>
</table>

## Boss fight

<table>
<tbody>
<tr>
<td rowspan="2" align="center"><img src="https://raw.githubusercontent.com/GoldenRhinoStudio/CursedHeaven/master/Images/GDD/boss.jpg" width="760" /></td>
  <td>
   The boss fight takes place in the boss room of the level. Before entering the room, a chest will spawn with a reward for completing the dungeon part of the level. Then, the boss will spawn and attack the player with different attack patterns. Once the boss is defeated, the player will regenerate to full health and a portal to the overworld will appear.
  </td>
</tr>
</tbody>
</table>

## Outside the dungeon 

<table>
<tbody>
<tr>
<td rowspan="2" align="center"><img src="https://raw.githubusercontent.com/GoldenRhinoStudio/CursedHeaven/master/Images/GDD/map.jpg" width="780" /></td>
  <td>
    Entering the portal at the boss fight will take the character to the general map, where the shop can be entered. Inside it, the player has the possibility of buying and selling items to upgrade itself. When the main story is over, this map will be used to select the dungeon floor that will be entered. Here will also appear the old man that gives you quests.
  </td>
</tr>
</tbody>
</table>

# Gameplay
## Objectives
<img src="https://raw.githubusercontent.com/GoldenRhinoStudio/CursedHeaven/master/Images/GDD/royal_mamausa.jpg" width="200" />

_Fire Life Stone_

The game main objective is to deliver the Fire Life Stone to the king of the Angelica, the Heavens' capital, to release the skies from the terrible curse that devastates it. To do so, you will have to carry it from the gates of heaven to the top and hand it over to the king. 
There are also minor objectives presented in the quest form. This will be randomly chosen from a quest pool and given to the player by an old mystery man.
## Win/Loss conditions
The player will have to defeat the final boss of that dungeon, having the main goal to pass through all dungeons until he reaches the final boss in Angelica. Even though the player has completed a dungeon, the player can keep playing the dungeon to complete secondary side quests.

If the character life points get to 0, he will die and be teleported to the beginning of that level.
## Gameplay systems
The gameplay of the game is based on exploration and combat.

**Exploration**

Exploration is the main core of this game so it has to be really well designed to make it enjoyable. Moving around and looking everywhere is really important. There are hidden chests and quests that encourage exploration. Completing the 100% of a level will allow you to earn more rewards to upgrade your character faster. 

**Combat**

Combat is the other main core of the game and is really attached to exploration. Almost every room, there will be a certain amount of enemies you will have to defeat using your normal attack and character abilities. If you get hit by an enemy attack or you touch it, the character will lose some HP (health points). If your HP reaches 0, you die and have to restart the level you were playing. If you hit an enemy with a basic attack, you inflict him some damage and also knockback him a little. Character abilities are helpful in different ways to beat combats easily.
In addition, at the end of every level, there is a boss fight. Bosses have specific attack patterns and huge amounts of life, damage, and resistance. If you defeat them, you will be fully healed and rewarded with a large sum of gold coins.

**Law system**

At de beginning of every level, the Law Master will appear and tell you a law to follow for that floor. If you break it, you will die, restarting the level. The law will be randomly choosen. In the tutorial floor, the law will be introduced in a more advanced stage of the level. The possible laws are:
<table>
<tbody>
<tr>
<th>Law 1</th>
<th align="left">You can't use the Q ability</th>
</tr>
<tr>
<th>Law 2</th>
<th align="left">You can't use your E ability</th>
</tr>
<tr>
<th>Law 3</th>
<th align="left">You must have been in every room before entering the boss fight</th>
</tr>
<tr>
<th>Law 4</th>
<th align="left">You can't lose more than 50% health per room</th>
</tr>
</tbody>
</table>

# Elements and features
## Characters
### Playable characters

#### Dark Mage
<table>
<tbody>
<tr>
<td rowspan="2" align="center"><img src="https://raw.githubusercontent.com/GoldenRhinoStudio/CursedHeaven/master/Images/Art%20Bible/Sprites/Characters/BlackMageB.png" /></td>
<th>Damage</th>
<th>Resistance</th>
<th>HP</th>
<th>Speed</th>
</tr>
<tr>
<td align="center">200</td>
<td align="center">50</td>
<td align="center">100</td>
<td align="center">200</td>
</tr>
</tbody>
</table>
<table>
<tbody>
<tr>
<th colspan="2">Abilities</th>
<th>Cooldown</th>
<th>Power</th>
<th colspan="3">Description</th>
</tr>
<tr>
<td align="center">Fire Ball</td>
<td align="center"><img src="https://github.com/GoldenRhinoStudio/CursedHeaven/blob/master/Images/Art%20Bible/Sprites/Other/FireB.jpg" height="50" /></td>
<td align="center">0</td>
<td align="center">200 DMG</td>
<td colspan="3" width="400">The player basic attack that summons a fire ball.</td>
</tr>
<tr>
<td align="center">Fire Area</td>
<td align="center"><img src="https://github.com/GoldenRhinoStudio/CursedHeaven/blob/master/Images/Art%20Bible/Sprites/Other/FireA.png" height="50" /></td>
<td align="center">10s</td>
<td align="center">100 DMG</td>
<td colspan="3" width="400">The player summons an attack of fire from the ground.</td>
</tr>
<tr>
<td align="center">Speed+</td>
<td align="center"><img src="https://github.com/GoldenRhinoStudio/CursedHeaven/blob/master/Images/Art%20Bible/Sprites/Other/SpeedU.png" height="50" /></td>
<td align="center">15s</td>
<td align="center">+200% Speed</td>
<td colspan="3" width="400">The player has 5s of extra movement speed.</td>
</tr>
</tbody>
</table>

#### Rogue
<table>
<tbody>
<tr>
<td rowspan="2" align="center"><img src="https://raw.githubusercontent.com/GoldenRhinoStudio/CursedHeaven/master/Images/Art%20Bible/Sprites/Characters/RogueB.png" width="29" height="42" /></td>
<th>Damage</th>
<th>Resistance</th>
<th>HP</th>
<th>Speed</th>
</tr>
<tr>
<td align="center">200</td>
<td align="center">50</td>
<td align="center">100</td>
<td align="center">200</td>
</tr>
</tbody>
</table>
<table>
<tbody>
<tr>
<th colspan="2">Abilities</th>
<th>Cooldown</th>
<th>Power</th>
<th colspan="3">Description</th>
</tr>
<tr>
<td align="center">Color Fist</td>
<td align="center"><img src="https://github.com/GoldenRhinoStudio/CursedHeaven/blob/master/Images/Art%20Bible/Sprites/Other/Punch.jpg" height="50" /></td>
<td align="center">0</td>
<td align="center">200 DMG</td>
<td colspan="3" width="400">The player basic attack that punches the enemies.</td>
</tr>
<tr>
<td align="center">Atk Speed+</td>
<td align="center"><img src="https://github.com/GoldenRhinoStudio/CursedHeaven/blob/master/Images/Art%20Bible/Sprites/Other/hand1.jpg" height="50" /></td>
<td align="center">15s</td>
<td align="center">+150% DMG</td>
<td colspan="3" width="400">The speed of the basic attack increases during 5s.</td>
</tr>
<tr>
<td align="center">Life Steal</td>
<td align="center"><img src="https://github.com/GoldenRhinoStudio/CursedHeaven/blob/master/Images/Art%20Bible/Sprites/Other/lifes.png" height="50" /></td>
<td align="center">25s</td>
<td align="center">+5HP/ Unit</td>
<td colspan="3" width="400">The player steals 5HP for every Unit it hits during 5s.</td>
</tr>
</tbody>
</table>

#### Dragoon Knight
<table>
<tbody>
<tr>
<td rowspan="2" align="center"><img src="https://raw.githubusercontent.com/GoldenRhinoStudio/CursedHeaven/master/Images/Art%20Bible/Sprites/Characters/DragonKnB.png" width="29" height="42" /></td>
<th>Damage</th>
<th>Resistance</th>
<th>HP</th>
<th>Speed</th>
</tr>
<tr>
<td align="center">150</td>
<td align="center">100</td>
<td align="center">200</td>
<td align="center">100</td>
</tr>
</tbody>
</table>
<table>
<tbody>
<tr>
<th colspan="2">Abilities</th>
<th>Cooldown</th>
<th>Power</th>
<th colspan="3">Description</th>
</tr>
<tr>
<td align="center">Sword</td>
<td align="center"><img src="https://github.com/GoldenRhinoStudio/CursedHeaven/blob/master/Images/Art%20Bible/Sprites/Other/sword.png" height="50" /></td>
<td align="center">0s</td>
<td align="center">150 DMG</td>
<td colspan="3" width="400">The player basic attack is to&nbsp;slash with his sword.</td>
</tr>
<tr>
<td align="center">Dash</td>
<td align="center"><img src="https://github.com/GoldenRhinoStudio/CursedHeaven/blob/master/Images/Art%20Bible/Sprites/Other/dash.png" height="50" /></td>
<td align="center">5s</td>
<td align="center">0</td>
<td colspan="3" width="400">The player dashes a short distance.</td>
</tr>
<tr>
<td align="center">Rage</td>
<td align="center"><img src="https://github.com/GoldenRhinoStudio/CursedHeaven/blob/master/Images/Art%20Bible/Sprites/Other/rage.png" height="50" /></td>
<td align="center">25s</td>
<td align="center">+100 DMG</td>
<td colspan="3" width="400">The player increases his damage during 5s.</td>
</tr>
</tbody>
</table>

#### Tank
<table>
<tbody>
<tr>
<td rowspan="2" align="center"><img src="https://raw.githubusercontent.com/GoldenRhinoStudio/CursedHeaven/master/Images/Art%20Bible/Sprites/Characters/TitanB.png" width="29" height="42" /></td>
<th>Damage</th>
<th>Resistance</th>
<th>HP</th>
<th>Speed</th>
</tr>
<tr>
<td align="center">100</td>
<td align="center">200</td>
<td align="center">200</td>
<td align="center">50</td>
</tr>
</tbody>
</table>
<table>
<tbody>
<tr>
<th colspan="2">Abilities</th>
<th>Cooldown</th>
<th>Power</th>
<th colspan="3">Description</th>
</tr>
<tr>
<td align="center">Fist</td>
<td align="center"><img src="https://github.com/GoldenRhinoStudio/CursedHeaven/blob/master/Images/Art%20Bible/Sprites/Other/Punch.jpg" height="50" /></td>
<td align="center">0s</td>
<td align="center">100 DMG</td>
<td colspan="3" width="400">The player basic attack is to&nbsp;slash with his sword.</td>
</tr>
<tr>
<td align="center">Smash</td>
<td align="center"><img src="https://github.com/GoldenRhinoStudio/CursedHeaven/blob/master/Images/Art%20Bible/Sprites/Other/rock.png" height="50" /></td>
<td align="center">15s</td>
<td align="center">1500 DMG</td>
<td colspan="3" width="400">The player smashes the ground in the character area.</td>
</tr>
<tr>
<td align="center">Resistance</td>
<td align="center"><img src="https://github.com/GoldenRhinoStudio/CursedHeaven/blob/master/Images/Art%20Bible/Sprites/Other/res.png" height="50" /></td>
<td align="center">20s</td>
<td align="center">+100 RES</td>
<td colspan="3" width="400">The player increases his resistance during 5s.</td>
</tr>
</tbody>
</table>

### NPCs
#### Judge
<img src="https://raw.githubusercontent.com/GoldenRhinoStudio/CursedHeaven/master/Images/GDD/Judge.png" height="30" />

This Royal Knight will be the judge who will establish the rules before each battle that the player will face.

#### Old man
![](https://raw.githubusercontent.com/GoldenRhinoStudio/CursedHeaven/master/Images/Art%20Bible/Sprites/Characters/DogaB.png)

This Old man will appear to the player and give him the main mission of returning the Fire Life Stone to the top of Angelica Reign.

#### Seller
<img src="https://raw.githubusercontent.com/GoldenRhinoStudio/CursedHeaven/master/Images/Art%20Bible/Sprites/Characters/ShopkS.png" height="40" />

This Seller will be located in the shop and will sell the player items to upgrade his equipment, abilities and stats.

## Enemies
### Common enemies
#### Slime
<table>
<tbody>
<tr>
<td rowspan="2" align="center"><img src="https://raw.githubusercontent.com/GoldenRhinoStudio/CursedHeaven/master/Images/GDD/Slime.jpg"  width="30"/></td>
<th>Damage</th>
<th>Resistance</th>
<th>HP</th>
<th>Speed</th>
<th>Sight</th>
<th>Range</th>
</tr>
<tr>
<td align="center">5</td>
<td align="center">50</td>
<td align="center">1000</td>
<td align="center">50</td>
<td align="center">300</td>
<td align="center">50</td>
</tr>
</tbody>
</table>

#### Skeleton
<table>
<tbody>
<tr>
<td rowspan="2" align="center"><img src="https://raw.githubusercontent.com/GoldenRhinoStudio/CursedHeaven/master/Images/GDD/Skeleton.jpg"  width="30"/></td>
<th>Damage</th>
<th>Resistance</th>
<th>HP</th>
<th>Speed</th>
<th>Sight</th>
<th>Range</th>
</tr>
<tr>
<td align="center">15</td>
<td align="center">150</td>
<td align="center">500</td>
<td align="center">150</td>
<td align="center">100</td>
<td align="center">400</td>
</tr>
</tbody>
</table>

#### Tonberry
<table>
<tbody>
<tr>
<td rowspan="2" align="center"><img src="https://raw.githubusercontent.com/GoldenRhinoStudio/CursedHeaven/master/Images/GDD/Tonberry.jpg"  width="30"/></td>
<th>Damage</th>
<th>Resistance</th>
<th>HP</th>
<th>Speed</th>
<th>Sight</th>
<th>Range</th>
</tr>
<tr>
<td align="center">10</td>
<td align="center">100</td>
<td align="center">900</td>
<td align="center">100</td>
<td align="center">500</td>
<td align="center">200</td>
</tr>
</tbody>
</table>

#### Werewolf
<table>
<tbody>
<tr>
<td rowspan="2" align="center"><img src="https://raw.githubusercontent.com/GoldenRhinoStudio/CursedHeaven/master/Images/GDD/Werewolf.jpg" width="30" /></td>
<th>Damage</th>
<th>Resistance</th>
<th>HP</th>
<th>Speed</th>
<th>Sight</th>
<th>Range</th>
</tr>
<tr>
<td align="center">20</td>
<td align="center">200</td>
<td align="center">300</td>
<td align="center">200</td>
<td align="center">1000</td>
<td align="center">100</td>
</tr>
</tbody>
</table>

### Bosses
#### MindFlyer
<table>
<tbody>
<tr>
<td rowspan="2" align="center"><img src="https://raw.githubusercontent.com/GoldenRhinoStudio/CursedHeaven/master/Images/GDD/MindFlyer.JPG" width="20" /></td>
<th>Damage</th>
<th>Resistance</th>
<th>HP</th>
<th>Speed</th>
<th>Range</th>
</tr>
<tr>
<td align="center">25</td>
<td align="center">100</td>
<td align="center">1500</td>
<td align="center">25</td>
<td align="center">50</td>
</tr>
</tbody>
</table>

#### Velius
<table>
<tbody>
<tr>
<td rowspan="2" align="center"><img src="https://raw.githubusercontent.com/GoldenRhinoStudio/CursedHeaven/master/Images/GDD/Velius.JPG" width="40" /></td>
<th>Damage</th>
<th>Resistance</th>
<th>HP</th>
<th>Speed</th>
<th>Range</th>
</tr>
<tr>
<td align="center">20</td>
<td align="center">100</td>
<td align="center">1750</td>
<td align="center">50</td>
<td align="center">100</td>
</tr>
</tbody>
</table>

#### Malboro
<table>
<tbody>
<tr>
<td rowspan="2" align="center"><img src="https://github.com/GoldenRhinoStudio/CursedHeaven/blob/master/Images/Art%20Bible/Sprites/Bosses/MalboroC.png" width="40" /></td>
<th>Damage</th>
<th>Resistance</th>
<th>HP</th>
<th>Speed</th>
<th>Range</th>
</tr>
<tr>
<td align="center">15</td>
<td align="center">150</td>
<td align="center">2000</td>
<td align="center">25</td>
<td align="center">200</td>
</tr>
</tbody>
</table>

#### Exodus
<table>
<tbody>
<tr>
<td rowspan="2" align="center"><img src="https://raw.githubusercontent.com/GoldenRhinoStudio/CursedHeaven/master/Images/GDD/Exodus.jpg" width="60" /></td>
<th>Damage</th>
<th>Resistance</th>
<th>HP</th>
<th>Speed</th>
<th>Range</th>
</tr>
<tr>
<td align="center">40</td>
<td align="center">150</td>
<td align="center">4000</td>
<td align="center">0</td>
<td align="center">300</td>
</tr>
</tbody>
</table>

## Items
There will be 7 different items to buy and collect that upgrade the character stats. The player can buy each item 3 times, and each of them is more powerful yet more expensive.

#### Boots of Utility
<table>
<tbody>
<tr>
<td rowspan="2" align="center"><img src="https://github.com/GoldenRhinoStudio/CursedHeaven/blob/master/Images/Art%20Bible/Sprites/Other/boots.jpg"  width="50"/></td>
<th>Cost</th>
<th>Stats</th>
</tr>
<tr>
<td align="center">100 gold</td>
<td align="center">+25% speed</td>
</tr>
</tbody>
</table>

#### Iron Sword
<table>
<tbody>
<tr>
<td rowspan="2" align="center"><img src="https://github.com/GoldenRhinoStudio/CursedHeaven/blob/master/Images/Art%20Bible/Sprites/Other/sword.png"  width="30"/></td>
<th>Cost</th>
<th>Stats</th>
</tr>
<tr>
<td align="center">300 gold</td>
<td align="center">+10% basic damage</td>
</tr>
</tbody>
</table>

#### Sacred Heart
<table>
<tbody>
<tr>
<td rowspan="2" align="center"><img src="https://github.com/GoldenRhinoStudio/CursedHeaven/blob/master/Images/Art%20Bible/Sprites/Other/heart.png"  width="30"/></td>
<th>Cost</th>
<th>Stats</th>
</tr>
<tr>
<td align="center">200 gold</td>
<td align="center">+25 HP</td>
</tr>
</tbody>
</table>

#### Light armor
<table>
<tbody>
<tr>
<td rowspan="2" align="center"><img src="https://github.com/GoldenRhinoStudio/CursedHeaven/blob/master/Images/Art%20Bible/Sprites/Other/chest.png"  width="50"/></td>
<th>Cost</th>
<th>Stats</th>
</tr>
<tr>
<td align="center">500 gold</td>
<td align="center">+25 resistance</td>
</tr>
</tbody>
</table>

#### Hourglass
<table>
<tbody>
<tr>
<td rowspan="2" align="center"><img src="https://github.com/GoldenRhinoStudio/CursedHeaven/blob/master/Images/Art%20Bible/Sprites/Other/hour.png"  width="30"/></td>
<th>Cost</th>
<th>Stats</th>
</tr>
<tr>
<td align="center">1000 gold</td>
<td align="center">+20% cooldown reduction</td>
</tr>
</tbody>
</table>

#### Wisdom book
<table>
<tbody>
<tr>
<td rowspan="2" align="center"><img src="https://github.com/GoldenRhinoStudio/CursedHeaven/blob/master/Images/Art%20Bible/Sprites/Other/book.png"  width="50"/></td>
<th>Cost</th>
<th>Stats</th>
</tr>
<tr>
<td align="center">1500</td>
<td align="center">increases ability power (effect depends on ability)</td>
</tr>
</tbody>
</table>

#### Healing potion
<table>
<tbody>
<tr>
<td rowspan="2" align="center"><img src="https://github.com/GoldenRhinoStudio/CursedHeaven/blob/master/Images/Art%20Bible/Sprites/Other/potion.png"  width="30"/></td>
<th>Cost</th>
<th>Stats</th>
</tr>
<tr>
<td align="center">100</td>
<td align="center">heals 25% of total HP (1 use)</td>
</tr>
</tbody>
</table>

## Balancing the game
As there are a lot of character, enemies, stats, items... We need a really good game balancing to make it fair and challenging. To do so, every time one of the listed things above is implemented, we will test it in every possible situation. Then we will adjust the numbers to make it as we want them to be. When the final result pleases us, we will include it to the game.

# Map
## Levels
### Open Land
![](https://github.com/GoldenRhinoStudio/CursedHeaven/blob/master/Images/GDD/Basicmap_1.jpg)

First level general concept map, also used as a tutorial.
### Greenmount
![](https://github.com/GoldenRhinoStudio/CursedHeaven/blob/master/Images/GDD/Basicmap_2.jpg)

Second level map, more elaborated. Higher exploration possibilities and harder enemies.
### Skycrown
![](https://github.com/GoldenRhinoStudio/CursedHeaven/blob/master/Images/GDD/Basicmap_3.jpg)

Last full playable map, much harder enemies but higher rewards.
### Angelica
![](https://github.com/GoldenRhinoStudio/CursedHeaven/blob/master/Images/GDD/Basicmap_4.jpg)

Final boss map. Only the last fight room.
# Tutorial
The game tutorial will take place in the first level map, after the conversation with the mysterious old man. There are three linear rooms that will teach the player the main mechanics to play the game properly. The first room to learn movement mechanics, the second one for combat and abilities and the third one to introduce the dungeon exploration mechanic.

# Controls
Controls below are the default ones, the player will have the option to reassign them the way he wants.

**Keyboard**

- **W , A , S , D** for movement

- **Spacebar** for basic attacks/select menu options

- **Q , E** for character abilities

- **1** for active items

- **Esc** for menus

**Controller**

- **Joystick** for movement

- **A** for basic attacks/select menu options

- **X , B** for character abilities

- **Y** for active items

- **Start** for menus

























<div align="center"><a href="https://github.com/GoldenRhinoStudio/CursedHeaven/wiki/General-analysis-of-Final-Fantasy-Tactics-Advance" alt="< Previous")> < Previous</a> | <a href="#content-of-the-section" alt="Top")> Top</a> | <a href="https://github.com/GoldenRhinoStudio/CursedHeaven/wiki/UI-Document" alt="Next >")> Next ></a> </div>