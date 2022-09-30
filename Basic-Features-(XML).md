Below is a list of features that the community framework currently has. 

# 1. Changes to Existing Systems

This space intentionally left blank.

# 2. ThingComps

## 2.1. Linkable facilities unlock new recipes for a workbench
_Author: ISOREX_

This allows you to add recipes to a workbench which are unlocked when a set facility is connected. The recipes are also removed when the facility is.

### 2.1.1. How to get it to work for your mod
1. Add the following comp to the workbench. The workbench also requires the `CompProperties_AffectedByFacilities` comp.
````xml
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
1. `<targetFacility>` is the defName of the facility that is required to be linked for the recipes to be added.
2. `<minQuality>` is the minimum quality the facility requires for the recipes to be added.
3. `<recipes>` this is a list of RecipeDefs that are added when the facility is linked. 

## 2.2 Remote trigger for explosives
_Authors: Dninemfive, Taranchuk, ChickenPlucker_

This adds a button to explosives that allows you to manually trigger them. 

### 2.2.1. How to get it to work for your mod
1. Add the following comp to your explosive. Make sure it also has the `CompProperties_Explosive` comp.
````xml
<li Class="CF.CompProperties_RemoteTrigger">
   <texPath>UI/Commands/trigger</texPath>		
</li>
````

### 2.2.2. Options
1. `<texPath>` - The texture path to the icon that the gizmo will show.

## 2.3. Create Things that Repair Themselves Over Time
_Author: dninemfive_

`CompSelfRepair` will increase its parent's hitpoints by one point after a certain interval. Intended for use with the `DefModExtension` [`CompsToAddWithStuff`](https://github.com/ISOR3X/communityframework/wiki/Basic-Features-(XML)#44-create-stuff-that-adds-comps-to-things-made-of-it).

This does require that the parent `Thing` uses hitpoints. If not, the `ThingComp` will fail silently. It also requires the parent thing to use the `Normal` `TickerType`.

### 2.3.1. How to get it to work for your mod

Below is an exhaustive example of the `ThingComp`, with default values:

```xml
<comps>
    <li Class="CF.CompProperties_SelfRepair">
        <tickInterval>250</tickInterval>
    </li>
</comps>
```

### 2.3.2. Options

`tickInterval` - How long to wait after adding a hitpoint. A lower value will cause faster regeneration.

## 2.4. Make Buildings that Uninstall or Destroy Themselves if Their Location Becomes Invalid
_Author: dninemfive_

`CompValidator`, when used on a building, will regularly check if its parent is placed in a valid location, based on its `PlaceWorker`s. If the parent building is no longer valid, then it will be uninstalled if possible, and destroyed otherwise.

### 2.4.1. How to get it to work for your mod

Below is an exhaustive example of the `ThingComp`, with default values:

```xml
<comps>
    <li Class="CF.CompProperties_Validator">
        <tickInterval>250</tickInterval>
    </li>
</comps>
```

### 2.4.2. Options

`tickInterval` - How long to wait before re-checking that the parent is in a valid place. A lower value will check more frequently, which may cause performance issues depending on the `PlaceWorker`s used.

# 3. HediffComps

## 3.1. Add Hediffs that Allow Pawns to "Float" Over Terrain
_Author: PrincessOfEvil_

This lets pawns ignore the movement speed of a tile when they have this hediff.

### 3.1.1. How to get it to work for your mod
1. Add the following comp to your HediffDef:
````xml
<li>
   <compClass>CF.HediffComp_IgnorePathCost</compClass>
</li>
````

## 3.2. HealPermanentWoundsConfigurable Hediff Comp
_Author: Turnovus_

A far more configurable version of the HealPermanentWounds comp used by Luciferium. It has some additional features such as a custom interval, a whitelist/blacklist, optional side-effects, and the ability to restore missing parts.

### 3.2.1. How to get it to work for your mod
Add HediffCompProperties_HealPermanentWoundsConfigurable to your Hediff's comps.
This is an example of what your comps might look like:
````xml
<li Class="CF.HediffCompProperties_HealPermanentWoundsConfigurable">
    <!--Below is a list of side effects. See section 6.3 for more information.-->
    <regenHediffs>
	<li>
            <!--Any Hediff can be used, even custom ones-->
	    <hediffDef>PartialRegeneration</hediffDef>
	    <severity>0.95~0.95</severity>
	    <useInjurySeverityMult>true</useInjurySeverityMult>
	</li>
	<li>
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

