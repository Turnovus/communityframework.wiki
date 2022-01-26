# 1. HediffComps

## 1.1. Safely Remove Hediffs During HealthTick
_Author: Turnovus_

Generally, having hediffs that cure other hediffs can be a bit of a mixed bag. You can't call the `RemoveHediff` function on a Pawn that is having its hediffs checked, because that would result in an error caused by a collection being modified while it is being enumerated. In many cases, it would be possible to simply set the severity of the cured hediff to 0. However, not all hediffs are created equally, and some of them do not factor in severity when determining if they should be removed when it is safe to do so. This is where `HediffComp_ShouldRemove` comes in.

### 1.1.1. How to get it to work for your mod
Simply add a new instance of `HediffComp_ShouldRemove` to the hediff's comp list. Like so:
```cs
if (hediff is HediffWithComps withComps)
{
  withComps.comps.Add(new HediffComp_ShouldRemove());
}
```

### 1.1.2. Limitations
First of all, being a comp, this solution will only work on hediffs derived from `HediffWithComps`.

Second, some hediff classes specifically override the `ShouldRemove` method, which is responsible for checking if a hediff should be removed for any number of reasons. To be exact, classes like those used for missing or added parts will never specify that they should be removed, even if their comps say otherwise. The class for missing parts (`Hediff_MissingPart`) has been specifically patched by Community Framework to support `HediffComp_ShouldRemove`. However, any other hediff classes that exhibit this behavior must still be patched.