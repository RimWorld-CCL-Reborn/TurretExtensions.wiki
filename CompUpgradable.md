Turret Extensions also adds a new comp called ``CompUpgradable``, a comp that allows for you to make upgradable turrets, both new and existing. Just like with most other comps, you define the properties for CompUpgradable via ``CompProperties_Upgradable`` this.

``CompUpgradable`` can be used alongside ``TurretFrameworkExtension`` too, but it'll also function just fine without.

To make a turret upgradable, you'd use XML that's similar to the following:

#### Making a new turret
```xml
<ThingDef ParentName="BuildingBase">
    <defName>MyNewTurret</defName>
    <!-- some standard turret XML goes here -->
    <comps>
        <!-- standard turret comps go here -->
        <li Class="TurretExtensions.CompProperties_Upgradable">
            <!-- properties go here -->
        </li>
    </comps>
    <!-- more turret XML goes here -->
</ThingDef>
```

#### XML patching an existing turret
```xml
<Operation Class="PatchOperationAdd">
    <!-- assuming that the turret has comps, which it most likely will -->
    <xpath>*/ThingDef[defName="SomeExistingTurret"]/comps</xpath>
    <value>
        <li Class="TurretExtensions.CompProperties_Upgradable">
            <!-- properties go here -->
        </li>
    </value>
</Operation>
```

#### A full list of upgrade parameters that can be adjusted, along with their default values:
```xml
<li Class="TurretExtensions.CompProperties_Upgradable">
    <!-- Costs -->
    <costStuffCount>0</costStuffCount>
    <costList></costList>
    <researchPrerequisites></researchPrerequisites>
    <workToUpgrade>1</workToUpgrade>
    <constructionSkillPrerequisite>0</constructionSkillPrerequisite>

    <!-- Job Driver -->
    <upgradeWorkFactorStuff>true</upgradeWorkFactorStuff>
    <upgradeFailable>true</upgradeFailable>
    <upgradeSuccessChanceFactor>1</upgradeSuccessChanceFactor>
    <upgradeFailMinorResourcesRecovered>0.5</upgradeFailMinorResourcesRecovered>
    <upgradeFailMinorResourcesRecovered>0</upgradeFailMinorResourcesRecovered>
    <upgradeFailAlwaysMajor>false</upgradeFailAlwaysMajor>
    <upgradeFailMajorDmgPctRng>
        <min>0.1</min>
        <max>0.5</max>
    </upgradeFailMajorDmgPctRng>
    <upgradeFailMajorChanceFactor>2</upgradeFailMajorChanceFactor>

    <!-- Results -->
    <statOffsets></statOffsets>
    <statFactors></statFactors>
    <graphicData></graphicData> <!-- Affects the turret base -->
    <turretTopGraphicPath></turretTopGraphicPath>
    <turretTopDrawSize>2</turretTopDrawSize>
    <turretTopOffset></turretTopOffset>
    <barrelDurabilityFactor>1</barrelDurabilityFactor>
    <basePowerConsumptionFactor>1</basePowerConsumptionFactor>
    <turretBurstWarmupTimeFactor>1</turretBurstWarmupTimeFactor>
    <turretBurstCooldownTimeFactor>1</turretBurstCooldownTimeFactor>
    <turretGunDef></turretGunDef>
    <mannerShootingAccuracyOffsetBonus>0</mannerShootingAccuracyOffsetBonus>
    <canForceAttack>false</upgradedCanForceAttack>

    <!-- Destroyed -->
    <baseResouceDropPct>0.75</baseResouceDropPct>
    <destroyedResourceDropPct>0.25</destroyedResourceDropPct>
</li>
```
These are explained more in-depth on the 'Comp Properties' page.

Next: [Comp Properties](https://github.com/XeoNovaDan/TurretExtensions/wiki/Comp-Properties)