`<regenHediffs>` - A list of side effects to be applied randomly to restored parts. See section 6.3 for information on defining side effects.

`<canHealDestroyed>` - A boolean value. If true, the "missing part" Hediff will be considered curable, meaning that your Hediff will allow severed limbs to be regenerated.

`<injuryRegenListMode>` - Whether all Hediffs with the `Hediff_Injury` class should be treated as whitelisted, blacklisted, or normal. This allows you to account for all injuries, including those added by other mods, as long as they are inherited from `Hediff_Injury`. It is still possible to define a manual whitelist or blacklist if an auto-list is in use. This means you can, for example, whitelist all injuries except for a specific few that have been blacklisted. Acceptable values are `Whitelist`, `Blacklist`, and `None`.

`<regenInterval>` and `<regenIntervalTicks>` - Used to define how long it should take for regeneration attempts to occur. `regenIntervalTicks` represents a period in ticks, which is then multiplied by a random value within the range of `regenInterval` So if you wanted to, for example, regenerate once every 1-5 days, you would set `regenIntervalTicks` to one day (60000 ticks), and then set `regenInterval` to `1~5`.

`<usesBeforeExhaustion>` - The number of times that regeneration will be attempted. Regeneration will only be attempted if the number of remaining uses is not equal to 0. Setting this value to -1 will give it infinite uses.

`<removeParentOnExhaustion>` - A boolean value. If true, the comp's parent Hediff will be removed from its pawn if the remaining number of uses is 0.

### 3.2.3. Adding Side-Effects
Here is an example of what a side-effect might look like when added to your HediffComp:
````xml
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

`<useInjurySeverityMult>` - A boolean value. If true, the applied Hediff's severity will be affected by the severity of the cured Hediff. If it is a normal Hediff, the severity will be multiplied directly. If it is an injury, the severity will be multiplied by the damage divided by the part's health. If it is a missing part, no multiplier is applied.

`<isGlobalHediff>` - A boolean value. If true, the effect will be applied to the whole body instead of the regenerated part.

## 3.3. Adjusting a Hediff's Severity Based on a Pawn's Apparel
_Author: dninemfive_

`HediffComp_SeverityFromApparel` will adjust its parent `Hediff`'s severity whenever the affected pawn wears or removes certain apparel items.

### 3.3.1. Getting it to work for your mod

Below is an exhaustive example of the `HediffComp`, with default values (unless stated otherwise):

```xml
<comps>
    <li Class="HediffCompProps_SeverityFromApparel">
        <wornSeverity>1.0</wornSeverity>  <!-- This value is undefined by default -->
        <unwornSeverity>0.0</unwornSeverity>
        <apparelDefs>
            <!-- This list is empty by default -->
            <li>Apparel_CowboyHat</li>
        </apparelDefs>
        <tickInterval>250</tickInterval>
    </li>
</comps>
```

### 3.3.2. Options

`wornSeverity` - Severity applied when an item from `apparelDefs` is actively equipped. If `null`, then the parent `Hediff`'s `initialSeverity` is used.

`unwornSeverity` - Severity applied when no items from `apparelDefs` are actively equipped.

`apparelDefs` - A list of `ThingDef`s, ideally apparel items. The parent `Hediff`'s severity will be set to `wornSeverity` if the affected pawn is wearing any of these.

`tickInterval` - The affected pawn's apparel will be checked at an interval of this many ticks.

## 3.4. Empty

## 3.5. Create a Hediff that Adjusts the Duration or Severity of a Newly Added Hediff
_Author: Turnovus_

`HediffComp_MultiplyOtherHediffDuration` and `HediffComp_MultiplyOtherHediffSeverity` can adjust the duration and severity of newly added `Hediff`s respectively. This can be useful for adding an implant that makes diseases shorter or adding a debuff that makes the pawn more susceptible to other debuffs.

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
  <li Class="CF.HediffCompProperties_MultiplyOtherHediff">
    <compClass>CF.HediffComp_MultiplyOtherHediffSeverity</compClass>
    <affectedHediffs>
      <!-- Remember that not all Hediffs use severity! -->
      <li>Hypothermia</li>
    </affectedHediffs>
    <multiplier>2.0</multiplier>
  </li>
