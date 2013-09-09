All Minigame commands are listed here, including the set commands. More information is given executing the base command, for example:

///minigame globalloadout//

or

///minigame set <MinigameName> loadout//

Will list aliases and all the sub commands available.

=== General Commands ===
|=Command|=Description|=Permission|
|**create**\\/minigame create <Minigame> [type]\\|Creates a Minigame using the specified name. Optionally, adding the type at the end will set the type of minigame straight up. (Type defaults to SP)|minigame.create|
|**set**\\/minigame set <Minigame> <Parameters>...\\|Modifies a Minigame using special parameters for each game type.|N/A|
|**join**\\/minigame join <Minigame>\\|Forces you to join a Minigame. Warning: This bypasses betting, even if betting is enabled.|minigame.join|
|**start**\\/minigame start <Minigame>\\|Starts a Treasure Hunt Minigame.|minigame.start|
|**stop**\\/minigame stop <Minigame>\\|Stops a currently running Treasure Hunt Minigame.|minigame.stop|
|**quit**\\/minigame quit [Player]\\|Quits the player that issues the command or if a player name is inserted, the named player.|minigame.quit|
|**revert**\\/minigame revert\\|Reverts the player that issues the command to their last checkpoint or to the start position if none is set.|minigame.revert|
|**hint**\\/minigame hint [Minigame Name]\\|Hints a player to the whereabouts of a treasure hunt treasure. If more than one, the name of the Minigame must be entered. (Will be listed)|minigame.treasure.hint|
|**info**\\/minigame info <Minigame> [Page]\\|Gets the information on a Minigame.|minigame.info|
|**end**\\/minigame end [Player]\\|Ends a players Minigame.|minigame.end|
|**help**\\/minigame help\\|The main help command.|minigame.help|
|**reload**\\/minigame reload\\|Reloads the Minigames config files.|minigame.reload|
|**list**\\/minigame list\\|Lists all the Minigames.|minigame.list|
|**toggletimer**\\/minigame toggletimer <Minigame>\\|Toggles a multiplayer Minigames countdown timer to pause or continue.|minigame.toggletimer|
|**delete**\\/minigame delete <Minigame>\\|Deletes a Minigame from existance. It will be gone forever! (A very long time)|minigame.delete|
|**partymode**\\/minigame partymode <true/false>\\|Changes party mode state between on and off.|minigame.partymode|
|**deniedcommand**\\/minigame deniedcommand add <Command>\\/minigame deniedcommand remove <Command>\\/minigame deniedcommand list\\|Sets commands to be disabled when playing a Minigame. (eg: home or spawn)|minigame.deniedcommands|
|**globalloadout**\\/minigame globalloadout <loadoutName>|Creates, edits, deletes and lists global loadouts. Custom loadouts can be equipt via [Loadout] signs.\\Typing "ME" in capital letters in the add command will add all the items in your inventory for that loadout.\\Typing "SELECTED" or "SLOT" in capital letters in the add command will add the item you are holding to the loadout.\\Note: Loadout names are case sensitive.\\http://github.com/Razz0991/Minigames/wiki/Loadouts|minigame.globalloadout|
|**spectate**\\/minigame spectate <Minigame>\\|Allows a player to force spectate a Minigame.|minigame.spectate|
|**player**\\/minigame player <PlayerName>\\/minigame player list\\|Tells you what Minigame a player is playing and other useful information or lists all players currently playing Minigames. (Added in 1.5.3)|minigame.player|

