This section of the document will quickly go through the creation of the XML for the Machine Gun Emplacement in TE Turret Expansion, a mod which utilizes the framework extensions offered by Turret Extensions.

### The Base XML
First off, we must create the actual turret building ThingDef. For now, we'll do a standard non-TE def which looks like this:
```xml
<ThingDef ParentName="BuildingBase">
    <defName>Turret_MGEmplacement</defName>
    <label>machine gun emplacement</label>
    <description>A fixed gun emplacement with a heavy machine gun mounted on top. Lethal, but offers inferior cover to sandbags.</description>
    <thingClass>Building_TurretGun</thingClass>
    <statBases>
        <MaxHitPoints>250</MaxHitPoints>
        <Flammability>0.7</Flammability>
        <WorkToBuild>11000</WorkToBuild>
        <Beauty>-60</Beauty>
    </statBases>
    <uiIconPath>Things/Building/Security/MachineGunEmplacement_MenuIcon</uiIconPath>
    <uiIconScale>1.80</uiIconScale>
    <constructionSkillPrerequisite>6</constructionSkillPrerequisite>
    <researchPrerequisites>
        <li>GasOperation</li>
    </researchPrerequisites>
    <terrainAffordanceNeeded>Heavy</terrainAffordanceNeeded>
    <designationCategory>Security</designationCategory>
    <costList>
        <Steel>100</Steel>
        <ComponentIndustrial>6</ComponentIndustrial>
    </costList>
    <costStuffCount>110</costStuffCount>
    <stuffCategories>
        <li>Metallic</li>
    </stuffCategories>
    <placeWorkers>
        <li>PlaceWorker_TurretTop</li>
    </placeWorkers>
    <graphicData>
        <texPath>Things/Building/Security/MachineGunEmplacement/MachineGunEmplacement</texPath>
        <graphicClass>Graphic_Multi</graphicClass>
        <drawSize>(3.5,1.5)</drawSize>
        <damageData>
            <cornerTL>Damage/Corner</cornerTL>
            <cornerTR>Damage/Corner</cornerTR>
            <cornerBL>Damage/Corner</cornerBL>
            <cornerBR>Damage/Corner</cornerBR>
        </damageData>
    </graphicData>
    <altitudeLayer>Building</altitudeLayer>
    <tickerType>Normal</tickerType>
    <comps>
        <li Class="CompProperties_Mannable">
            <manWorkType>Violent</manWorkType>
        </li>
        <li Class="CompProperties_Forbiddable"/>
        <li Class="CompProperties_Refuelable">
            <fuelLabel>Shots until barrel change</fuelLabel>
            <fuelGizmoLabel>Barrel durability</fuelGizmoLabel>
            <fuelFilter>
                <thingDefs>
                    <li>Steel</li>
                </thingDefs>
            </fuelFilter>
            <fuelCapacity>300</fuelCapacity>
            <initialFuelPercent>1</initialFuelPercent>
            <autoRefuelPercent>0.25</autoRefuelPercent>
            <showFuelGizmo>true</showFuelGizmo>
            <fuelMultiplier>3.75</fuelMultiplier>
            <consumeFuelOnlyWhenUsed>true</consumeFuelOnlyWhenUsed>
            <outOfFuelMessage>Cannot shoot: Needs new barrel</outOfFuelMessage>
            <fuelIconPath>UI/Overlays/Barrel</fuelIconPath>
        </li>
    </comps>
    <passability>PassThroughOnly</passability>
    <pathCost>70</pathCost>
    <size>(3,1)</size>
    <hasInteractionCell>True</hasInteractionCell>
    <interactionCellOffset>(0,0,-1)</interactionCellOffset>
    <fillPercent>0.5</fillPercent>
    <castEdgeShadows>true</castEdgeShadows>
    <hasTooltip>true</hasTooltip>
    <specialDisplayRadius>30.9</specialDisplayRadius>
    <building>
        <turretGunDef>Gun_TurretMGEmplacement</turretGunDef>
        <turretBurstCooldownTime>3.6</turretBurstCooldownTime>
        <turretBurstWarmupTime>1.8</turretBurstWarmupTime>
        <turretTopGraphicPath>Things/Building/Security/MachineGunEmplacement_Top</turretTopGraphicPath>
    </building>
</ThingDef>
```
### Utilizing Turret Extensions
Now that the standard building def has been created for the machine gun emplacement, it's possible to have it actually utilize the framework extensions offered by Turret Extensions. In this particular building's case, it was given the ``useMannerShootingAccuracy`` and ``useMannerAimingDelayFactor`` properties so that it actually factors in the manning colonist's shooting accuracy and aiming time stats.

