# Land Ownership Mechanics (Detailed)

## Types of Claims

claims are either Temporary or permanent.  In simple terms, players may have temporary ownership, and guilds can have permanent.  the details of how each are defined is below.

## Temporary Claims

Temporary claims come in two varieties `Temporary Claims` and `Rentals`

### **Temporary Claims**  

are the first type that players should be familiar with.  any unowned land *(not owned by a guild or temporarily claimed by another player)* can be claimed for a default 12 hours.  the price is default 10% of the land price.  which by default costs you $10.  

***Note: if a guild previously owned the land and the price of the land was raised during that ownership, the temp claim cost may be higher.  be wary of this when temp claiming***

This land belongs exclusively to owner and gives them full access to the chunk during that time.  You cannot use whitelisting on temporary claims but you can change it to public.  public means anyone can do anything to the land, though you still own the chunk for the duration.  The owner may also add players to the temp claim.  This can be achieved through the chunk's sublet menu.  Add any player you want to also have access and they will also be able to do anything on the land.  This is a great way to add friends without setting land to public.  

*As of 1.2.8 the client-side config setting "AUTO_CLAIM" will automatically temp claim an area for you if it is unowned and you try to do something that requires ownership.  Note: this type of claim makes the chunk public by default.  If you want it for personal use, make sure to revert that setting in the chunk menu*

### **Rentals**  

Guilds may enable renting of chunks for a price and duration of their choosing.  If a chunk is open for rent, you can look in the sublet menu to see how much the rental cost is and the duration (in hours).  While renting a guild property, you gain sole access to the chunk for as long as you have paid the rental fee.  For example, a guild may rent a chunk for $5 in 1 hour increments.  if you want to secure the plot for 10 hours, you can click `Rent` then click `Extend Time` 9 times to secure 10 hours of coverage for $50.  Like temporary claims, you may add friends to your rental.  Your friends can be anyone, including members of the guild you are renting from.  In fact, one way guild members can gain exclusive access to a chunk is through this method.  More about that when we get to guild land.

The main difference between temporary claims and rentals is that guilds may setup whitelists on their chunks.  The whitelist determines what you can and cannot do on the chunk while you rent it. for example, they may allow you to use all the blocks (chests, crafting tables, furnaces, etc) but not break or place anything.  Always check that the whitelist is satisfactory before you rent.

While you are renting, the guild cannot access the land, so your stuff is safe.  They also cannot cancel the rental.  So you can log off and be sure your stuff is safe until you re-log (assuming you extended to cover the time).  What they can do is cancel your ability to extend the time.  This allows guilds to eventually get their land back without stripping it out from under you.

### **Pricing**  

As stated before the price of a temporary claim is 10% of the land value, and the rental price is exactly as listed.  There is one other price factor.  Adding other players to a temporary claim increases the cost by an additional 5% of the land price.  so you plus one friend means you will need to pay 15% of the land price to extend the time.  rentals are slightly more expensive as they charge the rental rate per person on the list.  

## Permanent Claims

Permanent claims can only be made by guilds.  Guilds claim land in two ways: Core land and Outposts.  Guilds do not actually have to own land to exist.  In fact, the guild may simply exist as a way for players to contribute and draw from a shared money pool.  However, the real power in guilds is land ownership.  For the price of the land, the guild gains it permanently.  No renewal fees.  No need to add players to chunks.

### **Core Land**  

When a guild makes it's first land claim, this first chunk becomes their first "Core" chunk.  All land claimed henceforth must be adjacent to a core chunk.  Guilds are able to claim a default 9 chunks per guild member without incurring taxes.  Taxes will be discussed below. using the `Guild Claim` button is used to buy core land.

### **Outpost Land**  

Outposts allow guilds to claim land that is not connected to the core territory.  There are two drawbacks to outposts.  First, establishing one costs the land price plus a default $2000.  Second, all land flagged as outpost land is automatically taxable land.  This is irregardless of the total chunk and member count.  Guilds create a new outpost using the `New Outpost` button. Once established, guilds can expand the outpost by claiming land the normal way with the `Guild Claim` Button.  Note, that land claimed connected to the outpost territory will automatically be flagged as outpost territory.

### **Guild Taxes**  

Guilds incur taxes on all outpost land and any core claims over their chunk-per-member limit.  This is calculated as follows:

```
core_taxable_chunk_count = # of chunks over chunk-per-member limit
taxable_chunk_count = outpost_chunk_count + core_taxable_chunk_count
tax_proportion = taxable_chunk_count / (core_chunk_count + outpost_chunk_count)
guild_worth = sum of all land values for core and outpost chunks
taxable_worth = tax_proportion * guild_worth
tax_charged = taxable_worth * server_tax_rate
```
One note about taxes.  guilds can also set taxes on members.  This takes a portion of their account and transfers it to the guild account. Since this tax applied immediately before the guild's taxes are charged, this is a great way to filter money into the guild account without manually needed to ensure funds exist to pay your taxes.

As you may have also surmised, a guild that has no outposts and is under it's chunk-per-member limit will never incur taxes.

**What if a guild cannot pay its taxes?**

It will first start to incur debt.  If the debt accrues to equal half or more of the guild's worth, the guild is deleted and all its land is unclaimed.  Paying off debt is an automatic part of the taxation process.  whether debt exists or not, the taxation process will attempt to pay off both the debt and the current tax charge.  Anything unable to be paid is added to the debt.

## Miscellaneous Topics

### **Converting Outposts**

Outposts can become core land if the two are connected.  Once a core chunk touches an outpost, any player who enters the outpost will trigger a check to see if it touches core land and it will convert.  

### **Moving Core Land**

Suppose your guild no longer likes its core location and wants to move to a new location.  There are two ways to do this, but both involve selling/abandoning all of your core land.  The second factor is whether you have outposts or not.  If you do not, then once your land is all sold/abandoned, your guild is like a brand new guild.  Any land you claim at this point will be your first core chunk.  If you do have outposts, then the first outpost you made will become your core chunk and any connected chunks will also become core land.

### **Renting from your own Guild**

Without going into whitlisting permissions too much, if a guild lists a member on a chunk without renting the chunk, that member gets whitelist access to the chunk, and any member above the "min rank" gets full access.  If you, as a guild member, want to secure your own area of guild land and prevent higher ranking members from having access, you can rent chunks from your own guild.  You still have to pay the price, but it is exclusively yours while you possess the rental.  and like rentals you can add whoever you want.