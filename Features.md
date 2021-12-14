Below is a list of features that the community framework currently has. 

# 1. Changes to Existing Systems

## 1.1 Make any type of pawn craftable
_Author: ISOREX_

This allows you to make any kind of pawn craftable. This means that you can have a new recipe which when completed spawns a new pawn. Works for both humans and animals. 

### 1.1.1 How to get it to work for your mod
`CompProperties_Hatcher` has been patched to allow any type of pawn to be crafted and spawned through this system.
To get it to work, follow these steps:
1. Create a new item, and add the following comp to it.
````
<comp>
   <li Class="CompProperties_Hatcher">
      <hatcherDaystoHatch>0.5</hatcherDaystoHatch>
      <hatcherPawn>StrangerInBlack</hatcherPawn>
   </li>
</comp>
````
2. Create a recipe for the item at the table where you want your pawn to be crafted at.

### 1.1.2. Options
1. `<hatcherDaystoHatch>` is how long it takes for your item to transform into a pawn. Set it to 0.0001 to be instant.

2. `<hatcherPawn>` this is the PawnKindDef that will be spawned. Input its defName here. 

# 2. ThingComps

## 2.1. Linkable facilities unlock new recipes for a workbench
_Author: ISOREX_

This allows you to add recipes to a workbench which are unlocked when a set facility is connected. The recipes are also removed when the facility is.

### 2.1.1. How to get it to work for your mod
1. Add the following comp to the workbench. The workbench also requires the `CompProperties_AffectedByFacilities` comp.
````
<li Class="CF.CompProperties_UnlocksRecipe">
   <linkableFacilities>
      <!-- With quality requirement -->
      <li>
         <targetFacility>TestCabinet</targetFacility>
         <minQuality>Good</minQuality>
      </li>
      <!-- Or without quality requirement -->
      <li>
         <targetFacility>ToolCabinet</targetFacility>
      </li>
   </linkableFacilities>
   <recipes>
      <li>ExtractMetalFromSlag</li>
   </recipes>
</li>
````

### 2.1.2. Options
1. `<targetFacility>` is the defName of the facility that is required to be linked in order for the recipes to be added.
2. `<minQuality>` is the minimum quality the facility requires in order for the recipes to be added.
3. `<recipes>` this is a list of RecipeDefs that are added when the facility is linked. 

## 2.2 Remote trigger for explosives
_Authors: Dninemfive, Taranchuk, ChickenPlucker_

This adds a button to explosives that allows you to manually trigger them. 

### 2.2.1. How to get it to work for your mod
1. Add the following comp to your explosive. Make sure it also has the `CompProperties_Explosive` comp.
````
<li Class="CF.CompProperties_RemoteTrigger">
   <texPath>UI/Commands/trigger</texPath>		
</li>
````

### 2.2.2. Options
1. `<texPath>` the texture path to the icon that the gizmo will show.

# 3. HediffComps

## 3.1. Ignore path cost
_Author: PrincessOfEvil_

This lets pawns ignore the move speed of a tile when they have this hediff.

### 3.1.1. How to get it to work for your mod
1. Add the following comp to your HediffDef:
````
<li>
   <compClass>CF.HediffComp_IgnorePathCost</compClass>
</li>
````

## 3.2. HealPermanentWoundsConfigurable Hediff Comp
_Author: Turnovus_

A far more configurable version of the HealPermanentWounds comp used by Luciferium. It has a number of additional features such as a custom interval, a whitelist/blacklist, optional side-effects, and the ability to restore missing parts.

