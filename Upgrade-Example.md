Taking the machine gun emplacement's XML from an example of making a turret use the Extended Turret Framework from Turret Extensions ([see here](https://github.com/XeoNovaDan/TurretExtensions/wiki/An-Example)), this section will quickly go through making that turret upgradable.

As upgradability has been implemented in the form of a Comp, you'd make a turret upgradable by giving the turret's building's ThingDef CompUpgradable.

### The Current XML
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
```
### Defining the Upgrade
Setting the costs and benefits of an upgrade is fairly straightforward, and you'd do so in a somewhat similar fashion to making a turret use Turret Extensions' mod extension, albeit with many more variables that you can freely adjust (within reason) per def to make your turret unique!

In the case of the machine gun emplacement, upgrading it will simply increase the amount of hit points it has by 50% as well as shorten its cooldown time somewhat. As the scope of this particular upgrade is rather narrow, the cost will also be relatively low: 80 of whatever material the machine gun emplacement is made out of, and 2 components.

To implement this upgrade, the following XML was added to the ``comps`` in the ThingDef:
```xml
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
```
### An Upgradable, Proper Manned Turret!
Combining the new XML above with the old XML that the machine gun emplacement had, we're now left with the following XML which is identical to what's used in TE Turret Expansion:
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
```

That concludes the documentation for Turret Extensions v1.1!