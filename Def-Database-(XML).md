The Community Framework contains a few defs, which contain their own pre-made functionality. They are designed to be re-used by your mods, since they don't do anything on their own.

Note that this guide skips around quite a bit in its numbering. This is because the order in which these defs are presented has been planned in advance, but most of the sections don't contain any defs yet. This way, we can document new defs without needing to re-number old ones, since doing so would break permanent links.

# 1. StatsDefs
Below is a list of `StatDef`s added by the Framework, sorted by category, and with a description of what they do.

[//]: <> (Most of these sections are commented out so that we have an outline of what a filled-up stats section would look like.)
[//]: <> (This way, we know how to number subsections without needing to renumber them in the future.)

[//]: <> (1.1. Basic Stats)
[//]: <> (Vanilla is really inconsistent about how it sorts these, so here's how we'll do it)
[//]: <> (1.1.1. Basic General Stats - stats that most things are affected by)
[//]: <> (1.1.2. Basic Special Stats - stats that only specific things are affected by)

## 1.2. Pawn Stats
### 1.2.1. Pawn General Stats

These stats adjust general values that aren't niche enough to fit into the other categories.

* `CF_CaravanCapacity` - Additional caravan capacity. Consists of a mass in kilograms. When the pawn with this stat is part of a caravan, it will increase he maximum mass that its caravan can carry by this amount.
    * See Also: 1.4.2. Apparel Stats - `CF_CaravanCapacityOffset`

[//]: <> (1.2.2. Pawn Combat Stats)
[//]: <> (1.2.3. Pawn Social Stats)
[//]: <> (1.2.4. Pawn Ability Stats)
### 1.2.5. Pawn Mood Stats

These stats adjust values that affect or are affected by mood.

* `CF_RandomBreakFrequency` - How frequently someone will suffer a mental break while their mood is below their mental break threshold. This does not affect mental breaks from other sources.
    * Note: Setting this stat to 0 will disable mood-based breaks entirely. However, this fact is currently not reflected by any other game systems, which means that pawns with low mood will still be flagged as a "break risk."
    * Added in v1.7.1

* `CF_RandomInspirationFrequency`- How frequently someone will experience an inspiration due to high mood.
    * Added in v1.7.1

[//]: <> (1.3. Work Stats)
[//]: <> (1.3.1. General Work Stats)
[//]: <> (1.3.2. Medical Work Stats)
[//]: <> (1.3.3. Recipe Work Stats)
## 1.4. Item Stats
[//]: <> (1.4.1. Stuff Stats)
### 1.4.2. Apparel Stats

These stats are meant to be applied to items worn by pawns. Not to be confused with those that apply to weapons.

* `CF_CaravanCapacityOffset` - An offset to how much maximum mass the wearer contributes to its caravan. Consists of a mass in kilograms.
    * See also: 1.2.1. Pawn General Stats - `CF_CaravanCapacity`

[//]: <> (1.4.3. Melee Weapon Stats)
[//]: <> (1.4.4. Ranged Weapon Stats)
[//]: <> (1.5. Building Stats - Not sure yet what sub-sections this category will have)