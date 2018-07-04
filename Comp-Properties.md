The properties for CompUpgradable were briefly outlined at the end of the CompUpgradable page, but this page covers each property and what they do in detail.

Navigate to Category:<br>
[Costs](https://github.com/XeoNovaDan/TurretExtensions/wiki/Comp-Properties#costs)<br>
[Job Driver](https://github.com/XeoNovaDan/TurretExtensions/wiki/Comp-Properties#job-driver)<br>
[Results](https://github.com/XeoNovaDan/TurretExtensions/wiki/Comp-Properties#results)<br>
[Destroyed](https://github.com/XeoNovaDan/TurretExtensions/wiki/Comp-Properties#destroyed)

## Costs
#### costStuffCount
**Type:** int<br>
**Default:** 0

If a turret is stuffed, this is how much of that turret's stuff it costs to upgrade it.

#### costList
**Type:** List\<ThingDefCountClass><br>
**Default:** null

Fixed ingredient cost to upgrade a turret, along with the costStuffCount if applicable. You'd set this up in the same way that you'd set up a costList when making a new ThingDef for a turret.

If left unspecified, there won't be any fixed resource costs to upgrade the turret.

#### researchPrerequisites
**Type:** List\<ResearchProjectDef><br>
**Default:** null

A list of research projects that are required to upgrade a turret. You'd set this up in the same way that you'd set up researchPrerequisites when making a new ThingDef for a turret.

If left unspecified, there won't be any research requirements to upgrade the turret.

#### workToUpgrade
**Type:** int<br>
**Default:** 1

Just like how a building's WorkToBuild is the baseline amount of time in ticks (1/60th of a second) that it takes to make that building before factoring in materials and the constructor, workToUpgrade is the exact same thing but applying to upgrading turrets.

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
#### MaxHitPointsFactor
**Type:** float<br>
**Default:** 1

An upgraded turret's maximum hit points is multiplied by this value.

#### FlammabilityFactor
**Type:** float<br>
**Default:** 1

An upgraded turret's flammability is multiplied by this value.

#### basePowerConsumptionFactor
**Type:** float<br>
**Default:** 1<br>
**Note:** *This is only relevant to turrets with CompProperties_PowerTrader*

An upgraded turret's power consumption is multiplied by this value.

#### turretGunDef
**Type:** ThingDef<br>
**Default:** null

When upgraded, the turret's turretGunDef will be replaced by the ThingDef specified in these tags. Useful for modifying an upgraded turret's range, damage and so on. If left unspecified, the turret will keep its normal turretGunDef.

#### turretBurstWarmupTimeFactor
**Type:** float<br>
**Default:** 1

An upgraded turret's warmup time is multiplied by this value.

#### turretBurstCooldownTimeFactor
**Type:** float<br>
**Default:** 1

An upgraded turret's cooldown time is multiplied by this value.

#### shootingAccuracyOffset
**Type:** float<br>
**Default:** 0

An upgraded turret's per-tile shooting accuracy (in decimal form) is increased by this value, clamped between 0 and 1.

#### mannerShootingAccuracyOffset
**Type:** float<br>
**Default:** 0<br>
**Note:** *This is only relevant to turrets with CompProperties_Mannable*

When a pawn mans a turret, their ShootingAccuracy gets increased by this value. If a turret already has a mannerShootingAccuracyOffset specified through TurretFrameworkExtension, this value will override that one. You'd set this value the same way as if you were making a new TraitDef that affects ShootingAccuracy.

#### effectiveBarrelDurabilityFactor
**Type:** float<br>
**Default:** 1<br>
**Note:** *This is only relevant to turrets with CompProperties_Refuelable*

Do note that TE doesn't actually increase the durability of a turret's barrel; it divides the turret's barrel's durability loss per shot by this value. While presented to the user differently, it achieves the same effect, plus there were technical issues going with the more intuitive implementation.

#### canForceAttack
**Type:** bool<br>
**Default:** false<br>
**Note:** *This is only relevant to turrets without CompProperties_Mannable*

Determines whether upgrading a turret allows it to be manually aimed by the player or not. Note that this doesn't override canForceAttack if the aforementioned variable was initially true and this is false; the turret will still be manually aimable.

## Destroyed
#### baseResouceDropPct
**Type:** float<br>
**Default:** 0.75<br>
**Note:** *This is only relevant to turrets that have an upgrade costList or costStuffCount*

Turrets store the resources required to upgrade them. If that turret gets deconstructed, this is the percentage of stored resources that'll be returned.

#### destroyedResourceDropPct
**Type:** float<br>
**Default:** 0.25<br>
**Note:** *This is only relevant to turrets that have an upgrade costList or costStuffCount*

If a turret gets destroyed (e.g. in combat) and it's storing resources that were required to upgrade it, this percentage of resources will be returned.