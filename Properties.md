TE opens up the following properties to XML:

### canForceAttack
**Type:** bool<br>
**Default:** false<br>
**Note:** This is only relevant to turrets *without* CompProperties_Mannable

Setting canForceAttack to true on an automatic turret allows the player to prioritise targets for that turret, just like how they can prioritise targets with colonists or any of their manned turrets.

### useMannerShootingAccuracy
**Type:** bool<br>
**Default:** false<br>
**Note:** This is only relevant to turrets *with* CompProperties_Mannable

By default, manned turrets ignore the accuracy of the colonist that is manning them. However, with TE, manned turrets can be made to use the ShootingAccuracyPawn stat of the manning colonist rather than a constant value which completely ignores the user of the turret. This can be done by setting useMannerShootingAccuracy to true.

### mannerShootingAccuracyOffset
**Type:** float<br>
**Default:** 0<br>
**Note:** This is only relevant to turrets *with* CompProperties_Mannable.

When a colonist mans a turret, their ShootingAccuracyPawn stat gets increased by this amount. For reference, the Careful Shooter trait offsets ShootingAccuracyPawn by 5, and Trigger-Happy offsets it by -5.

### useMannerAimingDelayFactor
**Type:** bool<br>
**Default:** false<br>
**Note:** This is only relevant to turrets *with* CompProperties_Mannable

When set to true, and if the manned turret that has this property enabled also has a turretBurstWarmupTime, the manning colonist will affect the warmup time in the same manner that they'd affect the warmup time of a ranged weapon that they'd have equipped.

Next: [An Example](https://github.com/XeoNovaDan/ExtendedTurretFramework/wiki/An-Example)