The following XML was added to the end of the ThingDef as a result:
```xml
    <modExtensions>
        <li Class="TurretExtensions.TurretFrameworkExtension">
            <useMannerShootingAccuracy>true</useMannerShootingAccuracy>
            <useMannerAimingDelayFactor>true</useMannerAimingDelayFactor>
        </li>
    </modExtensions>
```

### The Final XML
Now that the manned turret modifications have been made, this is what the entire XML for the turret looks like when everything gets tied together:
```xml
<ThingDef ParentName="BuildingBase">
    <defName>Turret_MGEmplacement</defName>
    <label>machine gun emplacement</label>
    <description>A fixed gun emplacement with a heavy machine gun mounted on top. Lethal, but offers inferior cover to sandbags.</description>
    <thingClass>Building_TurretGun</thingClass>
    <statBases>
        <MaxHitPoints>250</MaxHitPoints>
        <Flammability>0.7</Flammability>
        <WorkToBuild>11000</WorkToBuild>
        <Beauty>-60</Beauty>
    </statBases>
    <uiIconPath>Things/Building/Security/MachineGunEmplacement_MenuIcon</uiIconPath>
    <uiIconScale>1.80</uiIconScale>
    <constructionSkillPrerequisite>6</constructionSkillPrerequisite>
    <researchPrerequisites>
        <li>GasOperation</li>
    </researchPrerequisites>
    <terrainAffordanceNeeded>Heavy</terrainAffordanceNeeded>
    <designationCategory>Security</designationCategory>
    <costList>
        <Steel>100</Steel>
        <ComponentIndustrial>6</ComponentIndustrial>
    </costList>
    <costStuffCount>110</costStuffCount>
    <stuffCategories>
        <li>Metallic</li>
    </stuffCategories>
    <placeWorkers>
        <li>PlaceWorker_TurretTop</li>
    </placeWorkers>
    <graphicData>
        <texPath>Things/Building/Security/MachineGunEmplacement/MachineGunEmplacement</texPath>
        <graphicClass>Graphic_Multi</graphicClass>
        <drawSize>(3.5,1.5)</drawSize>
        <damageData>
            <cornerTL>Damage/Corner</cornerTL>
            <cornerTR>Damage/Corner</cornerTR>
            <cornerBL>Damage/Corner</cornerBL>
            <cornerBR>Damage/Corner</cornerBR>
        </damageData>
    </graphicData>
    <altitudeLayer>Building</altitudeLayer>
    <tickerType>Normal</tickerType>
    <comps>
        <li Class="CompProperties_Mannable">
            <manWorkType>Violent</manWorkType>
        </li>
        <li Class="CompProperties_Forbiddable"/>
        <li Class="CompProperties_Refuelable">
            <fuelLabel>Shots until barrel change</fuelLabel>
            <fuelGizmoLabel>Barrel durability</fuelGizmoLabel>
            <fuelFilter>
                <thingDefs>
                    <li>Steel</li>
                </thingDefs>
            </fuelFilter>
            <fuelCapacity>300</fuelCapacity>
            <initialFuelPercent>1</initialFuelPercent>
            <autoRefuelPercent>0.25</autoRefuelPercent>
            <showFuelGizmo>true</showFuelGizmo>
            <fuelMultiplier>3.75</fuelMultiplier>
            <consumeFuelOnlyWhenUsed>true</consumeFuelOnlyWhenUsed>
            <outOfFuelMessage>Cannot shoot: Needs new barrel</outOfFuelMessage>
            <fuelIconPath>UI/Overlays/Barrel</fuelIconPath>
        </li>
        <li Class="TurretExtensions.CompProperties_Upgradable">
            <costStuffCount>80</costStuffCount>
            <costList>
                <ComponentIndustrial>2</ComponentIndustrial>
            </costList>
            <researchPrerequisites>
                <li>GasOperation</li>
            </researchPrerequisites>
            <constructionSkillPrerequisite>6</constructionSkillPrerequisite>
            <MaxHitPointsFactor>1.5</MaxHitPointsFactor>
            <turretBurstCooldownTimeFactor>0.75</turretBurstCooldownTimeFactor>
        </li>
    </comps>
    <passability>PassThroughOnly</passability>
    <pathCost>70</pathCost>
    <size>(3,1)</size>
    <hasInteractionCell>True</hasInteractionCell>
    <interactionCellOffset>(0,0,-1)</interactionCellOffset>
    <fillPercent>0.5</fillPercent>
    <castEdgeShadows>true</castEdgeShadows>
    <hasTooltip>true</hasTooltip>
    <specialDisplayRadius>30.9</specialDisplayRadius>
    <building>
        <turretGunDef>Gun_TurretMGEmplacement</turretGunDef>
        <turretBurstCooldownTime>3.6</turretBurstCooldownTime>
        <turretBurstWarmupTime>1.8</turretBurstWarmupTime>
        <turretTopGraphicPath>Things/Building/Security/MachineGunEmplacement_Top</turretTopGraphicPath>
    </building>
    <modExtensions>
        <li Class="TurretExtensions.TurretFrameworkExtension">
            <useMannerShootingAccuracy>true</useMannerShootingAccuracy>
            <useMannerAimingDelayFactor>true</useMannerAimingDelayFactor>
        </li>
    </modExtensions>
</ThingDef>

<ThingDef ParentName="BaseBullet">
    <defName>Bullet_TurretMGEmplacement</defName>
    <label>heavy machine gun bullet</label>
    <graphicData>
        <texPath>Things/Projectile/Bullet_Big</texPath>
        <graphicClass>Graphic_Single</graphicClass>
    </graphicData>
    <projectile>
        <damageDef>Bullet</damageDef>
        <damageAmountBase>18</damageAmountBase>
        <stoppingPower>1.0</stoppingPower>
        <speed>70</speed>
    </projectile>
</ThingDef>

<ThingDef ParentName="BaseHumanGun">
    <defName>Gun_TurretMGEmplacement</defName>
    <label>heavy machine gun</label>
    <graphicData>
        <texPath>Things/Building/Security/MachineGunEmplacement_Top</texPath>
        <graphicClass>Graphic_Single</graphicClass>
    </graphicData>
    <menuHidden>true</menuHidden>
    <description>Heavy machine gun mounted on top of a solid object.</description>
    <soundInteract>Interact_Rifle</soundInteract>
    <tradeability>None</tradeability>
    <destroyOnDrop>true</destroyOnDrop>
    <useHitPoints>false</useHitPoints>
    <statBases>
        <Mass>40</Mass>
        <Flammability>0</Flammability>
        <AccuracyTouch>0.44</AccuracyTouch>
        <AccuracyShort>0.53</AccuracyShort>
        <AccuracyMedium>0.39</AccuracyMedium>
        <AccuracyLong>0.22</AccuracyLong>
        <RangedWeapon_Cooldown>3.6</RangedWeapon_Cooldown>
        <DeteriorationRate>0</DeteriorationRate>
    </statBases>
    <weaponTags Inherit="False">
        <li>TurretGun</li>
    </weaponTags>
    <verbs>
        <li>
            <verbClass>Verb_Shoot</verbClass>
            <hasStandardCommand>true</hasStandardCommand>
            <defaultProjectile>Bullet_TurretMGEmplacement</defaultProjectile>
            <warmupTime>1.8</warmupTime>
            <ticksBetweenBurstShots>9</ticksBetweenBurstShots>
            <burstShotCount>6</burstShotCount>
            <range>30.9</range>
            <soundCast>Shot_HeavySMG</soundCast>
            <soundCastTail>GunTail_Heavy</soundCastTail>
            <muzzleFlashScale>9</muzzleFlashScale>
            <consumeFuelPerShot>1</consumeFuelPerShot>
            <targetParams>
                <canTargetLocations>true</canTargetLocations>
            </targetParams>
        </li>
    </verbs>
</ThingDef>
```

And that concludes how to make a turret use the Mod Extension that Turret Extensions offers!

To learn how to make a turret upgradable, [see here](https://github.com/XeoNovaDan/TurretExtensions/wiki/CompUpgradable).