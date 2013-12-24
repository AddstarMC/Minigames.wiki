---
title: Commands
permalink: wiki/Commands/
layout: wiki
---

All Minigame commands are listed on this page, including the set
commands. More information is given executing the base command, for
example:

*/minigame globalloadout* **AND** */minigame set <MinigameName> loadout*

Will list aliases and all the sub commands available. As of 1.6, the set
commands are not needed. All Minigame changes can be accomplished via
the Minigame edit menu or using the [Minigame
Tool](/wiki/Minigame_Tool "wikilink"), letting you create Minigames a lot
easier.

General Commands
----------------

| Command           | Syntax                                                                                 | Description                                                                                                                                                                                           | Permission              | Alias      |
|-------------------|----------------------------------------------------------------------------------------|-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|-------------------------|------------|
| **create**        | /minigame create <Minigame> \[type\]                                                   | Creates a Minigame using the specified name. Optionally, adding the type at the end will set the type of minigame straight up. (Type defaults to SINGLEPLAYER)                                        | minigame.create         | N/A        |
| **set**           | /minigame set <Minigame> <Parameters>...                                               | Modifies a Minigame using special parameters for each game type.                                                                                                                                      | N/A                     | N/A        |
| **join**          | /minigame join <Minigame>                                                              | Forces you to join a Minigame. Warning: This bypasses betting.                                                                                                                                        | minigame.join           | N/A        |
| **start**         | /minigame start <Minigame>                                                             | Starts a Treasure Hunt Minigame. If the game isn't treasure hunt, it will force start a game begin countdown without waiting for players.                                                             | minigame.start          | N/A        |
| **stop**          | /minigame stop <Minigame>                                                              | Stops a currently running Treasure Hunt Minigame.                                                                                                                                                     | minigame.stop           | N/A        |
| **quit**          | /minigame quit \[Player\]                                                              | Quits the player that issues the command or if a player name is inserted, the named player.                                                                                                           | minigame.quit           | q          |
| **revert**        | /minigame revert                                                                       | Reverts the player that issues the command to their last checkpoint or to the start position if none is set.                                                                                          | minigame.revert         | r          |
| **hint**          | /minigame hint \[Minigame Name\]                                                       | Hints a player to the whereabouts of a treasure hunt treasure. If more than one, the name of the Minigame must be entered. (Will be listed)                                                           | minigame.treasure.hint  | N/A        |
| **info**          | /minigame info <Minigame> \[Page\]                                                     | Gets the information on a Minigame.                                                                                                                                                                   | minigame.info           | N/A        |
| **end**           | /minigame end \[Player\]                                                               
                                                                                          
  /minigame end <TeamName> <Minigame>                                                     | Ends the game a player is currently playing. If the game is a team game, the whole team will win. This can also be used to end a specific team from a game, an example is shown in the usage section. | minigame.end            | N/A        |
| **help**          | /minigame help                                                                         | The general help command.                                                                                                                                                                             | minigame.help           | N/A        |
| **reload**        | /minigame reload                                                                       | Reloads the Minigames config files.                                                                                                                                                                   | minigame.reload         | N/A        |
| **list**          | /minigame list                                                                         | Lists all the Minigames.                                                                                                                                                                              | minigame.list           | N/A        |
| **toggletimer**   | /minigame toggletimer <Minigame>                                                       | Toggles a multiplayer Minigames countdown timer to pause or continue.                                                                                                                                 | minigame.toggletimer    | N/A        |
| **delete**        | /minigame delete <Minigame>                                                            | Deletes a Minigame from existance. It will be gone forever! (A very long time)                                                                                                                        | minigame.delete         | N/A        |
| **partymode**     | /minigame partymode <true/false>                                                       | Changes party mode state between on and off.                                                                                                                                                          | minigame.partymode      | pm         
                 
     party       |
| **deniedcommand** | /minigame deniedcommand add <Command>                                                  
                                                                                          
  /minigame deniedcommand remove <Command>                                                
                                                                                          
  /minigame deniedcommand list                                                            | Sets commands to be disabled when playing a Minigame. (eg: home or spawn)                                                                                                                             | minigame.deniedcommands | deniedcomd 
                 
     deniedcom   |
| **globalloadout** | /minigame globalloadout                                                                | Opens the Loadout edit window for Global Loadouts. These loadouts may be used in any Minigame.                                                                                                        | minigame.globalloadout  | gloadout   
                 
     loadout     |
| **spectate**      | /minigame spectate <Minigame>                                                          | Allows a player to force spectate a Minigame.                                                                                                                                                         | minigame.spectate       | spec       |
| **player**        | /minigame player <PlayerName>                                                          
                                                                                          
  /minigame player list                                                                   | Tells you what Minigame a player is playing and other useful information or lists all players currently playing Minigames.                                                                            | minigame.player         | ply        
                 
     pl          |
| **score**         | /minigame score get <Player or Team> \[Minigame\]                                      
                                                                                          
  /minigame score set <Player or Team> <NewScore> \[Minigame\]                            
                                                                                          
  /minigame score add <Player or Team> \[ExtraPoints\] \[Minigame\]                       | Gets, sets or adds to a player's or team's score. The Minigame name is only required if not assigning the score to a player.                                                                          | minigame.score          | N/A        |
| **teleport**      | /minigame teleport <Player> <x> <y> <z>                                                
                                                                                          
  /minigame teleport <Player> Start \[id\] \[team\]                                       
                                                                                          
  /minigame teleport <Player> Checkpoint                                                  
                                                                                          
  /minigame teleport <Player> <Player>                                                    | Teleports a defined player to specific coordinates, another player or a specific Minigame point. Supports the use of ~ in coordinates to teleport them relative to where they are standing.           
                                                                                                                                                                                                          
   `Eg: `“`~`` ``~5`` ``~`”` will teleport a player 5 blocks above their current position.`                                                                                                               | minigame.teleport       | tp         |
| **edit**          | /minigame edit <Minigame>                                                              | Lets you edit a Minigame using a neat menu. Clicking on the menu items will allow you to change the settings of the Minigame.                                                                         | minigame.edit           | N/A        |
| **tool**          | /minigame tool minigame <Minigame>                                                     
                                                                                          
  /minigame tool start \[team\]                                                           
                                                                                          
  /minigame tool quit                                                                     
                                                                                          
  /minigame tool end                                                                      
                                                                                          
  /minigame tool lobby                                                                    
                                                                                          
  /minigame tool degenarea                                                                
                                                                                          
  /minigame tool restoreblock                                                             
                                                                                          
  /minigame tool regenarea                                                                
                                                                                          
  /minigame tool select                                                                   
                                                                                          
  /minigame tool deselect                                                                 | Spawns the Minigame tool for use in setting locations in a Minigame.                                                                                                                                  | minigame.tool           | N/A        |
| **scoreboard**    | /minigame scoreboard <Minigame> <Result Type> <asc/desc> \[limit\] \[-p <PlayerName>\] | Displays a scoreboard of the desired Minigame, SQL must be enabled!                                                                                                                                   | minigame.scoreboard     | N/A        |
| **enableall**     | /minigame enableall \[ExcludedMinigame\]...                                            | Enables all Minigames, unless it's added to exclude list.                                                                                                                                             | minigame.enableall      | enall      |
| **disableall**    | /minigame disableall \[ExcludedMinigame\]...                                           | Disables all Minigames, unless it's added to the exclude list.                                                                                                                                        | minigame.disableall     | disall     |

Set Commands
------------
