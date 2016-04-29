# Leaping Strike #

## Description ##

You jump to your target and perform a [Melee Attack](../../mechanics/actions) against it.

## Action Properties ##

Action Type | [Range](../../../mechanics/actions/range) | [Conditions](../../../mechanics/actions/conditions) | [Action Speed](../../../mechanics/actions/action_speed) | [Stimuli](../../../mechanics/awareness/stimuli) Generation | [Endurance](../../../statistics/resources/endurance) Cost
:-- | :-- | :-- | :-- | :-- | :-- | :--
[Physical Action](../../../mechanics/actions/physical_actions), [Targeted Action](../../mechanics/actions/targeted_actions) | Short | [Line of Sight](../../mechanics/actions/conditions/line_of_sight), [Line of Effect](../../mechanics/actions/conditions/line_of_effect), and Target: [Enemy](../../../enemies) | Standard | 100 [Motion](../../mechanics/awareness/stimuli/motion) and 50 [Sound](../../mechanics/awareness/stimuli/sound) | 90

## Effect ##

Deals [Weapon Damage](../../../statistics/weapon_damage) to the target, and move to the square adjacent to the target along the path taken to get to the target.

## Benefits of Specialization ##

[Specialization](../../ability_specializations) Level | Benefit
:-- | :--
1 | -10 [Endurance](../../../statistics/resources/endurance) Cost
2 | -10 [Motion](../../mechanics/awareness/stimuli/motion) generation
3 | +1 [Range](../../mechanics/actions/range)