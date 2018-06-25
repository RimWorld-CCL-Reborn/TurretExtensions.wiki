Turret Extensions (TE) v1.1 also adds a new comp called 'CompUpgradable', a comp that allows for you to make upgradable turrets, both new and existing. CompUpgradable is best used with TurretFrameworkExtension to get the most out of your turrets, but CompUpgradable can also be used without TurretFrameworkExtension.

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
    <workToUpgrade>3000</workToUpgrade>

    <!-- Work Giver -->
    <constructionSkillPrerequisite>0</constructionSkillPrerequisite>

    <!-- Job Driver -->
    <upgradeWorkFactorStuff>true</upgradeWorkFactorStuff>
    <upgradeFailable>true</upgradeFailable>
    <upgradeSuccessChanceFactor>1</upgradeSuccessChanceFactor>
    <upgradeFailMajorChanceFactor>2</upgradeFailMajorChanceFactor>
    <upgradeFailAlwaysMajor>false</upgradeFailAlwaysMajor>
    <upgradeFailMajorDmgPctMin>0.1</upgradeFailMajorDmgPctMin>
    <upgradeFailMajorDmgPctMax>0.5</upgradeFailMajorDmgPctMax>

    <!-- Results -->
    <upgradedTurretBurstWarmupTimeFactor>1</upgradedTurretBurstWarmupTimeFactor>
    <upgradedTurretBurstCooldownTimeFactor>1</upgradedTurretBurstCooldownTimeFactor>
    <upgradedShootingAccuracyOffset>0</upgradedShootingAccuracyOffset>
    <upgradedMannerShootingAccuracyOffset>0</upgradedMannerShootingAccuracyOffset>
    <upgradedBarrelEffectiveDurabilityFactor>1</upgradedBarrelEffectiveDurabilityFactor>
    <upgradedCanForceAttack>false</upgradedCanForceAttack>
</li>
```
These are explained more in-depth on the 'Comp Properties' page.