Extended Turret Framework (ETF) opens up the following properties to XML:
### shootingAccuracy
**Type:** float<br>
**Default:** 0.96

Just like how colonists have a 'Shooting Accuracy' stat when inspecting them (e.g. 95%), turrets in RimWorld also have their own shooting accuracy. Without ETF, this value is a hardcoded 0.96 (96% but in decimal form); with ETF, you can define this value in a turret's ThingDef to be anywhere between 0 to 1 (inclusive) - anything out of this range will be reset to default.

Here are some points of reference:
* 0.7 is the lowest possible accuracy for a pawn
* 0.89 is equivalent to a level 0 shooter
* 0.98 is equivalent to a level 14 shooter (highest realistically sustainable level without decay-altering mods)
* 0.99 is equivalent to a level 20 shooter
* 0.9984 is the highest achievable accuracy in vanilla RimWorld
* 0.999 is the highest possible accuracy for a pawn

### canForceAttack
**Type:** bool<br>
**Default:** false<br>
**Note:** This is only relevant to turrets *without* CompProperties_Mannable

Setting canForceAttack to true on an automatic turret allows the player to prioritise targets for that turret, just like how they can prioritise targets with colonists or any of their manned turrets.

### useMannerShootingAccuracy
**Type:** bool<br>
**Default:** false<br>
**Note:** This is only relevant to turrets *with* CompProperties_Mannable

By default, manned turrets ignore the accuracy of the colonist that is manning them. However, with ETF, manned turrets can be made to use the ShootingAccuracy stat of the manning colonist rather than a constant value which completely ignores the user of the turret. This can be done by setting useMannerShootingAccuracy to true.

### useMannerAimingDelayFactor
**Type:** bool<br>
**Default:** false<br>
**Note:** This is only relevant to turrets *with* CompProperties_Mannable

When set to true, and if the manned turret that has this property enabled also has a turretBurstWarmupTime, the manning colonist will affect the warmup time in the same manner that they'd affect the warmup time of a ranged weapon that they'd have equipped.

Next: [An Example](https://github.com/XeoNovaDan/ExtendedTurretFramework/wiki/An-Example)