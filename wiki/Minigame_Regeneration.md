---
title: Minigame Regeneration
permalink: wiki/Minigame_Regeneration/
layout: wiki
---

Minigames 1.6.2
---------------

Pre Minigames 1.6.2
-------------------

Minigames has its own in build regenerator. So if players break blocks
or modify a Minigame in any way, it will be restored when the game ends.
Without the use of regeneration areas or Restore Blocks (more advanced
options), Minigames can restore:

-   Blocks broken or placed by players
-   Arrows that have been shot by players
-   Player placed and destroyed vehicles
-   Animals killed by a player
-   Player placed pistons
-   Chest changes (Items being removed or the chest being destroyed)

Basically almost anything the player does while in a Minigame will be
reverted once it ends. In the case of Single player, everything that a
player does will be reverted when they quit or win, other players in the
Minigame will still have their changes. Once all the players have quit
or finished, any other changes will be reverted too, such as restore
blocks or things that happened within a regeneration area.

### Advanced Regeneration

If you require more complex regeneration, such as pistons that aren't
directly interacted with by a player or TNT or Creeper explosions, there
are more advanced ways to regenerate a Minigame.

#### Restore Blocks

Restore blocks are mainly used for Droppers, Hoppers and Dispensers
since they are mostly controlled by redstone. TNT currently must also be
a restore block due to the fact that Bukkit currently has no event to
control when a TNT block is about to be ignited.

To create a restore block, stand on the block and type:

*/minigame set <Minigame_Name> restoreblock add <Name>*

This will add a restore block to the Minigame using the name specified.
This is not the name of the block you wish to add, this is just a
reference name in the event you need to remove this restore block later.
Alternatively you can look at the block you wish to add and add the
parameter *-l* at the end of the above command to add the block you're
looking at.

### Regeneration Areas

Sometimes things are hard to predict and are not directly interfered
with by a player. For this there are also regeneration areas. These can
be used for things like fire, lava and water spread, tree growth, leaf
decay and more. To create a regeneration area, stand at the top most
corner of an arena and type:

*/minigame set <Minigame_Name> regenarea 1*

Then stand at the furthermost bottom corner and type:

*/minigame set <Minigame_Name> regenarea 2*

You've now created a regeneration area around your Minigame.