</comps>
```

### 3.5.2. Options
Options for both `HediffComp_MultiplyOtherHediffDuration` and `HediffComp_MultiplyOtherHediffSeverity` can both be found in `HediffCompProperties_MultiplyOtherHediff`

`<affectedHediffs>` - A list of `HediffDef`s. If a sibling `Hediff` is added with one of these `Def`s, then it will have either its duration or severity multiplied by `multiplier`. Please note that if the added hediff's def is in `affectedHediffs`, but is not affected by severity or duration, then the comp will silently fail.

`<multiplier>` - The value that affected `Hediff`s will have their duration or severity multiplied by

## 3.6. Create a Hediff That Offsets Quality of Created Items
_Author: Turnovus_

`HediffComp_CraftedQualityOffset` allows `Hediff`s to randomly offset the quality of items created by the affected pawn. It also supports multiple stages, allowing for different degrees of quality offset depending on severity.

### 3.6.1. Getting it to work for your mod

Below is an exhaustive example of the comp in use:
```xml
<li Class="CF.HediffCompProperties_CraftedQualityOffset">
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

## 3.7. Adjust the Severity of a Hediff by the Pawn's Pain Level
_Author: Turnovus_

`HediffComp_SeverityFromPain` will automatically set the severity of its parent `Hediff` based on how close a pawn is to its natural pain shock threshold. This is very useful when creating a condition, such as an implant, which reacts to the pawn being wounded.

### 3.7.1. Getting it to work for your mod

Below is an exhaustive example of the `HediffComp`, with default values:

```xml
<comps>
    <li Class="CF.HediffCompProperties_SeverityFromPain">
        <usePainThreshold>true</usePainThreshold>
    </li>
</comps>
```

### 3.7.2. Options

`usePainThreshold` - If enabled, then the severity will account for the pawn's current pain shock threshold, which can be adjusted by things like traits, drugs, implants, and more. If disabled, then severity will only be based on the amount of pain that a pawn's health is causing, and nothing else.

## 3.8. Adjust the Severity of a Hediff by the Pawn's Skills
_Author: Turnovus_

`HediffComp_SeverityFromSkill` will adjust the severity of its parent `Hediff` based on the level of one or multiple skills of the affected pawn. The primary application of this is to create skill-based implants, which require "training" to use effectively.

### 3.8.1. Getting it to work for your mod

Below is an exhaustive example of the `HediffComp`, with default values (unless stated otherwise):

```xml
<comps>
    <li Class="CF.HediffCompProperties_SeverityFromSkill">
        <skills>
            <!-- This list is empty by default, but here are some skills as an example -->
            <li>Melee</li>
            <li>Shooting</li>
        </skills>
        <targetSeverity>1.0</targetSeverity>
        <minSkill>0</minSkill>
    </li>
</comps>
```

### 3.8.2. Options

`skills` - A list of `SkillDef`s that will be used to adjust the severity. The average level of these skills is taken, and progress to the next level is not counted.

`targetSeverity` - The intended maximum severity, reached when the pawn acquires level 20 in all relevant skills.

`minSkill` - If the average of relevant skills is below this value, then the parent `Hediff`'s severity will always be 0, regardless of the pawn's actual skill level.

# 4. DefModExtensions

## 4.1 Ignore Needs for Certain Races
_Author: PrincessOfEvil_

This lets you ignore certain needs for a pawn.

### 4.1.1. How to get it to work for your mod
1. Add a `DefModExtension` to your selected race. Add the following code:
````xml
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

Vanilla RimWorld has a trait called "Sickly", which causes the pawn with the trait to contract random diseases at random times. To facilitate this, the vanilla trait degree data have a field that allows modders to set the "mean time before" a random disease occurs. However, there is no system in vanilla to specify which diseases are applied, as they are always based on the pawn's current biome. Community Framework provides an alternative to this system in the form of a `DefModExtension` called `TraitRandomDiseasePool`, which allows for pools of disease-causing events to be defined, each with its own random selection weight.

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

`diseases` - A dictionary that represents the pool of diseases that can be caused. The keys should be `IncidentDef`s that use the `IncidentWorker_Disease` class, and the keys should be the rate at which they occur compared to other diseases in the pool.

## 4.3. Create Plants that Thrive in Poor Soil
_Author: dninemfive_

`UseNegativeFertility` is a `DefModExtension` that causes plants to "invert" the fertility of the ground they are growing in. This allows for the creation of plants that grow quickly in poor-quality soil, and slowly in high-quality soil.

The definition of "high-quality" soil is relative to the most fertile naturally-occurring soil currently loaded in-game. This means that, for a mostly-vanilla mod set, the vanilla "fertile soil" terrain will give the slowest growth speed. However, if a mod is enabled that adds a more fertile terrain, this will effectively cause faster growth in vanilla fertile soil.

