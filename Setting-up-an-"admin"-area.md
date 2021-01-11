# Setting Up and "admin" or "Spawn" area

to setup a server protected area you will need to do the following:

1. create an admin guild

2. claim land for the admin guild

3. setup whitelisting

## 1. Create an admin guild

As you will want to be a member of the guild to claim land and setup whitelisting, these are the most efficient steps:

1. use `/gncadmin account player set YourPlayerName 50000` to give yourself some starting funds to get started.

2. enter the guild create menu from the survival or spectator inventory screen and create a new guild with your desired name

3. go into the guild management menu and deposit all of the funds you gave yourself (should be $47500 if using default pricing) into the guild account

4. go into the admin gui `/gncadmin gui` > guilds > click your admin guild name > click "select Guild" > toggle "Admin: No" to "Admin: yes"  (this exempts the guild from taxes and from being deleted when you leave the guild later)

if you are just setting up for someone else, you can leave the guild if not, then onto land claiming!

## 2. Claim Land for the Admin Guild

YOU MUST BE A GUILD MEMBER IF YOU WANT EXPLOSION PROTECTION ON  (current bug in the command method of admin land claiming)

if you have deposited money for the guild, you can claim for the admin guild the same as you would for a player guild.

1. open the chunk menu and click a chunk you would like to claim

2. Click "guild Claim" (or for speed use the hotkey "G" to claim the land)

3. repeat for every chunk you want to claim.  *(note: you may need to move around while doing this.  spectator mode is super helpful for both speedy flying and accessing the chunk menu)*

## 3. Setup Whitelisting

If you do not complete this step, players will be unable to interact with anything (buttons, NPCs, crafting tables, etc).  A full video about whitelisting can be found here: https://www.youtube.com/watch?v=qRnwHDSIUI4
If not, here are the basic steps for setting up a spawn area whitelisting setup.  ***Note: Whitelisting is CHUNK-SPECIFIC, which means you need to apply a whitelist to each chunk you want players to have special access to***

1. obtain a new whitelister from the misc creative tab.

2. left click any block you want players to be able to break or place in this chunk.  right click any block/entity you want players to be able to interact with (buttons, waystones, NPCs, chests, etc)

3. once all items have been added to the whitelister (you can hover the item in your inventory to see what you have added), crouch and right click a block in the chunk to apply the whitelist to the chunk.  

4. repeat step 3 for every chunk with the same settings.

5. if you have chunks with different settings (ie. hopper-fed chests in one room are accessible, but decorative ones are not), repeat steps 1-4 for all chunks players have the ability to travel to.  

**Pro Tip:** if you lose your whitelister item you can copy a chunk's whitelist by crouch+left-click a block in a chunk with a whitelist you want to copy.  

*note: be aware of uncommon interaction cases such as a corpse mod needing players to have interact capabilities if they die in your protected area.*

**As of 1.2.8c you can now use the "Whitelister Sticks" to set the whitelist.  These sticks change the setting as you use them.  use the green stick to enable break/place (left click) and interact (right click) and the red stick to disable.  Every action is applied immediately to the whitelist so changes can be made on the fly.**