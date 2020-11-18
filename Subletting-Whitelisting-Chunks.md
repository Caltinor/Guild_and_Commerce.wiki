# What is Subletting and Whitelisting?

Subletting is the designation of specific land to specific players.  (Ie. Player1 is letting chunk (0,0))  Whitelisting is specifying what access to blocks and entities a specific chunk has. 

## Subletting

To Sublet a chunk, you must first have permission to do so for your guild.  If you do, then open the chunk manager, select the chunk you would like to sublet, and click the "sublet menu" button. There are many configurations you can setup for the chunk.  they are as follows:

### public whitelist

**How to setup:**  define a whitelist, and disable subletting (button)

**Who has access?:** All players have access only to do what the whitelist defines.  The only exception is that guild members at or above the "min rank to access" will still have full unrestricted access.

### renting property

**How to setup:** Set values for both price and interval.  A player may then pay per interval to have exclusive access to that chunk.

***Who has access?:** Only the renter, and only for what the whitelist permits them.  Once rented guild members are no longer permitted access to the land, regardless of rank.  The only exception is that they can disable the renting or change the price/interval.  Once the rental has expired, guild members will have access again.

### Subletting to guild members

**How to Setup:** Enter the guild-member name, and click "add member"  

**Who has access?:**  The guild members on the list have access to what is whitelisted.  Additionally, anyone at or above the "min rank to access" will still have full access.  This differs from public whitelisting in that non-members won't have access.

## Whitelisting

whitelisting is the process of defining what blocks and entities can be broken/damaged and/or interacted with.  To do this, you will need a *Whitelister* which you can craft with (ink_sac, stick, paper; shapeless).  With this item in your hand, anything you left or right click will be added to the whitelister's list.  

**Left Click:** Toggles Break/Place/Damage for the block/entity you clicked.  If the block/entity was on the list before it changes the setting, if not, it will be added.


**Right Click:** Toggles interact for the block/entity you clicked.  If the block/entity was on the list before it changes the setting, if not, it will be added.


**Shift + Left Click**  (on a block) will copy the current chunk's whitelist to your whitelister.  This is good for copying large lists where the original whitelister was lost.


**Shift + Right Click** (on a block) will apply the current whitelister's list to the chunk of the block clicked.  You must have permission to do so.


Once you have a whitelist on a chunk, you can modify existing properties via the sublet menu if needed.  the **Break** setting defines whether that entity can take damage, or the block can be placed/broken.  the **Interact** setting defines whether or not an entity or block can be interacted with.  for example you could have "Cow: No, Yes" in which case you could milk a cow but not damage it.

Whitelister items can be renamed, and traded, and reused.  This is useful if you have a really complex configuration that would be tedious to replicate (ie. giving access to use but not break all machines in a tech modpack)