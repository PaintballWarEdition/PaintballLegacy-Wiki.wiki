# User commands
## Command	Discription	Permission
* /pb help	- Displays the help page	- paintball.general
* /pb info	- Displays some information about the plugin.
* /pb lobby	- Join the lobby
* /pb blue	- Join the blue team (*)
* /pb red	- Join the red team (*)
* /pb random - / join	Your team will be randomly chosen on every match start (*)
* /pb spec	- Join the spectators (*)
* /pb leave [team]	- Leave the lobby or your current team
* /pb toggle	- Toggles some paintball-messages off and on (for example: killfeed)
* /pb vote [id]	- vote for the next arena
* /pb shop [id]	- Buy ammunition, power-up's and extras during matches
* /pb stats	- Displays some of your stats
* /pb rank [stat]	- Displays your rank in a certain category (default is points) and shows information about your paintball rank.
* /pb top [stat]	- Displays the top 10 players of a certain category (default is points)
* /pb cash	- Displays your paintball money

### (*) If you're not in the lobby, you will automatically join it



# Admin commands
## Command	Discription	Permission
* /pb admin	- Displays the admin help page	- paintball.admin
* /pb admin reload	- Reloads the plugin and kicks all players out of their matches and the lobby	
* /pb admin softreload	- Reloads the plugin after the current match is finished	
* /pb disable	- Toggle whether new matches are allowed or not	
* /pb admin lobby spawn	- Creates a lobby spawn point	
* /pb admin lobby remove	- Removes the lobby spawn points	
* /pb admin next <arena>	- Tries to force the next arena	
* /pb admin add <player> <stat> <amount>	- Adds a value to specific stat of a player.	
* /pb admin set <player> <stat> <amount>	- Sets the value of a specific stat of a player.	
* /pb admin rank <player> [amount]	- Displays the players rank [gives him the points, negative values possible]	
* /pb admin reset <all/player> [value]	- Resets all / all the players stats / some specific stats of the player	
* /pb admin happy <time>	- Activates happy hour for the given time in seconds.	
* /pb admin gift [amount]	- Gives all playing players the specified amount of gifts.	
* /pb admin play <win	draw	defeat>	- Plays the win	draw	defeat melody for the player. Meant for testing of new melodies.	



# Arena commands for admins
## Command	Discription	Permission
* /pb arena - Displays the arena help page	- paintball.admin
* /pb arena ARENANAME - Creates a new arena	
* /pb arena ARENANAME blue spawn	    - Creates a blue spawn point	
* /pb arena ARENANAME red	spawn       - Creates a red spawn point	
* /pb arena ARENANAME spec	spawn       - Creates a spawn point for spectators	
* /pb arena ARENANAME remove	    - Deletes the arena	
* /pb arena ARENANAME delblue spawn    - Deletes the blue spawn points	
* /pb arena ARENANAME delred spawn	    - Deletes the red spawn points	
* /pb arena ARENANAME delspec spawn    - Deletes the spectator spawn points	
* /pb arena ARENANAME disable	    - Disables an arena	
* /pb arena ARENANAME enable	    - Enables an arena	
* /pb arena info <name>	            - Get some information on the arena	
* /pb arena list	            - Displays a list of all arenas

[<- Previous Page](https://github.com/PaintballWarEdition/Paintball-Legacy-Wiki/wiki/How-to-Start) │ [Next Page ->](https://github.com/PaintballWarEdition/Paintball-Legacy-Wiki/wiki/Command-Signs-and-Stats-Signs)

[Wiki Home](https://github.com/PaintballWarEdition/Paintball-Legacy-Wiki/wiki/Home) | [Bukkit Project](https://dev.bukkit.org/projects/paintball_pure_war) | [Source Code](https://github.com/PaintballWarEdition/Paintball-Legacy-Wiki) | [Issues](https://dev.bukkit.org/projects/paintball_pure_war/pages/issues)