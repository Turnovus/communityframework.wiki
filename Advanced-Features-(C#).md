# 1. Static Utilities

[//]: <> (Example layout for class documentation:)
[//]: <> (Class Name)
[//]: <> (1. Fields)
[//]: <> (2. Properties)
[//]: <> (3. Enums)
[//]: <> (4. Methods)
[//]: <> (5. Sub-Classes)

## 1.1. Community Building Utility
`CommunityBuildingUtility` is a static helper class, which contains helpful methods that apply to buildings.

### 1.1.1. Static Fields:
* `readonly minifySound` - Contains the vanilla `SoundDef` that plays whenever a building is uninstalled by a pawn in-game.

### 1.1.4. Static Methods:
* `(extension) void MinifyOrDestroy` - Minifies `thing` on the spot if its `ThingDef` says that it can be minified, and destroys it if not.
    * `this Thing thing` - What to minify/destroy.
    * `DestroyMode destroyMode` - The `DestroyMode` to use when destroying, if `thing` cannot be minified. It defaults to `DestroyMode.KillFinalize`.
* `(extension) bool IsWall` - Checks that the target `Building` is a wall. A building will be considered a wall if it is impassible, blocks light, and can hold up a roof.
    * `this Building building` - The building to check.
* `(extension) bool ConflictingThing` - Given a `BuldableDef`, returns whether an identical `Thing` exists in the target cell, namely that its `Def` matches and it's facing in the same direction.
    * `this IntVec3 cell` - The cell being checked for conflicts.
    * `BuildableDef buildableDef` - The definition that is being checked for.
    * `Rot4 rot` - The rotation that existing buildings would need to be considered conflicting.
    * `Map map` - The map to check for conflicting buildings.
* `BuildableDef GetFullyConstructedDefOf` - If the given `BuildableDef` defines an incomplete building (a blueprint or building frame), then this method will give the `BuildableDef` of the finished building. If the building is already fully constructed, then the method will return the same reference as the `building` parameter.
    * `BuildableDef building` - The `BuildableDef` to be evaluated.
    * `out EBuildableDefStage stage` - The construction stage that this `BuildableDef` defines.

### 1.2.3. Enums

* `EBuildableDefStage` - An enumerator that contains all of the stages of building construction, including finished and unfinished stages.
    * `Blueprint` - The building has been planned out by the player, but construction has not yet begun, and no resources have been delivered.
    * `Frame` - Colonists have begun working on this building. This represents any time between the first resource being delivered, and all of the required work being completed.
    * `Building` - The building is fully completed. It requires no additional resources or work, and is behaving exactly as is defined in its `ThingDef`.

## 1.2. Community Health Utility
`CommunityHealthUtility` contains methods for reading and changing the health state of pawns.

### 1.2.3. Enums
* `InjuryRegenListMode` - Used by certain methods in `CommunityHealthUtility` to decide whether injuries should be automatically blacklisted, whitelisted, or ignored when creating a list of  health conditions. This is important, since we don't know all of the injuries that could possibly exist at runtime.
    * `None` - Injuries are treated normally, and will be checked against a black/whitelist just like any other condition.
    * `Blacklist` - Injuries should never be accepted, unless explicitly whitelisted.
    * `Whitelist` - Injuries should always be accepted, unless explicitly blacklisted.

### 1.2.4. Static Methods
* `void TryHealPermentWoundFor` - Tries to cure a random chronic/permanent hediff on the target pawn, then applies any side effects provided
    * `Pawn pawn` - The pawn that will have hediffs added and removed.
    * `Hediff cause` - The `Hediff` that triggered the regeneration, if any. Used to message the player, and to prevent self-curing conditions.
    * `List<HediffDef> blacklist` - A list of conditions that should never be cured.
    * `List<HediffDef> whitelist` - A list of conditions that should be exclusively cured. If this parameter is non-null, then conditions will only be cured if they are in this list.
    * `List<RegenSideEffect> sideEffects` - A list of `CommunityHealthUtility.RegenSideEffect`s, determines the behavior of randomly-applied side effects.
    * `bool canHealDestroyed` - Whether or not the method will try to fully restore body parts that were removed or destroyed.
    * `InjuryRegenListMode injuryMode` - Determines whether conditions that extend `Hediff_Injury` should automatically be treated as whitelisted or blacklisted, or if they should be considered normally.
* `IEnumerable<Hediff> GetCurableHediffs` - Returns a list of health conditions affecting a given pawn that meet certain criteria.
    * `Pawn pawn` - The pawn being checked.
    * `List<HediffDef> blacklist` - A list of conditions not to include.
    * `List<HediffDef> whitelist` - A list of conditions to include exclusively. If a whitelist is defined, then only conditions that match the list will be returned.
    * `canHealDestroyed` - Whether or not conditions like 'removed', 'destroyed', 'cut off', etc. can be included.
    * `InjuryRegenListMode injuryMode` - Determines whether conditions that extend `Hediff_Injury` should automatically be treated as whitelisted or blacklisted, or if they should be considered normally.
* `IEnumerable<Hediff> GetCurablePermanentHediffs` - A varient of `GetCurableHediffs`, except that it only allows conditions that the game considers permanent, or that are marked as being chronic.
    * `Pawn pawn` - The pawn being checked.
    * `List<HediffDef> blacklist` - A list of conditions not to include.
    * `List<HediffDef> whitelist` - A list of conditions to include exclusively. If a whitelist is defined, then only conditions that match the list will be returned.
    * `canHealDestroyed` - Whether or not conditions like 'removed', 'destroyed', 'cut off', etc. can be included.
    * `InjuryRegenListMode injuryMode` - Determines whether conditions that extend `Hediff_Injury` should automatically be treated as whitelisted or blacklisted, or if they should be considered normally.
* `bool HediffIsInjury` - Returns true if the given hediff is an injury, which means that it derives either `Hediff_Injury` or `Hediff_MissingPart`
    * `Hediff hediff` - The health condition to check.
    * `bool careIfAddedAncestor` - If true, the condition will not be considered an injury if its applied part is descended from an artificial part, like a bionic limb. 
* `bool IsHediffAllowed` - Determines whether or not a `Hediff` fits into a given set of criteria.
    * `Hediff hediff` - The health condition to check.
    * `List<HediffDef> whitelist` - A list of conditions to accept exclusively. If a whitelist is defined, then only conditions that match the list will be accepted.
    * `List<HediffDef> blacklist` - A list of conditions not to accept.
    * `InjuryRegenListMode injuryMode` - Determines whether conditions that extend `Hediff_Injury` should automatically be treated as whitelisted or blacklisted, or if they should be considered normally.
* `float CalculateIntendedPain` - Calculates the amount of pain that a pawn's health conditions are causing it, with or without the effects of multipliers.
    * `Pawn pawn` - The pawn to check the pain of.
    *  `bool usePainFactor` - If true, the resulting pain level will account for multipliers from things like drugs.
    *  `bool careIfMech` - If this value is true, and the given Pawn is not made of flesh (for example, if it is a mechanoid), then this method will always return 0 because robots have no feelings.

### 1.2.5. Sub-Classes
* `RegenSideEffect` - Used by `TryHealPermanentWoundFor`, this represents a possible side effect that may be applied following regeneration.
    * `HediffDef hediffDef` - The definition for this side effect.
    * `float percentChance` - The chance that this condition will be applied upon successful regeneration. It is independent of other side-effects that could be applied at the same time.
    * `FloatRange severity` - A range that the side effect's inital severity will randomly start out in.
    * `bool useInjurySeverityMult` - If true, the side effect will be multiplied by the severity of the cured condition, or by the damage repaired if the condition was an injury.
    * `bool isGlobalHediff` - If true, the side effect will be applied to the whole body. If false, it will be applied to the part that was affected by the cured condition.

## 1.3. Community Quality Utility
The `CommunityQualityUtility` is useful for modifying the `CompQuality` of items that have it.

### 1.3.1. Static Fields
* `FieldInfo QualityInt` - Field info for the private quality field of `CompQuality`. This is essential for changing the field externally.

### 1.3.4. Static Methods
* `(extension) void SetQualitySilent` - Changes the quality of a `CompQuality` to a specific level without re-initializing and regenerating any sibling `CompArt` that may exist.
    * `this CompQuality comp` - The comp to have its quality changed.
    * `QualityCategory quality` - The quality level that the comp will be set to.

# 2. Base Classes and Interfaces

[//]: <> (2.1. Things)
[//]: <> (2.2. Hediffs)
[//]: <> (2.3. Equipment)
[//]: <> (2.5. Buildings)
[//]: <> (2.6. ThingComps)
## 2.7. HediffComps
### 2.7.1. Make Hediffs React to Other Hediffs Being Added
_Author: Turnovus_

`HediffComp_OnHediffAdded` is a base `HediffComp` that can be used to create other `HediffComp`s that execute code whenever a sibling `Hediff` is added.

#### 2.7.1.1. How to get it to work for your mod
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

#### 2.7.1.2. Notes
The `hediff` parameter is passed as a reference, meaning you will need to use the `ref` keyword when overriding the method. This also means you can modify the `Hediff` that was just added; for example, you could create a `Hediff` that offsets the severity of other `Hediff`s. See [Basic Features, section 3.5.](https://github.com/ISOR3X/communityframework/wiki/Basic-Features-(XML)#35-create-a-hediff-that-adjusts-the-duration-or-severity-of-a-newly-added-hediff) for an example.

## 2.8. DefModExtensions

### 2.8.1. Make objects that block the placement of certain buildings
_Author: Turnovus_

`DefModExtension_CanBlockPlacement` is a base class for a `DefModExtension`. Whenever the player is placing a blueprint, the game will go through each `Thing` that the blueprint is being placed over, will check if the `Thing` is using any `DefModExtension_CanBlockPlacement`, then will prevent the player from placing the blueprint if `DefModExtension_CanBlockPlacement.BlocksPlacementOf` returns `true`.

It is important to note that this only affects the placement of new blueprints. The building that uses `BlocksPlacementOf` should also have some form of `PlaceWorker` that prevents it from being placed in an invalid position initially.

#### 2.8.1.1. Getting it to work for your mod

In order to to block a given building, override `DefModExtension_CanBlockPlacement.BlocksPlacementOf` to return false when passed that building. Here is an example from the Framework: This method will block buildings that are marked as impassable.
```cs
public override bool BlocksPlacementOf(BuildableDef otherThing, CommunityBuildingUtility.EBuildableDefStage _)
{
    return otherThing.passability == Traversability.Impassable;
}
```

### 2.8.2. Run custom methods after a thing is created
_Author: Turnovus_

`IExtensionPostMake` is an interface meant to be extended by `DefModExtension`s. Whenever a `Thing` is created, the Framework will check its `ThingDef` for any `DefModExtension` that implements `IExtensionPostMake`, and will run its methods at the intended points in time.

#### 2.8.2.1. Getting it to work for your mod

Here is an abridged example from the Framework. This extension makes it so that if any battery with the extension is created, then it will start fully charged:
```cs
public class BatteryExtension : DefModExtension, IExtensionPostMake
{
    public bool startCharged = false;
    
    // Since this is an interface, it is required to implement all methods, even if you do not use them.
    public void PostMake(Thing thing) { }
    
    // PostPostMake comes after PostMake.
    public void PostPostMake(Thing thing)
    {
        if (!startCharged)
            return;

        CompPowerBattery battery = thing.TryGetComp<CompPowerBattery>();
        if (battery == null)
            return;

        battery.SetStoredEnergyPct(1f);
    }
}
```

# 3. Comps

## 3.2. HediffComps

### 3.2.1. Safely Remove Hediffs During HealthTick
_Author: Turnovus_

Generally, having hediffs that cure other hediffs can be a bit of a mixed bag. You can't call the `RemoveHediff` function on a Pawn that is having its hediffs checked, because that would result in an error caused by a collection being modified while it is being enumerated. In many cases, it would be possible to simply set the severity of the cured hediff to 0. However, not all hediffs are created equally, and some of them do not factor in severity when determining if they should be removed when it is safe to do so. This is where `HediffComp_ShouldRemove` comes in.

#### 3.2.1.1. How to get it to work for your mod

Simply add a new instance of `HediffComp_ShouldRemove` to the hediff's comp list. Like so:
```cs
if (hediff is HediffWithComps withComps)
{
  withComps.comps.Add(new HediffComp_ShouldRemove());
}
```

#### 3.2.1.2. Limitations

First of all, being a comp, this solution will only work on hediffs derived from `HediffWithComps`.

Second, some hediff classes specifically override the `ShouldRemove` method, which is responsible for checking if a hediff should be removed for any number of reasons. To be exact, classes like those used for missing or added parts will never specify that they should be removed, even if their comps say otherwise. The class for missing parts (`Hediff_MissingPart`) has been specifically patched by Community Framework to support `HediffComp_ShouldRemove`. However, any other hediff classes that exhibit this behavior must still be patched.

# 4. Custom Worker Classes
## 4.1. Output Workers

Output Workers are a unique feature of the Community Framework that allow for additional methods to be run on the inputs and outputs of a crafting recipe, before or after the recipe is complete.

### 4.1.1. How to get it to work for your mod

In your project's C# solution, you will need to start by creating a class that extends `OutputWorker`. The most basic implementation of this class is as follows:
```cs
using System.Collections.Generic;
using Verse;
using RimWorld;
using CF;

namespace MyMod
{
    public class MyOutputWorker : OutputWorker
    {
        public override IEnumerable<Thing> PostCraft(IEnumerable<Thing> products, RecipeDef recipeDef, Pawn worker, IEnumerable<Thing> ingredients, IBillGiver billGiver, Precept_ThingStyle precept = null, ThingStyleDef style = null, int? overrideGraphicIndex = null)
        {
            return null; // Typically, you would be returning a collection of Things to add to the recipe's output.
        }

        public override void PreCraft(RecipeDef recipeDef, Pawn worker, IEnumerable<Thing> ingredients, IBillGiver billGiver, Precept_ThingStyle precept = null, ThingStyleDef style = null, int? overrideGraphicIndex = null)
        {
        }
    }
}
```

Next, you will need to add your custom Output Worker to the affected Recipe Defs using the following `DefModExtension`:
```xml
<Defs>
  <RecipeDef>
    <!-- [...] -->
    <modExtensions>
      <li Class="CF.UseOutputWorkers">
        <outputWorkers>
          <li>MyMod.MyOutputWorker</li>
        </outputWorkers>
      </li>
    </modExtensions>
 </RecipeDef>
</Defs>
```

You can also patch your Output Workers onto existing recipes. However, you should do so defensively, in case another mod is also adding its Output Workers to the same recipe. Like so:
```xml
<Patch>
  <Operation Class="PatchOperationSequence">
    <operations>
      <!-- Step one: Add the extension without any workers, if it does not yet exist -->
      <li Class="PatchOperationConditional">
        <xpath>Defs/RecipeDef[defName="TargetRecipe"]/modExtensions/li[@Class="CF.UseOutputWorkers"]</xpath>
        <nomatch Class="PatchOperationAddModExtension">
          <xpath>Defs/RecipeDef[defName="TargetRecipe"]</xpath>
          <value>
            <li Class="CF.UseOutputWorkers">
              <outputWorkers/>
            </li>
          </value>
        </nomatch>
      </li>
      <!-- Step two: Add our output worker to the recipe -->
      <li Class="PatchOperationAdd">
        <xpath>Defs/RecipeDef[defName="TargetRecipe"]/modExtensions/li[@Class="CF.UseOutputWorkers"]/outputWorkers</xpath>
        <value><li>MyMod.MyOutputWorker</li></value>
      </li>
    </operations>
  </Operation>
</Patch>
```

### 4.1.2. Options
Both the pre- and post-craft methods have a number of parameters containing information about the recipe, it ingredients, and its products. Most, but not all, of these parameters are shared between the two methods. Their purpose is as follows:
* `IEnumerable<Thing> products` - Only available in `PostCraft`. This contains the original products of the recipe. The contents of this collection have already been initialized, meaning that things like quality, art, and style have already been taken care of.
* `RecipeDef recipeDef` - the `RecipeDef` of the recipe that was completed.
* `Pawn worker` - The `Pawn` that completed the bill for this recipe.
* `IEnumerable<Thing> ingredients` - A collection of references to the `Thing`s consumed by this recipe.
* `IBillGiver billGiver` - The `Thing` that gave the bill for this recipe. For crafting recipes, this is usually a `Building` like a workbench. For surgical recipes, this is the `Pawn` receiving the surgery.
* `Precept_ThingStyle precept` - The style precept of the worker. For the `PreCraft` method, this value is passed by reference, and can be modified before crafting actually takes place.
* `ThingStyleDef style` - The style to be applied, independent of ideoligious precepts. For the `PreCraft` method, this value is passed by reference, and can be modified before crafting actually takes place.
* `int? overrideGraphicIndex` - Index of the desired graphic override. For the `PreCraft` method, this value is passed by reference, and can be modified before crafting actually takes place.

In addition to these parameters, the `PostCraft` method also allows you to return a collection of `Thing`s to add to the  recipe's output. The contents of this list will be initialized for you, which takes care of quality, art, and style where applicable, as well as minify any buildings crafted where possible/necessary.
