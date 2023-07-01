# AddHediff.cs
Patch Key: `ApplyOnHediffAddedPatch`
Target Class: `Pawn_HealthTracker`
## Patched Methods
### `AddHediff`
* Prefix - Checks for health conditions already applied to the pawn, finds any with a comp that extends `IHediffComp_OnHediffAdded`, then calls their `OnHediffAdded` method.

# BatteryChargePatch.cs

Patch Key: `ApplyBatteryPatches`
Target Class: `CompPowerBattery`

## Patched Methods

### `AmountCanAccept`

* Postfix - Checks the battery's `ThingDef` for any extension that derives `AmountCanAccept`, then adjusts the return value of the method accordingly.

### `CompTick`

* Transpiler - Injects a condition into `CompPowerBattery.CompTick` that checks if the parent's `Verse.ThingDef` contains a `BatteryExtension`, then checks if `BatteryExtension.neverDischarge` is `true`. If the battery has been configured never to discharge, then it will skip over the instructions for self-discharge.

### `CompInspectStringExtra`

* Transpiler - Injects a condition into `CompPowerBattery.CompInspectStringExtra` that checks if the parent's `ThingDef` contains a `BatteryExtension`, then checks if `BatteryExtension.neverDischarge` is `true`. If the battery has been configured never to discharge, then it will skip over the instructions to include the string "Self-discharging: 5W".

# Capacity.cs

Patch Key: `ApplyCapactiyPatch`
Target Class: `MassUtility`

## Patched Methods

### `Capacity`

* Postfix - Checks pawns for the `CF_CaravanCapacity` stat, gets the total of that stat across the caravan, then adds it to the caravan's mass capacity with a detailed report. This patch used to add the pawn's carrying capacity to the maximum mass, but the former method was created as a less-invasive solution.

# CompAffectedByFacilities.cs
Patch Key: `ApplyCompAffectedByFacilitiesPatch`
Target Class: `CompAffectedByFacilities`
## Patched Methods
### `Notify_LinkRemoved`
* Postfix - The building with the `CompAffectedByFacilities` loses any recipes that were added by the removed link via `CompUnlocksRecipe`.
### `Notify_NewLink`
* Postfix - The building with the `CompAffectedByFacilites` gains any recipes that the new link provieds via `CompUnlocksRecipe`.

# CompFromStuffPatch.cs
Patch Key: `ApplyCompFromStuffPatch`
Target Class: `ThingMaker`
## Patched Methods
### `MakeThing`
* Postfix - Checks if the `Thing` being made consists of a stuff with the `CompsToAddWhenStuff` extension. If so, it will apply the defined `ThingComp`s to it.

# CostToMoveIntoCell.cs
Patch Key: `ApplyIgnorePathCostPatch`
Target Class: `Pawn_PathFollower`
## Patched Methods
### `CostToMoveIntoCell`
* Postfix - Checks if the `Pawn` has any health condition with `HediffComp_IgnorePathCost`. If so, it sets the method's return value to the pawn's base movement speed, nullifying any speed penalties otherwise imposed by the method.

# FacilityRequireFuelPatch.cs
Patch Key: `ApplyFacilityRequireFuelPatch`
Target Class: `CompFacility`
## Patched Methods
### `CanBeActive`
* Postfix - Checks the facility for `BuildingFacilityExtension`. If `facilityRequiresFuel` is true, the facility also has a `CompRefuelable`, and the facility is out of fuel, then the method's return value will be set to false.

# GenerateQualityCreatedByPawn.cs
Patch Key: `ApplyQualityUtilityPatch`
Target Class: `QualityUtility`
## Patched Methods
### `GenerateQualityCraftedByPawn`
* PostFix - Checks the pawn for any health conditions with `HediffComp_CraftedQualityOffset`, and applies the offset to crafted quality accordingly.

# Hatch.cs
Patch Key: `ApplyHatchPatch`
Target Class: `CompHatcher`
## Patched Methods
### `Hatch`
* Prefix - If the pawn being hatched has no mother, then its faction is set to that which owns the "egg".

# HealthTick.cs
Patch Key: `ApplyHealthTickPatch`
Target Class: `Pawn_HealthTracker`
## Patched Methods
### `HealthTick`
* Postfix - Checks if the pawn has any trait with `Trait_RandomDiseasePools`, and checks if it should cause a disease.

# MissingPartPatches.cs
Patch Key: `ApplyMissingPartPatches`
Target Class: `Hediff_MissingPart`
## Patched Methods
### `ShouldRemove`
* Postfix - Forces the condition to be removed if it has `Comp_ShouldRemove`, since missing parts never remove themselves otherwise.
### `LabelBase`
* Prefix - Prevents the condition from generating a new label for itself if it has `Comp_ShouldRemove`. This allows us to do weird things like setting the condition's part to `null`, as long as it's going to be removed next tick.

# NegativeFertilityPatch.cs
Patch Key: `ApplyNegativeFertilityPatch`
Target Class: `Plant`
## Patched Methods
### `GrowthRateFactor_Fertility`
* Postfix - Inverts the effect of fertility on the plant if it has the extension `UseNegativeFertility`

# OutputWorkerPatch.cs

Patch Key: `ApplyOutputWorkerPatch`
Target Class: `GenRecipe`

## Patched Methods

### `MakeRecipeProducts`

* Prefix - Checks the `RecipeDef` for any `OutputWorker`, then runs `OutputWorker.PreCraft` for that recipe.
* Postfix - Checks the `RecipeDef` for any `OutputWorker`, then runs `OutputWorker.PostCraft` for that recipe. Also finalizes and adds any additional recipe products from the `OutputWorker`.

# ShouldHaveNeed.cs

Patch Key: `ApplyShouldHaveNeedPatch`
Target Class: `Pawn_NeedsTracker`

## Patched Methods

### `ShouldHaveNeed`

* Postfix - Forces the method to return false if the need is disabled for the pawn by the `IgnoreNeed` extension.

# Thing_PostMakePatches.cs

Patch Key: `PostMakePatch`
Target Class: `Thing`

## Patched Methods

### `PostMake`

* Postfix - Checks the `ThingDef` of the `Thing` just made, runs `IExtensionPostMake.PostMake` if it exists.

### `PostPostMake`

* Postfix - Checks the `ThingDef` of the `Thing` just made, runs `IExtensionPostMake.PostPostMake` if it exists.

# VerifyCanPlaceBlueprintOverPatch.cs

Patch Key: `ApplyCanPlaceBlueprintOverPatch`
Target Class: `GenConstruct`

## Patched Methods

### `CanPlaceBlueprintOver`

* Postfix - After all of the vanilla checks have passed successfully, this postfix checks that any additional conditions added by the framework have also been met.