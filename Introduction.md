Extended Turret Framework makes use of a new mod extension called 'TurretFrameworkExtension' to open up previously hardcoded or unavailable values to XML, which allows for easy modification of said values. You can create new turrets which are dependent on Extended Turret Framework, or XML patch turrets from other mods to leverage the extended framework.

To do either of the above, you'd use XML that's similar to the following:
#### Making a new turret
```xml
<ThingDef ParentName="BuildingBase">
    <defName>MyNewTurret</defName>
    <!-- standard turret XML goes here -->
    <modExtensions>
        <li Class="ExtendedTurretFramework.TurretFrameworkExtension">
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
        <li Class="ExtendedTurretFramework.TurretFrameworkExtension">
            <!-- properties go here -->
        </li>
    </value>
</Operation>
```
Properties are on the next page...
