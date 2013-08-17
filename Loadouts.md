Loadouts are basically like Kits from plugins like Essentials or Classes from some games. These tell Minigames what items are to be equipped to a player when they start a Minigame. Loadouts can be used in every Minigame type and are very extensive. They can be equipped by players using a loadout sign and can also be given individually to teams.

## Basic Loadouts

The main loadout for every Minigame is called _default_ and is equipped by every player if they haven't specified to use any other loadout. By default, the _default_ loadout has no items, so nothing is given to the player.

### Adding Items

To add items to the loadout type:

_/minigame set \<Minigame\_Name\> loadout add \<Item\_Name OR ItemID\> [quantity]_

Currently this command disallows for enchantments and custom items. However they can still be added. To do so, type:

_/minigame set \<Minigame\_Name\> loadout add \<ME or SLOT\>_

These modifiers must be written in capital letters to work. The _ME_ modifier adds all the items within the command executors inventory to the loadout, also using the quantities defined with the item (you cannot define a quantity like the first loadout command). The _SLOT_ modifier adds the item the command executor is holding to the loadout. This also adds the quantity of the item you are holding and you cannot define one as the first command does.

### Adding Potion Effects

You may want to add auto equipping potion effects to the loadout. This is displayed in my [Infection video](http://www.youtube.com/watch?v=muW5Xp8Hwds) prior to the release of the Minigames 1.5 update.

To add a potion effect to the loadout, type:

_/minigame set \<Minigame\_Name> loadout addpotion \<Effect\_Name OR EffectID> \<duration> \<modifier>_

The effect name is something like:
* _jump_ for Jump Boost or
* _speed_ for Swiftness

Basically simple names for some of the effect names (use underscores if theres a space in the name).

Alternatively you can use the effect ID if you're unable to get the name of the effect. This is **NOT** the same as the potion ID. A list of potion effects and IDs can be found [here](http://www.minecraftwiki.net/wiki/Potion_effects).

To remove a potion effect, simply set the effect duration to 0. Make sure you enter the whole command though, including the modifier (you can just set that to 1, doesn't have to be the same as you set)

### Special Items

Armour and mob heads are considered special items that are automatically equipped when the loadout is given to the player. Mob heads (Zombie, Creeper, Skeleton, Player) are automatically placed on the players head along with armour being assigned to the correct slot. However, if multiple armour types are added to the loadout (for example, iron chest plate and diamond chest plate) the second item added will overwrite the first, so only one will actually be given to the player.

### Removing Items

You may need to remove an item from your loadout in case you added one which you do not need. To do so type:

_/minigame set \<Minigame\_Name> loadout remove \<Item\_Name OR ItemID>_

No quantity is required, this command will only remove the first occurrence of the item in the loadout. For example, you added two stacks of arrows, if you were to execute the command above with the item name or ID of arrows, it will remove only one stack.

## Additional Loadouts

You may require more than just one loadout per Minigame. In this case you can simply create another loadout and add items or potion effects to it.
To create a new loadout, type:

_/minigame set \<Minigame\_Name> loadout create <Loadout\_Name>_

Loadout names are case sensitive, be wary of that when creating a loadout sign. To add items or potion effects to this newly created loadout, you need to do a similar command to the ones above:

_/minigame set \<Minigame\_Name> loadout add \<Item\_Name OR ItemID> [quantity] -l \<Loadout\_Name>_

_/minigame set \<Minigame\_Name> loadout add \<ME OR SLOT> -l \<Loadout\_Name>_

_/minigame set \<Minigame\_Name> loadout addpotion \<Effect\_Name OR EffectID> \<duration> \<modifier> -l \<Loadout\_Name>_

And so on. Basically to modify any additional loadout, add the _-l_ parameter to the end and add the loadouts name.

### Loadout Permissions

You may want to let only specific people use a loadout. To do so, use the following command:

_/minigame set \<Minigame\_Name> loadout usepermissions \<LoadoutName> \<true/false>_

Then you may give players the following permission:

_minigame.loadout.\<loadoutname>_

The loadout name must be in lowercase (even if the loadouts name has uppercase letters). Also excluding the \<> around the loadout name.

### Removing a Custom Loadout

If you need to remove a loadout from a Minigame use the following command:

_/minigame set \<Minigame\_Name> loadout remove <Loadout\_Name>_

This will stop this loadout from working and remove all the items within it. You cannot remove the default loadout.

### Special Loadouts

Currently there are two special loadouts that can be used with Minigames. These are the loadouts that are default for red and blue teams in Team Deathmatch. These loadouts do not exist by default and if they are not added, the red and blue teams will simply use the default loadout. To add these loadouts, simply use the loadout creation command (above) and call the loadouts _red_ and _blue_. (You must execute the command twice of course, once for each loadout). These must be in lowercase to work.

## Global Loadouts

You may want to use the same loadout across several different Minigames. This is where Global Loadouts come in. These are similar to the commands above but there is no default global loadout, so a loadout name is always required. Basic command usage is as follows:

_/minigame globalloadout \<Loadout\_Name> create_

(Creates a loadout using the _Loadout\_Name_ entered)

_/minigame globalloadout \<Loadout\_Name> add_

(Adds an item to the loadout specified)

The add command syntax is the same as the add command for regular loadouts. If there is a global loadout named the same thing in a Minigame, if a player equips that loadout in that Minigame, the Minigames one will take priority over the global one.