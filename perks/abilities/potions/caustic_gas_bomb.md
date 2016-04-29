# Caustic Gas Bomb #

## Description ##

You throw a [Bomb](bombs) at that explodes into a cloud of [Gas](../../../environment/gas) that damages characters standing in the gas.

## Action Properties ##

Action Type | [Range](../../../mechanics/actions/range) | [Conditions](../../../mechanics/actions/conditions) | [Action Speed](../../../mechanics/actions/action_speed) | [Stimuli](../../../mechanics/awareness/stimuli) Generation | [Endurance](../../../statistics/resources/endurance) Cost | [Charges](charges)
:-- | :-- | :-- | :-- | :-- | :-- | :-- | :--
[Physical Action](../../../mechanics/actions/physical_actions), [Targeted Action](../../../mechanics/actions/targeted_actions) | Very Short + [Strength](../../../statistics/attributes/strength) / 5 | [Line of Sight](../../../mechanics/actions/conditions/line_of_sight) and [Line of Effect](../../../mechanics/actions/conditions/line_of_effect) | Standard | 50 [Motion](../../../mechanics/awareness/stimuli/motion) and 30 [Sound](../../../mechanics/awareness/stimuli/sound) | 50 | 1

## Effect ##

Creates a flammable [Gas](../../../environment/gas) in [Burst](../../../mechanics/actions/effects/area_of_effect/burst):3. This [Gas](../../../environment/gas) deals 2 Acid [Damage](../../../mechanics/actions/effects/damage) per [Segment](../../../mechanics/turn_system/segment).

Creates 150 [Sound](../../../mechanics/awareness/stimuli/sound) at the targeted location.

## Potion Mastery Bonus ##

Every two levels of [Potion Mastery](../../masteries/potions) grant an additional point of Acid [Damage](../../../mechanics/actions/effects/damage) per [Segment](../../../mechanics/turn_system/segment).

## Benefits of Specialization ##

[Specialization](../../ability_specializations) Level | Benefit
:-- | :--
1 | +1 [Charge](charges)
2 | +1 [Charge](charges)
3 | +1 [Range](../../../mechanics/actions/range) of Caustic Gas Bomb