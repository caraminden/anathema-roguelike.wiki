# Tar Bomb #

## Description ##

You throw a [Bomb](bombs) that explodes into a large glob of [Tar](../../../environment/tar).

## Action Properties ##

Action Type | [Range](../../../mechanics/actions/range) | [Conditions](../../../mechanics/actions/conditions) | [Action Speed](../../../mechanics/actions/action_speed) | [Stimuli](../../../mechanics/awareness/stimuli) Generation | [Endurance](../../../statistics/resources/endurance) Cost | [Charges](charges)
:-- | :-- | :-- | :-- | :-- | :-- | :-- | :--
[Physical Action](../../../mechanics/actions/physical_actions), [Targeted Action](../../../mechanics/actions/targeted_actions) | Short + [Strength](../../../attributes/statistics/strength) / 3 | [Line of Sight](../../../mechanics/actions/conditions/line_of_sight) and [Line of Effect](../../../mechanics/actions/conditions/line_of_effect) | Standard | 50 [Motion](../../../mechanics/awareness/stimuli/motion) and 30 [Sound](../../../mechanics/awareness/stimuli/sound) | 50 | 2

## Effect ##

Creates [Tar](../../../environment/tar) in [Square](../../../mechanics/actions/effects/area_of_effect/square):1.

Creates 100 [Sound](../../../mechanics/awareness/stimuli/sound) at the targeted location.

## Potion Mastery Bonus ##

Each level of [Potion Mastery](../../masteries/potions) reduces the [Sound](../../../mechanics/awareness/stimuli/sound) generated at the targeted location by 5.

## Benefits of Specialization ##

[Specialization](../../ability_specializations) Level | Benefit
:-- | :--
1 | +1 [Charge](charges)
2 | Increases the [Area of Effect](../../../mechanics/actions/effects/area_of_effect) to [Square](../../../mechanics/actions/effects/area_of_effect/square):2
3 | +1 [Charge](charges)