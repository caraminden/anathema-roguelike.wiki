# Shockwave Bomb #

## Description ##

You throw a [Bomb](bombs) that explodes in a wave of force knocking back characters in [Range](../../../mechanics/actions/range).

## Action Properties ##

Action Type | [Range](../../../mechanics/actions/range) | [Conditions](../../../mechanics/actions/conditions) | [Action Speed](../../../mechanics/actions/action_speed) | [Stimuli](../../../mechanics/awareness/stimuli) Generation | [Endurance](../../../statistics/resources/endurance) Cost | [Charges](charges)
:-- | :-- | :-- | :-- | :-- | :-- | :-- | :--
[Physical Action](../../../mechanics/actions/physical_actions), [Targeted Action](../../../mechanics/actions/targeted_actions) | Very Short + [Strength](../../../attributes/statistics/strength) / 2 | [Line of Sight](../../../mechanics/actions/conditions/line_of_sight) and [Line of Effect](../../../mechanics/actions/conditions/line_of_effect) | Standard | 50 [Motion](../../../mechanics/awareness/stimuli/motion) and 30 [Sound](../../../mechanics/awareness/stimuli/sound) | 50 | 1

## Effect ##

Knocks every character in [Square](../../../mechanics/actions/effects/area_of_effect/square):1 around the target back by 1 square.

Creates 150 [Sound](../../../mechanics/awareness/stimuli/sound) at the targeted location.

Extinguishes [Fire](../../../environment/fire) in the [Area of Effect](../../../mechanics/actions/effects/area_of_effect)

## Potion Mastery Bonus ##

Every three levels of [Potion Mastery](../../masteries/potions) grant an additional square of knockback.

## Benefits of Specialization ##

[Specialization](../../ability_specializations) Level | Benefit
:-- | :--
1 | -20 [Sound](../../../mechanics/awareness/stimuli/sound) at the targeted location.
2 | +1 [Charge](charges)
3 | +1 Knockback