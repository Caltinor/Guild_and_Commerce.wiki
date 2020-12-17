If you are setting up your server for the first time, there are a couple recommended tasks.

1. Setup a server-protected area
2. Setup the Server Market


# **Setting up a server-protected area**

If you want your server to have a spawn area that players are unable to buy/edit, you should create an empty guild to own all of the land.  Empty guilds (no members) can only be created through admin commands and are ignored by the tax collector.  to create an empty guild use the command

**"/admin guild create [name]"**

Now you can claim land for your empty guild.  take a nice stroll around the area you want to protect, and for every chunk you want claimed by this empty guild use the command:

**"/admin guild claim [guildName]"**

You can also create multiple empty guilds for various purposes.  I have two on my server "Spawn" and "Dungeon" so that when players enter those territories, it says "Now entering Spawn territory" and "Now entering Dungeon territory" respectively.


# Setting up the Server Market

The way money gets into your economic system is by using the server market to take items from players and give them money in return.  you can also give items to players in the server market, but it's primary function is to inject money into the economy.  To add a market item that takes items from the player and gives them money,  open the admin GUI with **"/gncadmin gui"** and "Add Posting".

From here, make sure you are setting the market type to "Server" and you can then begin setting up requests.  If the server requests and item, it is taken and the price is given to the player as the trade.  The items are then deleted.  Conversely, if you setup a sale to give an item to players, they provide money to the server, and an item is created from nothing to give to them.

Add as many sales as you see fit to manage your economic balance.

Another way to provide money to players is through Moneybags.  If you are using a trade system from another mod and cannot, or prefer not to, use commands to add to player accounts, then give the player Moneybags instead. Moneybags are created by using the command **"/gncadmin moneybag [moneyAmount]"**.  bags only stack if they have the same value, so create exactly what you need for your sales.  an Example use of this would be with the CustomNPCs trader.  It takes items and gives items in return.  the moneybag could be used in either direction. 

## Alternate Money System

Another way to get money into the economic system is to use loot bags.  If you are adding items to loot tables or have some other mechanic where you can specify modded items for players to obtain you can use moneybags to do the same.  Example include traders from Custom NPCs or the Lootbags mod.  The moneybage namespace is `gnc:moneybag` if you need the NBT, the value of the moneybag is a double value `"value":100` as an example.

# One last Item, The Config

by default, unowned land is protected, auctions last 3 days, guilds get 9 chunks per player, taxes apply every 12 hours, taxes are 10%, guilds cost 2500 to create, temp claims last 12 hours, each player starts the game with $1000, guilds start with no money, global fees are both 10%, and auction posting fee is 30%

if you don't like any one of those, run the server once to generate the file, then edit to your hearts content.