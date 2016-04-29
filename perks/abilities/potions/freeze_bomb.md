# Freezing Bomb #

## Description ##

You throw a [Bomb](bombs) that explodes, [Freezing](../../../mechanics/actions/effects/freeze) characters in its path.

## Action Properties ##

Action Type | [Range](../../../mechanics/actions/range) | [Conditions](../../../mechanics/actions/conditions) | [Action Speed](../../../mechanics/actions/action_speed) | [Stimuli](../../../mechanics/awareness/stimuli) Generation | [Endurance](../../../statistics/resources/endurance) Cost | [Charges](charges)
:-- | :-- | :-- | :-- | :-- | :-- | :-- | :--
[Physical Action](../../../mechanics/actions/physical_actions), [Targeted Action](../../../mechanics/actions/targeted_actions) | Short + [Strength](../../../attributes/statistics/strength) / 5 | [Line of Sight](../../../mechanics/actions/conditions/line_of_sight) and [Line of Effect](../../../mechanics/actions/conditions/line_of_effect) | Standard | 50 [Motion](../../../mechanics/awareness/stimuli/motion) and 30 [Sound](../../../mechanics/awareness/stimuli/sound) | 50 | 1

## Effect ##

Creates [Freezes](../../../mechanics/actions/effects/freeze) all characters in [Square](../../../mechanics/actions/effects/area_of_effect/square):1 around the target.

Creates 150 [Sound](../../../mechanics/awareness/stimuli/sound) at the targeted location.

## Potion Mastery Bonus ##

[Frozen](../../../mechanics/actions/effects/status_effects/frozen) caused by Freezing Bomb gain 5% increased duration per [Potion Mastery](../../masteries/potions)

## Benefits of Specialization ##

[Specialization](../../ability_specializations) Level | Benefit
:-- | :--
1 | -20 [Sound](../../../mechanics/awareness/stimuli/sound) at the targeted location.
2 | +1 [Charge](charges)
3 | -20 [Sound](../../../mechanics/awareness/stimuli/sound) at the targeted location.