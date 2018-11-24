# User commands
Command	Discription	Permission
##### /pb help	- Displays the help page	- paintball.general
##### /pb info	- Displays some information about the plugin.	
##### /pb lobby	- Join the lobby	
##### /pb blue	- Join the blue team (*)	
##### /pb red	- Join the red team (*)	
##### /pb random - / join	Your team will be randomly chosen on every match start (*)	
1. /pb spec	- Join the spectators (*)	
1. /pb leave [team]	- Leave the lobby or your current team	
1. /pb toggle	- Toggles some paintball-messages off and on (for example: killfeed)	
1. /pb vote [id]	- vote for the next arena	
1. /pb shop [id]	- Buy ammunition, power-up's and extras during matches	
1. /pb stats	- Displays some of your stats	
1. /pb rank [stat]	- Displays your rank in a certain category (default is points) and shows information about your paintball rank.	
1. /pb top [stat]	- Displays the top 10 players of a certain category (default is points)	
1. /pb cash	- Displays your paintball money	

(*) If you're not in the lobby, you will automatically join it



# Admin commands
Command	Discription	Permission
1. /pb admin	- Displays the admin help page	- paintball.admin
1. /pb admin reload	- Reloads the plugin and kicks all players out of their matches and the lobby	
1. /pb admin softreload	- Reloads the plugin after the current match is finished	
1. /pb disable	- Toggle whether new matches are allowed or not	
1. /pb admin lobby spawn	- Creates a lobby spawn point	
1. /pb admin lobby remove	- Removes the lobby spawn points	
1. /pb admin next <arena>	- Tries to force the next arena	
1. /pb admin add <player> <stat> <amount>	- Adds a value to specific stat of a player.	
1. /pb admin set <player> <stat> <amount>	- Sets the value of a specific stat of a player.	
1. /pb admin rank <player> [amount]	- Displays the players rank [gives him the points, negative values possible]	
1. /pb admin reset <all/player> [value]	- Resets all / all the players stats / some specific stats of the player	
1. /pb admin happy <time>	- Activates happy hour for the given time in seconds.	
1. /pb admin gift [amount]	- Gives all playing players the specified amount of gifts.	
1. /pb admin play <win	draw	defeat>	- Plays the win	draw	defeat melody for the player. Meant for testing of new melodies.	



# Arena commands for admins
Command	Discription	Permission
1. /pb arena	- Displays the arena help page	- paintball.admin
1. /pb arena <name>	- Creates a new arena	
1. /pb arena <name> blue	- Creates a blue spawn point	
1. /pb arena <name> red	        - Creates a red spawn point	
1. /pb arena <name> spec	- Creates a spawn point for spectators	
1. /pb arena <name> remove	- Deletes the arena	
1. /pb arena <name> delblue	- Deletes the blue spawn points	
1. /pb arena <name> delred	- Deletes the red spawn points	
1. /pb arena <name> delspec	- Deletes the spectator spawn points	
1. /pb arena <name> disable	- Disables an arena	
1. /pb arena <name> enable	- Enables an arena	
1. /pb arena info <name>	- Get some information on the arena	
1. /pb arena list	- Displays a list of all arenas