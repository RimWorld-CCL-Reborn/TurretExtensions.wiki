Turret Extensions (TE) adds a new mod extension called 'TurretFrameworkExtension' to open up previously hardcoded or unavailable values to XML. This allows for easy modification of said values. You can create new turrets that are dependent on TE, or XML patch turrets from other mods to utilise the extended framework.

To do either of the above, you'd use XML that's similar to the following:
#### Making a new turret
```xml
<ThingDef ParentName="BuildingBase">
    <defName>MyNewTurret</defName>
    <!-- standard turret XML goes here -->
    <modExtensions>
        <li Class="TurretExtensions.TurretFrameworkExtension">
            <!-- properties go here -->
        </li>
    </modExtensions>
</ThingDef>
```
#### XML patching an existing turret
```xml
<Operation Class="PatchOperationAddModExtension">
    <xpath>*/ThingDef[defName="SomeExistingTurret"]</xpath>
    <value>
        <li Class="TurretExtensions.TurretFrameworkExtension">
            <!-- properties go here -->
        </li>
    </value>
</Operation>
```

#### A full list of properties that TE currently opens up, along with their default values:
```xml
<li Class="TurretExtensions.TurretFrameworkExtension">
    <canForceAttack>false</canForceAttack>
    <useMannerShootingAccuracy>false</useMannerShootingAccuracy>
    <mannerShootingAccuracyOffset>0</mannerShootingAccuracyOffset>
    <useMannerAimingDelayFactor>false</useMannerAimingDelayFactor>
</li>
```

These are explained more in-depth on the 'Properties' page.

Next: [Properties](https://github.com/XeoNovaDan/ExtendedTurretFramework/wiki/Properties)
