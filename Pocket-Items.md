Pocket Items refer to items you can store in the pills and cards slot, including pills and cards.

# <sup><img src="https://github.com/Alecontin/ARAOI/blob/Repentance/resources/gfx/items/pickups/inverted_card.png?raw=true" width=64 align="top"/></sup>Inverted Cards
All Reverse Cards have a 15% chance, unless specified, of turning into an Inverted card when spawning.
I wanted them to have an "Inverted" effect, but Reverse cards already do that, so I just continued the chain with most of them, or gave them better effects.


## Inverted Fool
- Drops all of Isaac's collectibles into 10 pedestals.
- Excess items will be added to the pedestals item cycle.
- Tarot Cloth: 10 -> 15.

  - Reversed Fool drops your pickups on the ground, and if you have enough of them you can spawn an item version of them, like "A Quarter" for 25 coins. This card expands upon that concept, dropping all your items into 10 pedestals.
  - A really cool use for this item is, let's say you got the following items in this order: Soy Milk, Rock Bottom, Polyphemus. Obviously, it would've been better to get Polyphemus first, then Rock Bottom and finally Soy Milk. With this card you are able to reorder your items for better stats. Or, you know, pick up the good items and reroll the mid ones. Just be careful when dropping more than 10, as some items will stack on other pedestals.

## Inverted Magician
- Activates the effects of both The Magician, The Magician? and gives you flight for the room.

  - Yeah, I didn't have any good ideas for this card.

## Inverted High Priestess
- Activates the effects of The High Priestess? and 8 Mom's Toenail.
- Tarot Cloth: Twice.

  - Thought it would be really funny to just have Mom's Foot constantly stomp the player.

## Inverted Empress
- Spawns 10 MiniIsaacs

  - The previous functionality: getting 5 Mom items for a room, felt a bit useless with the RNG involved so I changed it to this.

## Inverted Emperor
- Uses the Delirious active item.
- Tarot Cloth: Twice.

  - I originally wanted to spawn a random boss that could appear on the current floor, but couldn't figure out how to get the `EntityVariant` IDs for the current floor, an I didn't want to just hardcode them, so it just uses the Delirious item.

## Inverted Hierophant
- Spawns 2 Black Hearts.
- Tarot Cloth: 2 -> 3.

  - I continued the chain of both Hierophants.

## Inverted Lovers
- Removes all familiars and spawns an item from the current room's item pool for every 3 familiars removed.
- If used when having less than 3 familiars, it will act like The Lovers?.
- Tarot Cloth: Every 3 -> 2 familiars removed.

  - After 2 reworks I think I finally balanced the card.

## Inverted Chariot
- Petrifies all enemies in the room.

  - Normal enemies will remain petrified until killed, bosses will just be petrified for a decent amount of time.

## Inverted Justice
- Spawns 2-4 items to choose from.
- Tarot Cloth: 2-4 -> 4-14.

  - Let's be honest here, who doesn't just wait to use this in the Dark Doom/Chest? Making it spawn items was an obvious upgrade.
  - When you use this card in The Chest/Dark Room you can pick up all the items.

## Inverted Hermit
- Converts the last collectible picked up into coins or heart containers depending on the price and the pool it was picked up from.
- If used when not having any collectibles, it will act like The Hermit?.

  - Made this without checking Reverse Hermit, when I checked I thought it was just too similar and was about to rewrite it until I realized the possibility of getting a bad blind item and just turning it into money or getting your hearts back from a deal.

## Inverted Wheel Of Fortune
- Mimics a random card on use.
- Has a 10% chance to destroy itself with each use.
- Tarot Cloth: 10 -> 7.

  - There's a pill that gives you random pill effects, and a card that makes you pill up, but there's no card counterpart? So that's what I made.

## Inverted Strength
- Transforms all enemies in the room into a random champion variant.

  - Strength makes you stronger, Reverse Strength makes enemies weaker, so what was left was to make the enemies stronger.

## Inverted Hanged Man
- Spawns the Greed mini-boss.
- Spawns Super Greed if Greed was already spawned.
- Spawns 2-10 secret room shopkeepers if Super Greed was already spawned.

  - Made it spawn the hanged man himself. Pretty useful for preventing it's spawn in shops and secret rooms.

## Inverted Death
- Spawns a friendly Death Horseman.
- Tarot Cloth: Twice.

  - I now realize I should've made it just instantly kill Isaac.

## Inverted Temperance
- Drains all of Isaac's Red Hearts.
- +0.75 Damage for every Half a Heart lost.
- Tarot Cloth: Effect is calculated as if Isaac had double his current health.

  - First thing that came to mind was the Blood Oath item, so that's what I made, Blood Oath as a card.
  - Turns out that the Blood Oath damage calculation from the wiki is not accurate at all, got frustrated so I changed it.

## Inverted Devil
- Teleports Isaac to the Treasure Room, turning it into a Devil Treasure Room if it hasn't been visited yet.

  - I just couldn't not have a card that teleports you to a special room.

## Inverted Tower
- Spawns 2-4 throwable bombs.
- Tarot Cloth: 2-4 -> 5-7.

  - The Tower is random bombs, Reverse Tower is rocks for you to blow up, Inverse Tower is bombs for you to blow up stuff with. Simple math really.

## Inverted Stars
- Spawns a glitched item with 5 random effects.
- Tarot Cloth: a glitched item -> two glitched items.

  - Might've been inspired by Fiend Folio.

## Inverted Moon
- Spawns a Dice Room and teleports Isaac to it.
- If a Dice Room can't be generated, teleports Isaac to a random room.

  - ~~I wanted to spawn a Dice Room on the floor, but was unable to. Just make sure to not stand in the middle of the room when using this card.~~
  - Was finally able to do what I originally wanted thanks to [Repentogon 1.0.12d](https://github.com/TeamREPENTOGON/REPENTOGON/releases/tag/1.0.12d)!

## Inverted Sun
- Gives Isaac all curses, Damocles and Sacred Orb for the floor.
- !!! Only works at the start of a new floor, otherwise it will act like The Sun?.

  - HAAANK! DON'T LET THEM KNOW THAT CONFESSIONALS CAN REMOVE CURSES! HAAAAANK!

## Inverted Judgement
- Spawns a Confessional.

  - Honestly, I was surprised when I found out that Reverse Judgement didn't spawn one.

## Inverted World
- Spawns a crawlspace leading to a Black Market.
- If the floor's crawlspace has already been visited, it will lead there instead.

  - It will lead to the original crawlspace if it has already been visited not because I wanted it to, but because for some reason it just won't change no matter what I try.