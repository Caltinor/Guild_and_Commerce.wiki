# Entity Kill Rewards

Kill rewards are an optional feature that allows kills of any entity to directly deposit money into the killer's account.  You can enable or disable this feature with the config setting:

`USE_KILL_REWARDS= true`

If rewards are enabled, there are two settings which control how much money players receive for their kills:

`KILL_REWARD_BASE` and `MOD_KILL_MODIFIERS`

The first setting is a base value which is multiplied by the modifier when the modifier is defined for a specific entity.  By default all entities reward the base.  So how would you set up variable rates for various mobs?  The modifiers is a JSON string that you can define to fully customize the rates.  Let's see an example
```json
{ "EntitySkeleton": 1.0, "EntityZombie": 2.0, "EntityCreeper": 3.0 }
```
and for the sake of our example `KILL_REWARD_BASE=10`

In this example a skeleton kill would give 10\*1 = $10, a zombie kill 10\*2 = $20, and a creeper kill, 10\*3 = $30, and an enderman kill would be the base amount of $10 since no modifier was defined.  One thing to note is what would happen if you did the following:
```json
{ "EnitityPig": 0.0 } 
```
would result in pigs giving no rewards.

# Modded Entities

if you want to know what a modded entity's class name is, so you know what to put in the modifiers, you will need some sort of zip opening program like 7zip.  open the mod's jar and follow the folders until you find the where they have their entity classes.  use those names for your modifier.  here is an example using AlexThe666's mod, Ice and Fire.
```json
{ "EntityAmphithere": 15, "EntityIceDragon": 30, "EntityZombie": 2.0, "EntityPig": 0.0, "EntityCow": 0.0 }
```
