The properties for CompUpgradable were briefly outlined at the end of the CompUpgradable page, but this page covers each property and what they do in detail:

## Costs
#### workToUpgrade
**Type:** int<br>
**Default:** 3000

Just like how a building's WorkToBuild is the baseline amount of time in ticks (1/60th of a second) that it takes to make that building before factoring in materials and the constructor, workToUpgrade is the exact same thing but applying to upgrading turrets.

## Work Giver
#### constructionSkillPrerequisite
**Type:** int<br>
**Default:** 0

The minimum construction skill that's required to upgrade the turret.

## Job Driver
#### upgradeWorkFactorStuff
**Type:** bool<br>
**Default:** true

Whether the workToUpgrade for a stuffed turret is influenced by the stuff it's made from or not.

#### upgradeFailable
**Type:** bool<br>
**Default:** true

Whether it's possible to actually fail upgrading the turret or not, regardless of constructor.

#### upgradeSuccessChanceFactor
**Type:** float<br>
**Default:** 1

Upgrading a turret uses the upgrading pawn's construction success chance stat to determine likelihood of failure. The pawn's success chance is multiplied by this value when upgrading the turret.

#### upgradeFailMajorChanceFactor
**Type:** float<br>
**Default:** 2

If a pawn fails to upgrade a turret, there's another roll to determine whether their failure is minor or major. The chance of a pawn's failure being major is their construct failure chance (also factoring upgradeSuccessChanceFactor) multiplied by this value.

When a major failure happens, the turret will take a random amount of damage.

#### upgradeFailAlwaysMajor
**Type:** bool<br>
**Default:** false

If set to true, all upgrade failures on the turret will be major failures. Note that this overrides normal rolls with upgradeFailMajorChanceFactor, so this will still apply even if the aforementioned value is set to 0 and this to true.

#### upgradeFailMajorDmgPctMin
**Type:** float<br>
**Default:** 0.1

The minimum amount of damage that a major failure will do to a turret is the turret's max health multiplied by this value.

#### upgradeFailMajorDmgPctMax
**Type:** float<br>
**Default:** 0.5

The maximum amount of damage that a major failure will do to a turret is the turret's max health multiplied by this value.

## Results
#### upgradedTurretBurstWarmupTimeFactor
**Type:** float<br>
**Default:** 1

An upgraded turret's warmup time is multiplied by this value.

#### upgradedTurretBurstCooldownTimeFactor
**Type:** float<br>
**Default:** 1

An upgraded turret's cooldown time is multiplied by this value.

#### upgradedShootingAccuracyOffset
**Type:** float<br>
**Default:** 0

An upgraded turret's per-tile shooting accuracy (in decimal form) is increased by this value, clamped between 0 and 1.

#### upgradedMannerShootingAccuracyOffset
**Type:** float<br>
**Default:** 0<br>
**Note:** *This is only relevant to turrets with CompProperties_Mannable*

When a pawn mans a turret, their ShootingAccuracy gets increased by the turret's mannerShootingAccuracyOffset as well as this value. You'd set this value the same way as if you were making a new TraitDef that affects ShootingAccuracy.

For example: if an upgraded turret has a mannerShootingAccuracyOffset of 5 and an upgradedMannerShootingAccuracyOffset of 5, the manning pawn's accuracy will be increased by 10.

#### upgradedBarrelEffectiveDurabilityFactor
**Type:** float<br>
**Default:** 1<br>

Do note that TE doesn't actually increase the durability of a turret's barrel; it divides the turret's barrel's durability loss per shot by this value. While presented to the user differently, it achieves the same effect, plus there were technical issues going with the more intuitive implementation.

#### upgradedCanForceAttack
**Type:** bool<br>
**Default:** false<br>
**Note:** *This is only relevant to turrets without CompProperties_Mannable*

Determines whether upgrading a turret allows it to be manually aimed by the player or not. Note that this doesn't override canForceAttack if the aforementioned variable was initially true and this is false; the turret will still be manually aimable.