### 3.2.1. How to get it to work for your mod
Add HediffCompProperties_HealPermanentWoundsConfigurable to your Hediff's comps.
This is an example of what your comps might look like:
````
<li Class="CF.HediffCompProperties_HealPermanentWoundsConfigurable">
    <!--Below is a list of side effects. See section 6.3 for more information.-->
    <regenHediffs>
	<li Class="CF.RegenSideEffect">
            <!--Any Hediff can be used, even custom ones-->
	    <hediffDef>PartialRegeneration</hediffDef>
	    <severity>0.95~0.95</severity>
	    <useInjurySeverityMult>true</useInjurySeverityMult>
	</li>
	<li Class="CF.RegenSideEffect">
	    <hediffDef>Carcinoma</hediffDef>
	    <percentChance>0.05</percentChance>
	    <severity>0.05~0.35</severity>
	</li>
    </regenHediffs>
    <!--It is recommended to blacklist all chronic side-effects-->
    <blacklist>
	<li>Carcinoma</li>
    </blacklist>
    <regenInterval>1~2</regenInterval>
    <!--A tenth of a day-->
    <regenIntervalTicks>6000</regenIntervalTicks>
    <!--The following fields contain their default values.
    Removing them would not cause the comp to function differently.
    They are here for demonstration.-->
    <injuryRegenListMode>None</injuryRegenListMode>
    <usesBeforeExhaustion>-1</usesBeforeExhaustion>
    <canHealDestroyed>false</canHealDestroyed>
</li>
````
### 3.2.2. Options
`<blacklist>` or `<whitelist>` - A list of `HediffDef`s that will be excluded or included respectively. If a whitelist is in use, all non-whitelisted `HediffDef`s will be ignored. It is not intended to use both a whitelist and a blacklist. If neither list is used, all chronic Hediffs will be accepted unless another field prevents it.

`<regenHediffs>` - A list of side-effects to be applied randomly to restored parts. See section 6.3 for information on defining side-effects.

`<canHealDestroyed>` - A boolean value. If true, the "missing part" Hediff will be considered curable, meaning that your Hediff will allow severed limbs to be regenerated.

`<injuryRegenListMode>` - Whether all Hediffs with the `Hediff_Injury` class should be treated as whitelisted, blacklisted, or normal. This allows you to account for all injuries, including those added by other mods, as long as they are inheretid from `Hediff_Injury`. It is still possible to define a manual whitelist or blacklist if an auto-list is in use. This means you can, for example, whitelist all injuries except for a specific few that have been blacklisted. Acceptable values are `Whitelist`, `Blacklist`, and `None`.

`<regenInterval>` and `<regenIntervalTicks>` - Used to define how long it should take for regeneration attempts to occur. `regenIntervalTicks` represents a period of time in ticks, which is then multiplied by a random value within the range of `regenInterval` So if you wanted to, for example, regenerate once every 1-5 days, you would set `regenIntervalTicks` to one day (60000 ticks), and then set `regenInterval` to `1~5`.

`<usesBeforeExhaustion>` - The number of times that regeneration will be attempted. Regeneration will only be attempted if the number of remaining uses is not equal to 0. Setting this value to -1 will give it infinite uses.

`<removeParentOnExhaustion>` - A boolean value. If true, the comp's parent Hediff will be removed from its pawn if the remaining number of uses is 0.

### 3.2.3. Adding Side-Effects
Here is an example of what a side-effect might look like inside of your HediffComp:
````
<regenHediffs>
    <li>
        <hediffDef>Carcinoma</hediffDef>
        <percentChance>0.05</percentChance>
        <severity>0.05~0.35</severity>
        <useInjurySeverityMult>false</useInjurySeverityMult>
        <isGlobalHediff>false</isGlobalHediff>
    </li>
</regenHediffs>
````
First of all, each list item (li) needs the `CF.RegenSideEffect` class.

Next, the following options exist to customize side-effects:

`<hediffDef>` - The Def of the Hediff that will be applied. This field is required.

`<percentChance>` - Percent chance, represented as a decimal, that this side-effect will be applied upon successful regeneration. Setting this value to `1.0` will always apply the side-effect.

`<severity>` - A float range, the applied Hediff's severity will be set to a random value within this range.

`<useInjurySeverityMult>` - A boolean value. If true, the applied Hediff's severity will be affected by the severity of the cured Hediff. If it is a normal Hediff, the severity will be multiplied directly. If it is an injury, the severity will be multiplied by damage over the part's health. If it is a missing part, no multiplier is applied.

`<isGlobalHediff>` - A boolean value. If true, the effect will be applied to the whole body instead of the regenerated part.

## 3.3. Safely Remove Hediffs During HealthTick
_Author: Turnovus_

