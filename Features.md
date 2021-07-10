Below is a list of features that the community framework currently has. 

# 1. Make any type of pawn craftable
_Author: ISOREX_

This allows you to make any kind of pawn craftable. This means that you can have a new recipe which when completed spawns a new pawn. Works for both humans and animals. 

## 1.1. How to get it to work for your mod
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

## 1.2. Options
1. `<hatcherDaystoHatch>` is how long it takes for your item to transform into a pawn. Set it to 0.0001 to be instant.

2. `<hatcherPawn>` this is the PawnKindDef that will be spawned. Input its defName here. 

# 2. Linkable facilities unlock new recipes for a workbench
_Author: ISOREX_

This allows you to add recipes to a workbench which are unlocked when a set facility is connected. The recipes are also removed when the facility is.

## 2.1. How to get it to work for your mod
1. Add the following comp to the workbench. The workbench also requires the `CompProperties_AffectedByFacilities` comp.
````
<li Class="CF.CompProperties_UnlocksRecipe">
   <li>
      <targetFacility>TestCabinet</targetFacility>
      <minQuality>Good</minQuality>
   </li>
   <li>
      <targetFacility>ToolCabinet</targetFacility>
   </li>
   <recipes>
      <li>ExtractMetalFromSlag</li>
   </recipes>
</li>
````

## 2.2. Options
1. `<targetFacility>` is the defName of the facility that is required to be linked in order for the recipes to be added.
2. `<minQuality>` is the minimum quality the facility requires in order for the recipes to be added.
3. `<recipes>` this is a list of RecipeDefs that are added when the facility is linked. 

# 3. Remote trigger for explosives
_Authors: Dninemfive, Taranchuk, ChickenPlucker_

This adds a button to explosives that allows you to manually trigger them. 

## 3.1. How to get it to work for your mod
1. Add the following comp to your explosive. Make sure it also has the `CompProperties_Explosive` comp.
````
<li Class="CF.CompProperties_RemoteTrigger">
   <texPath>UI/Commands/trigger</texPath>		
</li>
````

## 3.2. Options
1. `<texPath>` the texture path to the icon that the gizmo will show.

# 4. Ignore need for PawnKinds
_Author: PrincessOfEvil

This lets you ignore certain needs for a pawn.

## 4.1. How to get it to work for your mod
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

## 4.2. Options
1. `<needs>` this is a list of NeedDefs to ignore.

# 5. Ignore path cost
_Author: PrincessOfEvil

This lets pawns ignore the move speed of a tile when they have this hediff.

## 5.1. How to get it to work for your mod
1. Add the following comp to your HediffDef:
````
<li>
   <compClass>CF.HediffComp_IgnoresPathCost</compClass>
</li>
````