### 4.3.1. How to get it to work for your mod

Below is an exhaustive example, with default values:
```xml
<modExtensions>
    <li Class="CF.UseNegativeFertility">
        <minFertility>0.05</minFertility>
        <maxFertility>1.40</maxFertility>
    </li>
</modExtensions>
```

### 4.3.2. Options

`minFertility` - The minimum of the inverted fertility. This is how quickly the plant grows in the highest-quality soil.

`maxFertility` - The maximum of the inverted fertility. This is how quickly the plant grows in the lowest-quality soil.

## 4.4. Create Stuff that Adds Comps to Things Made of It
_Author: dninemfive_

Whenever something is made out of stuff that uses `CompsToAddWhenStuff`, it will have extra `ThingComp`s added to it. This allows modders to create special materials with unique properties.

### 4.4.1. How to get it to work for your mod

Below is an exhaustive example, along with an example `ThingComp` to add:
```xml
<modExtensions>
    <li Class="CF.CompsToAddWhenStuff">
        <comps>
            <!-- This will create a "self-repairing" material that will heal whatever it's made into -->
            <li Class="CF.CompSelfRepair">
                <!-- Define the comp's properties here, just like normal. -->
                <tickInterval>6000</tickInterval>
            </li>
        </comps>
    </li>
</modExtensions>
```

### 4.4.2. Options

`comps` - A list of `CompProperty`s. These will be used to create `ThingComps`, which will be added to whatever this stuff is made into as soon as it's crafted, built, or otherwise spawned in.

## 4.5. Special Properties for Linkable Facilities
_Author: dninemfive, Turnovus_

`BuildingFacilityExtension` contains options that allow for further customization of buildings that are intended to link to other buildings.

### 4.5.1. Getting it to work for your mod

Below is an exhaustive example, with default values:
```xml
<modExtensions>
    <li Class="CF.BuildingFacilityExtension">
        <facilityRequiresFuel>false</facilityRequiresFuel>
    </li>
</modExtensions>
```

### 4.5.2. Options

`facilityRequiresFuel` - If this is enabled, and the parent building has a `CompRefuelable`, then the facility will not link to other buildings unless it is currently fueled.

## 4.6 Make any type of pawn craftable using "eggs"
_Author: ISOREX_

This allows you to make any kind of pawn craftable. This means that you can have a new recipe that when completed spawns a new pawn. Works for both humans and animals. 

### 4.6.1 How to get it to work for your mod
`CompProperties_Hatcher` has been patched to allow any type of pawn to be crafted and spawned through this system.
To get it to work, follow these steps:
1. Create a new item, and add the following comp to it. This is the vanilla comp for eggs.
````xml
<comps>
   <li Class="CompProperties_Hatcher">
      <hatcherDaystoHatch>0.5</hatcherDaystoHatch>
      <hatcherPawn>StrangerInBlack</hatcherPawn>
   </li>
</comps>
````

2. Next, you will need to add the following def extension to your item. This will tell the hatched pawn to be born into the player's faction.
```xml
<modExtensions>
    <li Class="CF.HatcherExtension">
        <hatcheeForcePlayerFaction>true</hatcheeForcePlayerFaction>
    </li>
</modExtensions>
```

3. Create a recipe for the item at the table where you want your pawn to be crafted.

### 4.6.2. Options
* `RimWorld.CompProperties_Hatcher`
    1. `<hatcherDaystoHatch>` is how long it takes for your item to transform into a pawn. Set it to 0.0001 to be instant.

    2. `<hatcherPawn>` this is the PawnKindDef that will be spawned. Input its defName here. 

* `CF.HatcherExtension`
    1. `<hatcheeForcePlayerFaction>` determines if the hatched pawn will be born into the player's faction.

# 5. PlaceWorkers

`PlaceWorker`s allow developers to place restrictions on where their buildings can or cannot be placed. All `PlaceWorker`s are added to a building's `ThingDef` like so:
```xml
<ThingDef>
    <!-- This lets the game know that we're defining a building, not some other kind of thing -->
    <!-- It's usually better just to inherit your ThingDef from the abstract BuildingBase -->
    <category>Building</category>
    <thingClass>Building</thingClass>
    <!-- ... -->
    <placeWorkers>
        <!-- Copied from vanilla's long-range mineral scanner -->
        <li>PlaceWorker_NotUnderRoof</li>
        <li>PlaceWorker_PreventInteractionSpotOverlap</li>
        <!-- Remember the namespace when using modded PlaceWorkers! For example... -->
        <li>CF.PlaceWorker_Example</li>
    </placeWorkers>
</ThingDef>
```