Generally, having hediffs that cure other hediffs can be a bit of a mixed bag. You can't call the `RemoveHediff` function on a Pawn that is having its hediffs checked, because that would result in an error caused by a collection being modified while it is being enumerated. In many cases, it would be possible to simply set the severity of the cured hediff to 0. However, not all hediffs are created equally, and some of them do not factor in severity when determining if they should be removed when it is safe to do so. This is where `HediffComp_ShouldRemove` comes in.

### 3.3.1. How to get it to work for your mod
Simply add a new instance of `HediffComp_ShouldRemove` to the hediff's comp list. Like so:
```c#
if (hediff is HediffWithComps withComps)
{
  withComps.comps.Add(new HediffComp_ShouldRemove());
}
```

### 3.3.2. Limitations
First of all, being a comp, this solution will only work on hediffs derived from `HediffWithComps`.

Second, some hediff classes specifically override the `ShouldRemove` method, which is responsible for checking if a hediff should be removed for any number of reasons. To be exact, classes like those used for missing or added parts will never specify that they should be removed, even if their comps say otherwise. The class for missing parts (`Hediff_MissingPart`) has been specifically patched by Community Framework to support `HediffComp_ShouldRemove`. However, any other hediff classes that exhibit this behavior must still be patched.

## 3.4. Make Hediffs React to Other Hediffs Being Added
_Author: Turnovus_

`HediffComp_OnHediffAdded` is a base `HediffComp` that can be used to create other `HediffComp`s that execute code whenever a sibling `Hediff` is added.

### 3.4.1. How to get it to work for your mod
Any `HediffComp` that derives from this class will have the `OnHediffAdded` method, which is called whenever a sibling `Hediff` is added to the parent `Pawn`. All that is left is to override this method. For example:
```cs
class MyHediffComp : HediffComp_OnHediffAdded
{
    public override void OnHediffAdded(ref hediff)
    {
        Log.Message(Pawn.Label + " has contracted " + hediff.Label);
    }
}
```

### 3.4.2. Notes
The `hediff` parameter is passed as a reference, meaning you will need to use the `ref` keyword when overriding the method. This also means you can modify the `Hediff` that was just added; for example, you could create a `Hediff` that offsets the severity of other `Hediff`s. See section 3.5. for an example.

## 3.5. Create a Hediff that Adjusts the Duration or Severity of a Newly Added Hediff
_Author: Turnovus_

`HediffComp_MultiplyOtherHediffDuration` and `HediffComp_MultiplyOtherHediffSeverity` can adjust the duration and severity of newly added `Hediff`s respectively. An example of why you would want to use this: Adding an implant that makes diseases shorter, or add a debuff that makes the pawn more susceptible to other debuffs.

### 3.5.1. Getting it to work for your mod
Both `HediffComp_MultiplyOtherHediffDuration` and `HediffComp_MultiplyOtherHediffSeverity` use `HediffCompProperties_MultiplyOtherHediff` for their properties. Because of this, it is important to set the `compClass` when writing out the comp in XML.

Note: Because some `Hediff`s handle duration differently, it's important to note that "duration" in this context refers to `HediffComp_Disappears.ticksToDisappear`. As such, only `Hediff`s with this comp can be affected by `HediffComp_MultiplyOtherHediffDuration`.

Below is an example of setting up the comps:
```xml
<comps>
  <!-- Both comps use the same properties class. Remember to set compClass! -->
  <!-- This first comp will halve the duration of brain shock. -->
  <li Class="CF.HediffCompProperties_MultiplyOtherHediff">
    <compClass>CF.HediffComp_MultiplyOtherHediffDuration</compClass>
    <affectedHediffs>
      <!-- You can put any Hediffs here, as long as they use HediffComp_Disappears -->
      <li>BrainShock</li>
    </affectedHediffs>
    <!-- Setting this value to something higher than 1 will make the duration longer. -->
    <multiplier>0.5</multiplier>
  </li>
  <!-- This next comp will cause hypothermia to progress more quickly. -->
  <li Class="CF.HediffCompProperties_MultiplyOtherHediff>
    <compClass>CF.HediffComp_MultiplyOtherHediffSeverity</compClass>
    <affectedHediffs>
      <!-- Remember that not all Hediffs actually use severity! -->
      <li>Hypothermia</li>
    </affectedHediffs>
    <multiplier>2.0</multiplier>
  </li>
</comps>
```

