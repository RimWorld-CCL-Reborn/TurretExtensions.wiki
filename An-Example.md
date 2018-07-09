**Note:** This section is due for a rewrite since the mini-sniper turret no longer relies on Turret Extensions for its basic functionality, as shooting accuracy is no longer hardcoded.


***


This section of the document will quickly go through the creation of the XML for the long-ranged turret in TE Turret Expansion, a mod which utilizes the Extended Turret Framework.

### The Base XML
First off, we must create the actual turret building ThingDef. For now, we'll do a standard non-TE def which looks like this:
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
</ThingDef>
```
### Utilizing Turret Extensions
Now that the standard building def has been created for the long-ranged turret, there is one clear problem: the turret only has a per-tile accuracy of 96%. This means that it'll perform poorly at longer distances. However, thanks to TE, this turret's accuracy can be increased which'll make it more effective at its intended optimal distances.

In the case of the long-range turret, its per-tile accuracy was increased to 98% which matches a baseline level 14 shooter. The following XML was added at the end of the ThingDef to achieve this:
```xml
    <modExtensions>
        <li Class="TurretExtensions.TurretFrameworkExtension">
            <shootingAccuracy>0.98</shootingAccuracy>
        </li>
    </modExtensions>
```

### The Final XML
Now that the accuracy modification has been made, this is what the entire XML for the turret looks like when everything gets tied together:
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

<ThingDef ParentName="BaseBullet">
    <defName>Bullet_TurretGunLongRange</defName>
    <label>long-ranged turret bullet</label>
    <graphicData>
        <texPath>Things/Projectile/Bullet_Big</texPath>
        <graphicClass>Graphic_Single</graphicClass>
    </graphicData>
    <projectile>
        <damageDef>Bullet</damageDef>
        <damageAmountBase>20</damageAmountBase>
        <speed>100</speed>
    </projectile>
</ThingDef>

<ThingDef ParentName="BaseHumanGun">
    <defName>Gun_TurretLongRange</defName>
    <label>long-ranged turret gun</label>
    <graphicData>
        <texPath>Things/Item/Equipment/WeaponRanged/ChargeRifle</texPath>
        <graphicClass>Graphic_Single</graphicClass>
    </graphicData>
    <menuHidden>true</menuHidden>
    <description>High-powered gun attached to a turret.</description>
    <soundInteract>Interact_Rifle</soundInteract>
    <tradeability>None</tradeability>
    <destroyOnDrop>true</destroyOnDrop>
    <useHitPoints>false</useHitPoints>
    <statBases>
        <Mass>40</Mass>
        <Flammability>0</Flammability>
        <AccuracyTouch>0.50</AccuracyTouch>
        <AccuracyShort>0.80</AccuracyShort>
        <AccuracyMedium>0.88</AccuracyMedium>
        <AccuracyLong>0.80</AccuracyLong>
        <RangedWeapon_Cooldown>0.66</RangedWeapon_Cooldown>
        <DeteriorationRate>0</DeteriorationRate>
    </statBases>
    <weaponTags Inherit="False">
        <li>TurretGun</li>
    </weaponTags>
    <verbs>
        <li>
            <verbClass>Verb_Shoot</verbClass>
            <hasStandardCommand>true</hasStandardCommand>
            <defaultProjectile>Bullet_TurretGunLongRange</defaultProjectile>
            <warmupTime>1.5</warmupTime>
            <range>36.9</range>
            <soundCast>Shot_SniperRifle</soundCast>
            <soundCastTail>GunTail_Heavy</soundCastTail>
            <muzzleFlashScale>9</muzzleFlashScale>
            <consumeFuelPerShot>1</consumeFuelPerShot>
        </li>
    </verbs>
</ThingDef>
```

And that concludes how to make a turret use the Mod Extension that Turret Extensions offers!

To learn how to make a turret upgradable, [see here](https://github.com/XeoNovaDan/TurretExtensions/wiki/CompUpgradable).