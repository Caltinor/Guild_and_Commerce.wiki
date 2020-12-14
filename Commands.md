Guild and Commerce has few user commands and many admin commands.

*as of 1.2.7 aliases for commands have been implement.  aliases are listed in parentheses*

## **_Temporary Claim Commands_**

**/tempclaim**  temporarily claims the chunk you are standing in.  (alternative to using the gui)

**/tempclaim renew**  charges the player the temp claim cost and extends the time by 12hrs

**/tempclaim add [player name]**  add a player to your temporary claim (increases price by 5% per)

**/tempclaim remove [player name]**  removes player from your temporary claim

**/tempclaim info**  puts into chat basic information about the tempclaim (alternative to using the gui)

***

## **_Account Commands_**

(`/account` or `/acct` or `/a`)

**/account**  prints to chat your current balance and guild balance

**/account deposit** (`/a dep`) deposits ALL moneybags in your inventory into your account.

**/account withdraw [amount] [optional:BagCount]** (`/a wit ###`) puts a moneybag item into your account for the amount entered if the bag count was entered that many bags of the value desired will be obtained.

***

## **_Guild Commands_**

**/guild info**  gives guild information for the chunk you are currently in.

**/guild leave**  the only way to leave a guild.  there is no GUI alternative.  This is to prevent accidental leaving.

***

## **_Admin Commands_**

You must be an OP (and OP permissions must at least be lvl2) to use these commands.  works in singleplayer

(`/gncadmin` or `/admin`)

**/gncadmin gui**  opens the admin gui.  many of the below commands can be executed via the gui much easier than by command.  some features are only available in the gui.  eventually the below commands will be phased out.

**/gncadmin moneybag [amount]**   puts a moneybag in your inventory of the amount specified.  does not interact subtract from accounts.

**/gncadmin landreset**  Sets current chunk to all default settings

**/gncadmin account [player/guild]** the base command for account interactions

-----**set [playerName] [amount]**  sets the specified player's account to the specified value

-----**add [playerName] [amount]**  changes the player's balance by the provided amount.  negative numbers will subtract.

**/gncadmin guild** the base command for guild interactions

-----**create [name]** creates empty guild with provided name

-----**claim [guildIndex]**  claim the currently occupied chunk for the specified guild.  DO NOT USE WITH PLAYER GUILDS.  This command does not interact with taxable variables and will disrupt tax calculations.  This only exists for creating spawn/neutral areas for the server.