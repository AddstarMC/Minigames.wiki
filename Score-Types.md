Score types are used to set how a Minigame is played. Currently there are 4 score types available for use in deathmatch and team deathmatch. Single player and race do not need to use these score types as they have their own built in score type (or game play time).

To set a score type:

**/minigame set [MinigameName] scoretype [Name]**

##None

This is the default score type assigned to every Minigame. This does absolutely nothing to the game type so no matter what a player does, they will not win (unless lives have been set for that game).

##Kills

This is for PvP type Minigames and can be used in both Deathmatch and Team Deathmatch. The players or teams score will be increased for every player kill. The score limit can also be set for this, using minscore and maxscore settings.

##CTF

This is the capture the flag score type that can be used in deathmatch and team deathmatch. There are 3 flags that can be used in this type, the red flag, the blue flag and the neutral flag. The red and blue flags can only be taken by the opposing teams, and can only be used in team deathmatch. The neutral flag can be taken by any player and can be used in both deathmatch and team deathmatch.

Teams can capture the enemy flag on their own flag, or they can use a Minigame capture sign, which can also be assigned to red, blue and neutral. These capture signs work in a similar way to the flags. Anyone can capture on a neutral capture sign, and the team capture signs only allow that team to capture on it (i.e. only red players can capture on a red capture sign)

##Infection

This score type can only be used in Team deathmatch, as it requires red and blue teams to use. Team join signs also cannot be used in this mode as they only work for balancing standard team Minigames.

When an infection game starts, 18% of the players that are currently playing that Minigame will be automatically assigned to the infected team (Red). The infected players must kill all the survivors (blue) to win the game. If a blue player is killed, they will change to infected and they must kill the other survivors. If the infected kill all the survivors, only the original infected will win that game. If the survivors win, any player that was a survivor and turned infected will not win, only the remaining living survivors will.

For the survivors to win, you must either set a timer for that Minigame and set the default winner to blue (/mg set <Minigame> defaultwinner blue), or set a lives option so that if the infected die, they will be quit from the Minigame.

Please note, infection is one of the hardest score types to balance for both teams. You must give both teams a strength and weakness and it is prefered that you don't use the default loadout, but instead use the team loadouts.