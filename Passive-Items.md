## <sup><img src="https://github.com/Alecontin/ARAOI/blob/Repentance/resources/gfx/items/collectibles/blessings_petal.png?raw=true" width=64 align="top"/></sup>Blessing's Petal![Q2](https://github.com/user-attachments/assets/8dace872-7d0d-41db-83cb-526d59a33697)
- +0.35 Tears.
- +1 Luck.
- Spawns a random pickup at the start of the next run.
- Pickups can be any variant of: Coin, Key, Bomb, Heart, Battery, Chest
- Locust: Small white locust that deals 0.5x Isaac's damage.

  - When picking up Eden's Blessing, the Tears stat given by Blessing's Petal will be removed.
  - This item can spawn every type of chest, and I really mean EVERY type of chest, including Mom's Chest. However, that is extremely rare.

## <sup><img src="https://github.com/Alecontin/ARAOI/blob/Repentance/resources/gfx/items/collectibles/duality_halo.png?raw=true" width=64 align="top"/></sup>Duality Halo![Q2](https://github.com/user-attachments/assets/8dace872-7d0d-41db-83cb-526d59a33697)
- If a Deal doesn't spawn, it will try to spawn a deal item in the boss room using the deal spawn chance.
- Taking an item spawned this way will not affect deal chance.
- Locust: Small black and white locusts that deal 0.5x Isaac's damage.

  - I originally wanted to make it so if you took a Devil Deal it would lock you into them, but I couldn't figure out how to detect when the player picks up a specific item pedestal.

## <sup><img src="https://github.com/Alecontin/ARAOI/blob/Repentance/resources/gfx/items/collectibles/gambling_chips.png?raw=true" width=64 align="top"/></sup>Gambling Chips![Q3](https://github.com/user-attachments/assets/1317ebf5-d47b-41e7-b3be-a7137f6a9ca2)
- +10 Coins.
- 15% chance to spawn on every room one of: Slot Machine, Restock Machine, Crane Game, Any Beggar, Shell Game, Hell Game.
- 30% chance at 20 Luck.
- Duplicates rewards from slots. (All of the listed above)
- 10% Chance for enemies to spawn a coin on death.
- The Lost: Will not spawn slots that require health.
- Locust: Yellow locust with a 5% chance per hit of spawning a coin.

  - Slots always spawn on the top-left of the room. However, they will spawn in the center of the room in skinny "i" shaped rooms. In some rooms, this forces you to either play the slot to pass or blow up the machine.
  - Because of the above issue, I had to buff this item for The Lost, as it will not spawn health-based slots for him.
  - Fun fact: This was the FIRST item I ever made.

## <sup><img src="https://github.com/Alecontin/ARAOI/blob/Repentance/resources/gfx/items/collectibles/lucky_coin.png?raw=true" width=64 align="top"/></sup>Lucky Coin![Q3](https://github.com/user-attachments/assets/1317ebf5-d47b-41e7-b3be-a7137f6a9ca2)
- Double-tapping a fire button throws a coin in that direction.
- Shooting at a coin redirects the tear towards the closest enemy and has a 50/50 chance of either doubling or halving the tear's damage.
- Every 1 Luck adds 1% chance towards doubling the damage.
- !!! Only works for tears !!!
- Locust: Yellow locust with a 1.5% chance per hit of spawning a coin.

  - Pretty sure I could've made it work for lasers as well but can't because of the way I made the floating coin.

## <sup><img src="https://github.com/Alecontin/ARAOI/blob/Repentance/resources/gfx/items/collectibles/lunchbox.png?raw=true" width=64 align="top"/></sup>Lunchbox![Q2](https://github.com/user-attachments/assets/8dace872-7d0d-41db-83cb-526d59a33697)
- Picking up any food item will gulp your held trinkets.

  - Smelter or getting lucky with your pills are the only options to gulp trinkets as The Lost, so I added a third option.

## <sup><img src="https://github.com/Alecontin/ARAOI/blob/Repentance/resources/gfx/items/collectibles/rainbow_headband.png?raw=true" width=64 align="top"/></sup>Rainbow Headband![Q2](https://github.com/user-attachments/assets/8dace872-7d0d-41db-83cb-526d59a33697)
- Isaac leaves a trail of rainbow creep.
- The creep deals 66% of Isaac's damage per tick and inherits his tear effects.
- The trail timeout increases by 3 update frames every 25 seconds.
- Locust: Rainbow locust that leaves behind rainbow creep.

  - This item has no length limit.
  - I had to make my own HSL to RGB function for this item to smoothly transition colors. It was a pain to figure out how to properly change its color without having weird artifacts.
  - Fun fact: This item was originally supposed to be called "Shooting Star" and have an icon of a star with a rainbow trail, however, I'm really bad at drawing.

## <sup><img src="https://github.com/Alecontin/ARAOI/blob/Repentance/resources/gfx/items/collectibles/sacrificial_heart.png?raw=true" width=64 align="top"/></sup>Sacrificial Heart![Q2](https://github.com/user-attachments/assets/8dace872-7d0d-41db-83cb-526d59a33697)
- +2 Broken Hearts.
- Changes all Curse Rooms into Sacrifice Rooms.
- Change triggers on new floor.
- T. Magdalene: +4 Broken Hearts instead of 2.

  - I will NOT touch level generation EVER AGAIN.
  - One of my friends really enjoys breaking the game with Tainted Magdalene.
  - Really solid in combination with Voodoo Head as you can get the benefit of the Red Chests without having to spend health to enter the room.

## <sup><img src="https://github.com/Alecontin/ARAOI/blob/Repentance/resources/gfx/items/collectibles/soda.png?raw=true" width=64 align="top"/></sup>Soda![Q4](https://github.com/user-attachments/assets/21b05185-34aa-4fa2-8091-24c7bfa78de7)
- Converts speed past the cap into damage multiplier.

  - Speed Ups acquired before using the item will also get converted.

## <sup><img src="https://github.com/Alecontin/ARAOI/blob/Repentance/resources/gfx/items/collectibles/vampire_cloak.png?raw=true" width=64 align="top"/></sup>Vampire Cloak![Q4](https://github.com/user-attachments/assets/21b05185-34aa-4fa2-8091-24c7bfa78de7)
- Negates the first hit taken once per room and will ignore enemy collision.
- Requires Red Heart pickups to recharge.
- Holy Mantle will get used first.

  - I wanted to add trails to the bats, but I can't seem to be able to change the `TRAIL_PARTICLE`'s color to black.
  - This item is supposed to be a counterpart to Holy Mantle. I mean, it should be pretty obvious.
  - Due to the fact that you can go through enemies, this item has slightly more invulnerability frames than normal.

## <sup><img src="https://github.com/Alecontin/ARAOI/blob/Repentance/resources/gfx/items/collectibles/voodoo_body.png?raw=true" width=64 align="top"/></sup>Voodoo Body![Q3](https://github.com/user-attachments/assets/1317ebf5-d47b-41e7-b3be-a7137f6a9ca2)
- +1 Black Heart.
- Damaging an enemy will spawn a pin on a random enemy that deals 35% of the original damage and ignores armor.
- Pins copy the majority of Isaac's tear effects.
- If Isaac has Voodo Head, the pins will deal 70% of the original damage instead.
- Locust: Gray locust that spawns pins on random enemies on hit.

  - I could've dodged all that manual writing of tear effects if I just spawned a tear on top of the enemies each time a pin hit. However, it didn't sit 
right with me.
  - Aside from tear effects and the synergy mentioned in the item's description, this item has only ONE other synergy: It has a chance to apply the Brimstone Curse to enemies if Isaac has Brimstone.