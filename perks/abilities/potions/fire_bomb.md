# Fire Bomb #

## Description ##

You throw a [Bomb](bombs) that explodes into a torrent of fire.

## Action Properties ##

Action Type | [Range](../../../mechanics/actions/range) | [Conditions](../../../mechanics/actions/conditions) | [Action Speed](../../../mechanics/actions/action_speed) | [Stimuli](../../../mechanics/awareness/stimuli) Generation | [Endurance](../../../statistics/resources/endurance) Cost | [Charges](charges)
:-- | :-- | :-- | :-- | :-- | :-- | :-- | :--
[Physical Action](../../../mechanics/actions/physical_actions), [Targeted Action](../../../mechanics/actions/targeted_actions) | Short + [Strength](../../../attributes/statistics/strength) / 4 | [Line of Sight](../../../mechanics/actions/conditions/line_of_sight) and [Line of Effect](../../../mechanics/actions/conditions/line_of_effect) | Standard | 50 [Motion](../../../mechanics/awareness/stimuli/motion) and 30 [Sound](../../../mechanics/awareness/stimuli/sound) | 50 | 2

## Effect ##

Deals 10 Fire [Damage](../../../mechanics/actions/effects/damage) in [Square](../../../mechanics/actions/effects/area_of_effect/square):1 around the target.

Creates [Fire](../../../environment/fire) in [Square](../../../mechanics/actions/effects/area_of_effect/square):1.

Creates 150 [Sound](../../../mechanics/awareness/stimuli/sound) at the targeted location.

## Potion Mastery Bonus ##

Every level of [Potion Mastery](../../masteries/potions) grants an additional 1d4 Fire [Damage](../../../mechanics/actions/effects/damage)

## Benefits of Specialization ##

[Specialization](../../ability_specializations) Level | Benefit
:-- | :--
1 | +1 [Charge](charges)
2 | +1 Fire [Damage](../../../mechanics/actions/effects/damage) per [Potion Mastery](../../masteries/potions)
3 | Increases the [Area of Effect](../../../mechanics/actions/effects/area_of_effect) to [Square](../../../mechanics/actions/effects/area_of_effect/square):2