=== Set Commands ===
|=Command|=Description|=Permission|
|**start**\\/minigame set <Minigame> start|Sets the start point for the Minigame. Adding a player number sets that specific players start point.|minigame.set.start|
|**end**\\/minigame set <Minigame> end\\|Sets the ending position for a player when they win a Minigame.|minigame.set.end|
|**quit**\\/minigame set <Minigame> quit\\|Sets the quitting position of a Minigame to where you are standing.|minigame.set.quit|
|**lobby**\\/minigame set <Minigame> lobby\\|Sets the lobby position of a Minigame to where you are standing.|minigame.set.lobby|
|**reward**\\/minigame set <Minigame> reward <Item ID / Item Name> [Quantity]\\/minigame set <Minigame> reward $<Money Amount>\\|Sets the players reward for completing the Minigame for the first time.|minigame.set.reward|
|**reward2**\\/minigame set <Minigame> reward2 <Item ID / Item Name> [Quantity]\\/minigame set <Minigame> reward2 $<Money Amount>\\|Sets the players secondary reward for completing the Minigame after the first time.|minigame.set.reward2|
|**type**\\/minigame set <Minigame> type <Type>\\|Sets a Minigames game type. All types can be seen in the parameter section. (also can be used as an alias of preset).|minigame.set.type|
|**floordegenerator**\\/minigame set <Minigame> floordegenerator <Parameters...>\\|Sets the two corners of a floor to degenerate or clears both of them (if set).\\The types of degeneration are: "inward"(default), "circle" and "random [%chance]"(Default chance: 15).\\Optionally, a degeneration time can be set, this defaults to the value set in the main config.|minigame.set.floordegenerator|
|**maxplayers**\\/minigame set <Minigame> maxplayers <Number>\\|Sets the maximum players allowed to play a multiplayer Minigame. (Default: 4)|minigame.set.maxplayers|
|**minplayers**\\/minigame set <Minigame> minplayers <Number>\\|Sets the minimum players for a multiplayer Minigame. (Default: 2)|minigame.set.minplayers|
|**loadout**\\/minigame set <Minigame> loadout|Creates, edits, deletes and lists loadouts. Custom loadouts can be equipt via [Loadout] signs.\\Typing "ME" in capital letters in the add command will add all the items in your inventory for that loadout.\\Typing "SELECTED" or "SLOT" in capital letters in the add command will add the item you are holding to the loadout.\\Note: Loadout names are case sensitive.|minigame.set.loadout|
|**enabled**\\/minigame set <Minigame> enabled <true/false>\\|Sets whether the Minigame is enabled or not. (Default: disabled)|minigame.set.enabled|
|**maxradius**\\/minigame set <Minigame> maxradius <Number>\\|Sets the maximum spawn radius for a treasure hunt Minigame in metres. (Default: 1000)|minigame.set.maxradius|
|**mintreasure**\\/minigame set <Minigame> mintreasure <Number>\\|Sets the minimum number of items to spawn in a treasure hunt chest.|minigame.set.mintreasure|
|**maxtreasure**\\/minigame set <Minigame> maxtreasure <Number>\\|Sets the maximum number of items to spawn in a treasure hunt chest.|minigame.set.maxtreasure|
|**flag**\\/minigame set <Minigame> flag add <Name>|Sets capture flags for SP and Race Minigames. These can be captured with [Flag] Signs.|minigame.set.flag|
|**location**\\/minigame set <Minigame> location <Location Name Here>\\|Sets the location name for a treasure hunt Minigame.|minigame.set.location|
|**restoreblock**\\/minigame set <Minigame> restoreblock|Adds, removes, lists or clears all restore blocks in a Minigame. Note: Only needed for blocks a player won't interact with (ie: Dispensers). You must be standing on the block to assign it, or type "-l" to assign it to what you are looking at.|minigame.set.restoreblock|
|**usepermissions**\\/minigame set <Minigame> usepermissions <true/false>\\|Sets whether a player needs a specific permission to join a Minigame. \\Permissions as follows: \\"minigame.join.<minigame>" - must be all lower case|minigame.set.usepermissions|
|**minscore**\\/minigame set <Minigame> minscore <Number>\\|Sets the minimum score amount for deathmatch and team deathmatch minigames. (Default: 5)|minigame.set.minscore|
|**maxscore**\\/minigame set <Minigame> maxscore <Number>\\|Sets the maximum score for a deathmatch or team deathmatch Minigame. (Default: 10)|minigame.set.maxscore|
|**timer**\\/minigame set <Minigame> timer <Number>[m/h]\\|Sets the maximum time length (in seconds) for a Minigame. Adding 'm' or 'h' to the end of the time will use minutes or hours instead. For Team Deathmatch and Deathmatch, the highest score at the end of this time wins. For LMS and Spleef, if there are still players in the Minigame, no one wins.|minigame.set.timer|
|**itemdrop**\\/minigame set <Minigame> itemdrop player <true/false>\\/minigame set <Minigame> itemdrop death <true/false>\\|Sets whether players can drop items on the ground either after they die or by dropping it themselves. (Both disabled by default)|minigame.set.itemdrop|
|**itempickup**\\/minigame set <Minigame> itempickup <true/false>\\|Changes whether a player can pickup items when in a Minigame. (Enabled by default)|minigame.set.itempickup|
|**blockbreak**\\/minigame set <Minigame> blockbreak <true/false>\\|Sets whether players can break blocks in Minigames. These will be reverted when the Minigame ends. (Default: false)|minigame.set.blockbreak|
|**blockplace**\\/minigame set <Minigame> blockplace <true/false>\\|Sets whether players can place blocks in Minigames. These will be reverted when the Minigame ends. (Default: false)|minigame.set.blockplace|
|**gamemode**\\/minigame set <Minigame> gamemode <Parameter>\\|Sets the players gamemode when they join a Minigame. (Default: adventure)|minigame.set.gamemode|
|**blockwhitelist**\\/minigame set <Minigame> blockwhitelist <true/false>|Adds, removes and changes whitelist mode on or off (off by default). When off, it is in blacklist mode, meaning the blocks in the list are the only blocks that list can't be placed or destroyed|minigame.set.blockwhitelist|
|**blocksdrop**\\/minigame set <Minigame> blocksdrop <true/false>\\|Sets whether blocks drop item when broken within a Minigame. (Default: true)|minigame.set.blocksdrop|
|**scoretype**\\/minigame set <Minigame> scoretype <Parameter>\\|Sets the scoring type for a multiplayer Minigame.|minigame.set.scoretype|
|**paintball**\\/minigame set <Minigame> paintball <true/false>\\/minigame set <Minigame> paintball damage <Number>\\|Sets a Minigame to be in paintball mode. This lets snowballs damage players. (Default: false, default damage: 2)|minigame.set.paintball|
|**storecheckpoints**\\/minigame set <Minigame> storecheckpoints <true/false>\\|When enabled, if a player quits from a single player Minigame, their checkpoint will be stored so they can join atthat position later.|minigame.set.storecheckpoints|
|**maxheight**\\/minigame set <Minigame> maxheight <Number>\\|Sets the maximum Y height from the start location for a treasure chest to pick its random, however, if there are blocks in the way, it can still move above this height. (Default: 20)|minigame.set.maxheight|
|**preset**\\/minigame set <Minigame> preset <Preset>\\/minigame set <Minigame> preset <Preset> info\\|Automatically sets up a Minigame using a preset provided. Note: This will not set up any positions for you, you still have to do them yourself.|minigame.set.preset|
|**latejoin**\\/minigame set <Minigame> latejoin <true/false>\\|Enables a player to join after the game has already started. This can only be used in Multiplayer Minigames.\\Warning: Do not use this in an LMS Minigame, for obvious reasons.|minigame.set.latejoin|
|**unlimitedammo**\\/minigame set <Minigame> unlimitedammo <true/false>\\|Allows unlimited snowballs or eggs to be thrown.|minigame.set.unlimitedammo|
|**spectatefly**\\/minigame set <Minigame> spectatefly <true/false>\\|Enables or disabled spectator fly mode for a Minigame. (Default: false)|minigame.set.spectatefly|
|**randomizechests**\\/minigame set <Minigame> randomizechests <true/false>|All chests in a Minigame will have their items randomized as soon as a Minigame player opens one.\\Items will only be randomized once and will be reverted to their default state after the game ends. A new game will result in different items again. The number of items that are set in the chests are defined in this command.\\(Defaults: false, min: 5, max: 10)|minigame.set.randomizechests|
|**regenarea**\\/minigame set <Minigame> regenarea <parameters>\\|Sets the regeneration area for a Minigame. This only needs to be used for Minigames that have things like leaf decay, fire, tnt etc. If the Minigame has anything that the player doesn't directly interract with that breaks, this should be used.|minigame.set.regenarea|
|**lives**\\/minigame set <Minigame> lives <number>\\|Sets the amount of lives a player has in the Minigame. If they run out, they are booted from the game. 0 means unlimited.|minigame.set.lives|
|**defaultwinner**\\/minigame set <Minigame> defaultwinner <Parameter>\\|Sets which team will win when the timer expires and neither team has won. (Useful for attack/defend modes of CTF) (Default: none).|minigame.set.defaultwinner|
|**allowenderpearls**\\/minigame set <Minigame> allowenderpearls <true / false>\\|Sets whether players can use enderpearls in a Minigame. (Available in 1.5.3)|minigame.set.allowenderpearls|
|**starttime**\\/minigame set <Minigame> starttime <Time>\\|Overrides the default game start timer in the lobby after waiting for players time has expired or maximum players are reached. If time is 0 then the default time is used. (Default: 0) (Available in 1.5.3)|minigame.set.starttime|