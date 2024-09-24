Here is a list of all the active items along with some additional information if the item needs it.

## 3D Glasses
- Panic Button will almost ALWAYS result in you getting hit, since it does not account for the `ModCallbacks.MC_PRE_PROJECTILE_COLLISION` overwrite.

## Bag Of Holding
- Weirdly enough, single use items do not trigger `ModCallbacks.MC_POST_TRIGGER_COLLECTIBLE_REMOVED`, so those have been accounted for manually.
- You should not try to bag special items such as Urn Of Souls and Eden's Soul since those have a special interaction.
- Glowing Hourglass is counted as a single use item because otherwise you would be able to use it infinitely.
- Mama Mega, although it is a single use item, I accounted for the fact that you can use it for free if you have Golden Bombs.

## Eternal Dplopia
- The curse does not delete story items, and can not delete the item that you just picked up.

## Glass Die
- Although untested, it should work with modded item pools, in which case the displayed icon will resemble the Steam icon.

## Rubik's Cube
- The trinket this item drops should not be able to spawn naturally unless somehow another mod uses and unlocks an achievement ID of `759807`.
- If you have Golden Trinkets unlocked, succeeding in your first try will drop a golden version of the Solved Rubik's Cube.

## Spellbook
- For some reason rolling Delirious will crash your game. I was lucky enough to just naturally discover that. This has already been fixed.
- You shouldn't be able to soft-lock yourself in the spell writing state, if you do, you should be able to just fully close the game and continue where you left off.

## Wire Cutter
- I couldn't find a way of detecting if the player got hit by Esau or used the White Fireplace so I couldn't account for that.