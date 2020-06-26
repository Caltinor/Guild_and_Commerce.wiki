Guild and Commerce has few user commands and many admin commands.

## **_Temporary Claim Commands_**

**/tempclaim**  temporarily claims the chunk you are standing in.  (alternative to using the gui)

**/tempclaim renew**  charges the player the temp claim cost and extends the time by 12hrs

**/tempclaim add [player name]**  add a player to your temporary claim (increases price by 5% per)

**/tempclaim remove [player name]**  removes player from your temporary claim

**/tempclaim info**  puts into chat basic information about the tempclaim (alternative to using the gui)

***

## **_Account Commands_**

**/account**  prints to chat your current balance and guild balance

**/account deposit** deposits ALL moneybags in your inventory into your account.

**/account withdraw [amount]** puts a moneybag item into your account for the amount entered

***

## **_Guild Commands_**

**/guild info**  gives guild information for the chunk you are currently in.

**/guild leave**  the only way to leave a guild.  there is no GUI alternative.  This is to prevent accidental leaving.

***

## **_Admin Commands_**

You must be an OP (and OP permissions must at least be lvl2) to use these commands.  works in singleplayer

**/gncadmin gui**  opens the admin gui.  many of the below commands can be executed via the gui much easier than by command.  some features are only available in the gui.  eventually the below commands will be phased out.

**/gncadmin moneybag [amount]**   puts a moneybag in your inventory of the amount specified.  does not interact subtract from accounts.

**/gncadmin landreset**  Sets current chunk to all default settings

**/gncadmin market [local/global/auction/server]**  the base command for the various markets

-----**list**  prints to chat a list of the items on the market.

-----**add <price> [isInfinite] [doesTheBuyerReceiveTheItem]**    adds an item to the server with no account interactions.  Infinite defines whether the stock count will never expire or tick down.  doesTheBuyerReceiveTheItem determines if the item is given to the buyer or taken from them in exchange for money.

-----**remove [saleID]**  removes an item from the market.  no refunds

on auction only  
-----**expire [saleID]** closes a bid as it currently stands.

**/admin account [player/guild]** the base command for account interactions

-----**balance [all/playerName]**  lists all the player balances on the server or the specified player

-----**set [playerName] [amount]**  sets the specified player's account to the specified value

-----**add [playerName] [amount]**  changes the player's balance by the provided amount.  negative numbers will subtract.

**/admin guild** the base command for guild interactions

-----**create [name]** creates empty guild with provided name

-----**listchunks [guildIndex]** lists all the owned chunks by the guild specified by the index  (index obtained from list command)

-----**set [name/open/tax/permissions]** sub command for changing guild properties

----------**name [guildIndex] [value]**

----------**open [guildIndex] [true/false]**

----------**tax [guildIndex] [decimalOfPercent]**

----------**permissions [guildIndex] [rank 0-3] [newName]**  changes a rank name for the specified rank.

-----**promote [guildIndex] [playername]**  increase player rank by one

-----**demote [guildIndex] [Playername]** decrease player rank by one

-----**list**  list all guilds (this is how you obtain guild indices)

-----**claim [guildIndex]**  claim the currently occupied chunk for the specified guild.  DO NOT USE WITH PLAYER GUILDS.  This command does not interact with taxable variables and will disrupt tax calculations.  This only exists for creating spawn/neutral areas for the server.

-----**info** same as /guild info command, but longer for those who want to punish their fingers.