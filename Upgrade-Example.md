Taking the long-ranged turret XML from an example of making a turret use the Extended Turret Framework from Turret Extensions ([see here](https://github.com/XeoNovaDan/TurretExtensions/wiki/An-Example)), this section will quickly go through making that turret upgradable.

As upgradability has been implemented in the form of a Comp, you'd make a turret upgradable by giving the turret's building's ThingDef CompUpgradable.

### The Current XML
```xml
<ThingDef ParentName="BuildingBase">
    <defName>TurretGunLongRange</defName>
    <label>long-ranged turret</label>
    <description>Precise machining and advanced sensors allow for enhanced ranged capabilities, but still can't be directly controlled. Requires steel to replace its barrel after heavy use.</description>
    <thingClass>Building_TurretGun</thingClass>
    <statBases>
        <MaxHitPoints>70</MaxHitPoints>
        <Flammability>0.7</Flammability>
        <WorkToBuild>4000</WorkToBuild>
        <Mass>120</Mass>
        <Beauty>-20</Beauty>
    </statBases>
    <uiIconPath>Things/Building/Security/TurretLongRange_MenuIcon</uiIconPath>
    <uiIconScale>1.80</uiIconScale>
    <constructionSkillPrerequisite>6</constructionSkillPrerequisite>
    <researchPrerequisites>
        <li>GunTurrets</li>
        <li>PrecisionRifling</li>
    </researchPrerequisites>
    <terrainAffordanceNeeded>Light</terrainAffordanceNeeded>
    <designationCategory>Security</designationCategory>
    <costList>
        <Steel>90</Steel>
        <ComponentIndustrial>6</ComponentIndustrial>
    </costList>
    <costStuffCount>50</costStuffCount>
    <stuffCategories>
        <li>Metallic</li>
    </stuffCategories>
    <placeWorkers>
        <li>PlaceWorker_TurretTop</li>
    </placeWorkers>
    <graphicData>
        <texPath>Things/Building/Security/TurretLongRange</texPath>
        <graphicClass>Graphic_Single</graphicClass>
        <drawSize>(3,3)</drawSize>
        <damageData>
            <rect>(0.2,0.2,0.6,0.6)</rect>
        </damageData>
    </graphicData>
    <minifiedDef>MinifiedThing</minifiedDef>
    <altitudeLayer>Building</altitudeLayer>
    <stealable>false</stealable>
    <rotatable>false</rotatable>
    <tickerType>Normal</tickerType>
    <comps>
        <li Class="CompProperties_Explosive">
            <explosiveRadius>2.4</explosiveRadius>
            <explosiveDamageType>Bomb</explosiveDamageType>
            <chanceNeverExplodeFromDamage>0.2</chanceNeverExplodeFromDamage>
        </li>
        <li Class="CompProperties_Forbiddable"/>
        <li Class="CompProperties_Power">
            <compClass>CompPowerTrader</compClass>
            <basePowerConsumption>120</basePowerConsumption>
        </li>
        <li Class="CompProperties_Flickable"/>
        <li Class="CompProperties_Breakdownable"/>
        <li Class="CompProperties_Refuelable">
            <fuelLabel>Shots until barrel change</fuelLabel>
            <fuelGizmoLabel>Barrel durability</fuelGizmoLabel>
            <fuelFilter>
                <thingDefs>
                    <li>Steel</li>
                </thingDefs>
            </fuelFilter>
            <fuelCapacity>30</fuelCapacity>
            <initialFuelPercent>1</initialFuelPercent>
            <autoRefuelPercent>0.1667</autoRefuelPercent>
            <showFuelGizmo>true</showFuelGizmo>
            <atomicFueling>true</atomicFueling>
            <fuelMultiplier>0.5</fuelMultiplier>
            <consumeFuelOnlyWhenUsed>true</consumeFuelOnlyWhenUsed>
            <outOfFuelMessage>Cannot shoot: Needs new barrel</outOfFuelMessage>
            <fuelIconPath>UI/Overlays/Barrel</fuelIconPath>
        </li>
    </comps>
    <passability>PassThroughOnly</passability>
    <pathCost>50</pathCost>
    <fillPercent>0.4</fillPercent>
    <castEdgeShadows>true</castEdgeShadows>
    <hasTooltip>true</hasTooltip>
    <specialDisplayRadius>37</specialDisplayRadius>
    <thingCategories>
        <li>BuildingsSecurity</li>
    </thingCategories>
    <building>
        <ai_combatDangerous>true</ai_combatDangerous>
        <turretGunDef>Gun_TurretLongRange</turretGunDef>
        <turretBurstCooldownTime>5.15</turretBurstCooldownTime>
        <turretBurstWarmupTime>1.9</turretBurstWarmupTime>
        <turretTopGraphicPath>Things/Building/Security/TurretLongRange_Top</turretTopGraphicPath>
    </building>
    <modExtensions>
        <li Class="TurretExtensions.TurretFrameworkExtension">
            <shootingAccuracy>0.98</shootingAccuracy>
        </li>
    </modExtensions>
</ThingDef>
```
### Defining the Upgrade
Setting the costs and benefits of an upgrade is fairly straightforward, and you'd do so in a somewhat similar fashion to making a turret use Turret Extensions' mod extension, albeit with a significantly higher amount of variables that you can freely adjust per def (within reason).

In the case of the long-ranged turret, upgrading it will improve its accuracy even more, somewhat increase its rather low amount of hit points, as well as improve some other minor things. The cost: a higher power consumption, as well as some plasteel and advanced components.
```xml
        <li Class="TurretExtensions.CompProperties_Upgradable">
            <costStuffCount>50</costStuffCount>
            <costList>
                <Plasteel>15</Plasteel>
                <ComponentSpacer>2</ComponentSpacer>
            </costList>
            <researchPrerequisites>
                <li>GunTurrets</li>
                <li>PrecisionRifling</li>
            </researchPrerequisites>
            <workToUpgrade>7200</workToUpgrade>
            <constructionSkillPrerequisite>8</constructionSkillPrerequisite>
            <MaxHitPointsFactor>1.25</MaxHitPointsFactor>
            <basePowerConsumptionFactor>1.5</basePowerConsumptionFactor>
            <shootingAccuracyOffset>0.00666</shootingAccuracyOffset>
            <turretBurstWarmupTimeFactor>0.8</turretBurstWarmupTimeFactor>
            <effectiveBarrelDurabilityFactor>1.33333</effectiveBarrelDurabilityFactor>
        </li>
```
### An Upgradable Turret
Again, putting everything together, this is what an upgradable turret with a good per-tile accuracy looks like:
```xml
<ThingDef ParentName="BuildingBase">
    <defName>TurretGunLongRange</defName>
    <label>long-ranged turret</label>
    <description>Precise machining and advanced sensors allow for enhanced ranged capabilities, but still can't be directly controlled. Requires steel to replace its barrel after heavy use.</description>
    <thingClass>Building_TurretGun</thingClass>
    <statBases>
        <MaxHitPoints>70</MaxHitPoints>
        <Flammability>0.7</Flammability>
        <WorkToBuild>4000</WorkToBuild>
        <Mass>120</Mass>
        <Beauty>-20</Beauty>
    </statBases>
    <uiIconPath>Things/Building/Security/TurretLongRange_MenuIcon</uiIconPath>
    <uiIconScale>1.80</uiIconScale>
    <constructionSkillPrerequisite>6</constructionSkillPrerequisite>
    <researchPrerequisites>
        <li>GunTurrets</li>
        <li>PrecisionRifling</li>
    </researchPrerequisites>
    <terrainAffordanceNeeded>Light</terrainAffordanceNeeded>
    <designationCategory>Security</designationCategory>
    <costList>
        <Steel>105</Steel>
        <Plasteel>10</Plasteel>
        <ComponentIndustrial>6</ComponentIndustrial>
    </costList>
    <costStuffCount>90</costStuffCount>
    <stuffCategories>
        <li>Metallic</li>
    </stuffCategories>
    <placeWorkers>
        <li>PlaceWorker_TurretTop</li>
    </placeWorkers>
    <graphicData>
        <texPath>Things/Building/Security/TurretLongRange</texPath>
        <graphicClass>Graphic_Single</graphicClass>
        <drawSize>(3,3)</drawSize>
        <damageData>
            <rect>(0.2,0.2,0.6,0.6)</rect>
        </damageData>
    </graphicData>
    <minifiedDef>MinifiedThing</minifiedDef>
    <altitudeLayer>Building</altitudeLayer>
    <stealable>false</stealable>
    <rotatable>false</rotatable>
    <tickerType>Normal</tickerType>
    <comps>
        <li Class="CompProperties_Explosive">
            <explosiveRadius>2.4</explosiveRadius>
            <explosiveDamageType>Bomb</explosiveDamageType>
            <chanceNeverExplodeFromDamage>0.2</chanceNeverExplodeFromDamage>
        </li>
        <li Class="CompProperties_Forbiddable"/>
        <li Class="CompProperties_Power">
            <compClass>CompPowerTrader</compClass>
            <basePowerConsumption>120</basePowerConsumption>
        </li>
        <li Class="CompProperties_Flickable"/>
        <li Class="CompProperties_Breakdownable"/>
        <li Class="CompProperties_Refuelable">
            <fuelLabel>Shots until barrel change</fuelLabel>
            <fuelGizmoLabel>Barrel durability</fuelGizmoLabel>
            <fuelFilter>
                <thingDefs>
                    <li>Steel</li>
                </thingDefs>
            </fuelFilter>
            <fuelCapacity>30</fuelCapacity>
            <initialFuelPercent>1</initialFuelPercent>
            <autoRefuelPercent>0.1667</autoRefuelPercent>
            <showFuelGizmo>true</showFuelGizmo>
            <atomicFueling>true</atomicFueling>
            <fuelMultiplier>0.5</fuelMultiplier>
            <consumeFuelOnlyWhenUsed>true</consumeFuelOnlyWhenUsed>
            <outOfFuelMessage>Cannot shoot: Needs new barrel</outOfFuelMessage>
            <fuelIconPath>UI/Overlays/Barrel</fuelIconPath>
        </li>
        <li Class="TurretExtensions.CompProperties_Upgradable">
            <costStuffCount>50</costStuffCount>
            <costList>
                <Plasteel>15</Plasteel>
                <ComponentSpacer>2</ComponentSpacer>
            </costList>
            <researchPrerequisites>
                <li>GunTurrets</li>
                <li>PrecisionRifling</li>
            </researchPrerequisites>
            <workToUpgrade>7200</workToUpgrade>
            <constructionSkillPrerequisite>8</constructionSkillPrerequisite>
            <MaxHitPointsFactor>1.25</MaxHitPointsFactor>
            <basePowerConsumptionFactor>1.5</basePowerConsumptionFactor>
            <shootingAccuracyOffset>0.00666</shootingAccuracyOffset>
            <turretBurstWarmupTimeFactor>0.8</turretBurstWarmupTimeFactor>
            <effectiveBarrelDurabilityFactor>1.33333</effectiveBarrelDurabilityFactor>
        </li>
    </comps>
    <passability>PassThroughOnly</passability>
    <pathCost>50</pathCost>
    <fillPercent>0.4</fillPercent>
    <castEdgeShadows>true</castEdgeShadows>
    <hasTooltip>true</hasTooltip>
    <specialDisplayRadius>37</specialDisplayRadius>
    <thingCategories>
        <li>BuildingsSecurity</li>
    </thingCategories>
    <building>
        <ai_combatDangerous>true</ai_combatDangerous>
        <turretGunDef>Gun_TurretLongRange</turretGunDef>
        <turretBurstCooldownTime>5.15</turretBurstCooldownTime>
        <turretBurstWarmupTime>1.9</turretBurstWarmupTime>
        <turretTopGraphicPath>Things/Building/Security/TurretLongRange_Top</turretTopGraphicPath>
    </building>
    <modExtensions>
        <li Class="TurretExtensions.TurretFrameworkExtension">
            <shootingAccuracy>0.98</shootingAccuracy>
        </li>
    </modExtensions>
</ThingDef>
```

That concludes the documentation for Turret Extensions v1.1!