### 3.5.2. Options
Options for both `HediffComp_MultiplyOtherHediffDuration` and `HediffComp_MultiplyOtherHediffSeverity` can both be found in `HediffCompProperties_MultiplyOtherHediff`

`<affectedHediffs> - A list of `HediffDef`s. If a sibling `Hediff` is added with one of these `Def`s, then it will have either its duration or severity multiplied by `multiplier`. Please note that if the added hediff's def is in `affectedHediffs`, but is not affected by severity or duration, then the comp will silently fail.

`<multiplier>` - The value that affected `Hediff`s will have their duration or severity multiplied by

## 3.6. Create a Hediff That Offsets Quality of Created Items
_Author: Turnovus_

`HediffComp_CraftedQualityOffset` allows `Hediff`s to randomly offset the quality of items created by the affected pawn. It also supports multiple stages, allowing for different degrees of quality offset depending on severity.

### 3.6.1. Getting it to work for your mod

Below is an exhaustive example of the comp in use:
```xml
<li Class="CF.HediffCompProperties_CraftedQualityOffset>
  <stages>
    <!-- At 50% severity, increase quality by one level. -->
    <li>
      <minSeverity>0.5</minSeverity>
      <offset>1</offset>
    </li>
    <!-- At 100% severity, increase quality by two levels. -->
    <li>
      <minSeverity>1.0</minSeverity>
      <offset>2</offset>
    <li>
  </stages>
  <!-- Only offset the quality 20% of the time. -->
  <percentChance>0.2</percentChance>
</li>
```

# 4. DefModExtensions

## 4.1 Ignore need for PawnKinds
_Author: PrincessOfEvil_

This lets you ignore certain needs for a pawn.

### 4.1.1. How to get it to work for your mod
1. Add a defmodextension to your selected pawnkind. Add the following code:
````
<modExtensions>
   <li Class="CF.IgnoreNeed">
      <needs>
         <li>Hunger</li>
      </needs>
   </li>
</modExtensions>
````

### 4.1.2. Options
1. `<needs>` this is a list of NeedDefs to ignore.

## 4.2. Assign Specific Diseases to Be Caused Randomly by Trait Degrees.
_Author: Turnovus_

Vanilla RimWorld has a trait called "Sickly", which causes the pawn with the trait to contract random diseases at random times. To facilitate this, the vanilla trait degree datas have a field that allows modders to set the "mean time before" a random disease occurs. However, there is no system in vanilla to specify which diseases are applied, as they are always based on the pawn's current biome. Community Framework provides an alternative to this system in the form of a `DefModExtension` called `TraitRandomDiseasePool`, which allows for pools of disease-causing events to be defined, each with their own random selection weight.

### 4.2.1. How to get it to work for your mod
Simply add `TraitRandomDiseasePool` to your `modExtensions`, and configure it. Below is an exhaustive example of the features provided:
```xml
<modExtensions>
	<li Class="CF.TraitRandomDiseasePool">
		<pools>
			<li>
				<mtbDiseaseDays>2</mtbDiseaseDays>
				<degree>0</degree>
				<diseases>
					<li>
						<key>Disease_Flu</key>
						<value>3</value>
					</li>
                                        <!-- The following two are references to custom-made disease-causing incidents -->
					<li>
						<key>Disease_Breakdown</key>
						<value>1</value>
					</li>
					<li>
						<key>Disease_Poison</key>
						<value>2</value>
					</li>
				</diseases>
			</li>
		</pools>
	</li>
</modExtensions>
```

### 4.2.2. Options
`mtbDiseaseDays` - The "mean time before" each disease occurs, in days.

`degree` - The exact trait degree required for diseases to occur. This value defaults to 0, so it's recommended to leave it undefined for singular traits.

`diseases` - A dictionary, represents the pool of diseases that can be caused. The keys should be `IncidentDef`s that use the `IncidentWorker_Disease` class, and the keys should be the rate at which they occur compared to other diseases in the pool.