If you are setting up your server for the first time, there are a couple recommended tasks.

1. Setup a server-protected area
2. Setup the Server Market


# **Setting up a server-protected area**

If you want your server to have a spawn area that players are unable to buy/edit, you should create an empty guild to own all of the land.  Empty guilds (no members) can only be created through admin commands and are ignored by the tax collector.  to create an empty guild use the command

**"/admin guild create [name]"**

if you just started your server, the guild ID will probably be "0", but use the command "/admin guild list" to check.  the bracketed number next to the guild name is the ID you will need for the next step.

Now you can claim land for your empty guild.  take a nice stroll around the area you want to protect, and for every chunk you want claimed by this empty guild use the command:

**"/admin guild claim [guildIDnumber]"**

*IMPORTANT NOTE: never use this command to claim land for a non-empty guild.  you can, but don't.  it adds the land to the guild without adding it to the tax system which will unfairly give guilds land they are not taxed for.*

You can also create multiple empty guilds for various purposes.  I have two on my server "Spawn" and "Dungeon" so that when players enter those territories, it says "Now entering Spawn territory" and "Now entering Dungeon territory"


# Setting up the Server Market

The way money gets into your economic system is by using the server market to take items from players and give them money in return.  you can also give items to players in the server market, but it's primary function is to inject money into the economy.  To add a market item that takes items from the player and gives them money,  put the item in your hand (stack size and all attributes are counted, like enchantments) and use the following command

**"/admin market server add [moneyAmount] true false"**

the last two parameters are [Is this sale infinitely available]  if "false" this sale will disappear after enough people buy it, and [does this sale give the player the item]  setting to true is how you offer items to players.  Good way to give bottles o' enchanting.

Add as many sales as you see fit to manage your economic balance.

# One last Item, The Config

by default, unowned land is protected, auctions last 3 days, guilds get 9 chunks per player, taxes apply every 12 hours, taxes are 10%, guilds cost 2500 to create, temp claims last 12 hours, each player starts the game with $1000, guilds start with no money, global fees are both 10%, and auction posting fee is 30%

if you don't like any one of those, run the server once to generate the file, then edit to your hearts content.