`PlaceWorker`s do not allow any parameters for customization. They behave the same for each building they're used on unless features are added externally through things like `DefModExtension`s.

`PlaceWorker`s are not enforced _after_ the building is finished, only when it is placed. If you want to make sure that a building _stays_ in a valid position long after it is built, then see also: [`CompValidator`](https://github.com/ISOR3X/communityframework/wiki/Basic-Features-(XML)#24-make-buildings-that-uninstall-or-destroy-themselves-if-their-location-becomes-invalid)

### 5.1. Require Buildings to be Built Against or Inside of a Wall
_Author: cuproPanda_

`PlaceWorker_AgainstWall` will check that there is a wall behind the building being placed. It bases this on the building's rotation, so if a building is facing south (down), then it will check for a wall to the north (up).

`PlaceWorker_OnWall` will only allow buildings to be placed within the same tile as a wall. It allows multiple of the same building to be placed on the same tile, as long as they are facing different directions. This `PlaceWorker` is most useful for wall-mounted objects like light fixtures or posters.

Buildings will be considered walls if they are impassable, can hold up a roof, and can block light. Walls are walls, fences and columns are not. It is also required that the wall is owned by the player's faction.

### 5.2. Require Buildings to be Built Under a Roof
_Author: cuproPanda_

`PlaceWorker_Roofed` will check that the building is placed under any form of roof. If not, the building will not be allowed to be placed.

`PlaceWorker_RoofHanger` is meant to emulate something hanging from the roof, like a chandelier. It needs to be placed under a roof. It can be placed over certain other buildings, as long as they are not too tall. A building will be considered too tall if it blocks wind, or can hold up a roof.

# 6. RecipeWorkers

`RecipeWorker`s allow for more control over what happens when a recipe is performed, specifically crafting and medical recipes. Different `RecipeWorker`s are used by setting the value of `RecipeDef.workerClass` directly. Once the `workerClass` is set, further parameters can be added to the `RecipeDef` directly. For example:

```xml
<RecipeDef>
    <workerClass>CF.Recipe_Example</workerClass>
    <!-- Parameters of CF.Recipe_Example are added to the RecipeDef directly -->
    <exampleField>some value</exampleField>
</RecipeDef>
```

## 6.1. Medical Recipes

### 6.1.1. Create Surgeries that Replace One Bionic with Another
_Author: Turnovus_

`Recipe_InstallOrReplaceImplant` allows for surgical recipes that, upon completion, will add one health condition (like an implant or bionic) and remove another, if present. It is designed for implants that are designed to replace one another, without requiring the one to be removed before installing the other. It is limited in that only one `HediffDef` can be targeted for removal.

#### 6.1.1.1. Options

`Recipe_InstallOrReplaceImplant` is based on vanilla's `Recipe_InstallImplant`. It shares all of the same parameters, with one addition:
* `removesHediff` - Health conditions with this `HediffDef` will be removed upon recipe completion. If `HediffDef.spawnThingOnRemoved` is set for the removed condition, then the specified thing will be spawned.

## 6.2. Crafting Recipes
There's nothing here yet. Maybe you could [add your own?](https://github.com/ISOR3X/communityframework/wiki/Adding-your-code)

# 7. Apparel Classes
## 7.1. Ranged Shield Belts
_Author: dninemfive_

The Community Framework adds a new apparel class, `CF.RangedShieldBelt`. This class functions like a regular shield belt, except that it allows the pawn to use ranged weapons while wearing it.

Apart from this important distinction, it is functionally identical to the regular shield belt.
### 7.1.1. Getting it to work for your mod
Setting up a ranged shield belt is no different to setting up a regular shield belt, except for the `thingClass`.

Here are the relevant fields to consider when setting up a ranged shield belt:
```xml
<!-- Inherited from ApparelBase, since this is an apparel item -->
<ThingDef ParentName="ApparelBase">
    <thingClass>CF.RangedShieldBelt</thingClass>
    <!-- All of these stats affect the behavior of shield belts -->
    <!-- Values copied from vanilla shield belt -->
    <statBases>
        <EnergyShieldRechargeRate>0.13</EnergyShieldRechargeRate>
        <EnergyShieldEnergyMax>1.1</EnergyShieldEnergyMax>
    </statBases>
</ThingDef>
```