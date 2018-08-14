# Enemies
***
![](https://github.com/YoBerg/DuCr/blob/master/resources/enemies/dummy.gif)
## Dummy
First Appearance: Tutorial

Health: 200 (This is the default and may vary.)

Damage: N/A
### AI:
None. (Oh wow your done for this time!)
***
![](https://github.com/YoBerg/DuCr/blob/master/resources/enemies/green_slime.gif)
## Green Slime
First Appearance: Zone 1 - 1

Health: 1 (This is the default and may vary.)

Damage: 1
### AI:
Moves every 2 turns. Picks a random direction (up, down, left, right) and attempts to move there. Cannot move through walls or other enemies.
***
![](https://github.com/YoBerg/DuCr/blob/master/resources/enemies/goblin.gif)
## Goblin
First Appearance: Zone 1 - 1

Health: 1 (This is the default and may vary.)

Damage: 2
### AI:
Moves every 2 turns. Follows the player if the player is within 11 steps, otherwise the goblin will pick a random direction (up, down, left, right). Cannot move through walls or other enemies.
***
![](https://github.com/YoBerg/DuCr/blob/master/resources/enemies/armored_goblin.gif)
## Armored Goblin
First Appearance: Zone 1 - 2

Health: 3 (This is the default and may vary.)

Damage: 2
### AI:
Moves every 2 turns. Follows the player if the player is within 11 steps, otherwise the goblin will pick a random direction (up, down, left, right). Cannot move through walls or other enemies.
***
![](https://github.com/YoBerg/DuCr/blob/master/resources/enemies/boss_goblin_king.gif)
## Goblin King
First Appearance: Zone 1 - BOSS

Health: 50 (This is the default and may vary.)

Damage: 1 (from 2 tile range), 2 (from adjacent range).
### AI:
Moves every 7 turns. Always follows the player. Cannot move through walls or other enemies. Can attack from 1 extra tile range at a decreased 1 damage. Adjacent attacks are half as likely to be blocked. Every 2 moves casts a special attack.
### Special Attacks:
- Summons up to 6 Goblins.
- Summons up to 2 Armored Goblins.
- Heals all enemies by 0.2 health. (player will be notified).
- Forces the player to lose a turn. (player will be notified).