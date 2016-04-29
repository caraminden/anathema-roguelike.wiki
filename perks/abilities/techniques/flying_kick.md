# Flying Kick #

## Description ##

You perform a flying kick towards your target, potentially stunning them.

## Action Properties ##

Action Type | [Range](../../../mechanics/actions/range) | [Conditions](../../../mechanics/actions/conditions) | [Action Speed](../../../mechanics/actions/action_speed) | [Stimuli](../../../mechanics/awareness/stimuli) Generation | [Endurance](../../../statistics/resources/endurance) Cost
:-- | :-- | :-- | :-- | :-- | :-- | :--
[Physical Action](../../../mechanics/actions/physical_actions), [Targeted Action](../../mechanics/actions/targeted_actions) | Short | [Line of Sight](../../mechanics/actions/conditions/line_of_sight), [Line of Effect](../../mechanics/actions/conditions/line_of_effect) | Standard | 100 [Motion](../../mechanics/awareness/stimuli/motion) and 50 [Sound](../../mechanics/awareness/stimuli/sound) | 100

## Effect ##

Deals [Unarmed](../../../mechanics/natural_weapons/unarmed) [Weapon Damage](../../../statistics/weapon_damage) (regardless of your current [Weapon](../../../items/weapons)) to the target and has a 3% * [Unarmed Mastery](../perks/masteries/weapons/unarmed_mastery) chance to apply [Stunned](../../../mechanics/actions/effects/status_effects/stunned).

If targeting an [Enemy](../../../enemies), move to the square adjacent to the target along the path taken to get to the target. Otherwise move to the targeted square. 

## Benefits of Specialization ##

[Specialization](../../ability_specializations) Level | Benefit
:-- | :--
1 | -10 [Endurance](../../../statistics/resources/endurance) Cost
2 | -10 [Endurance](../../../statistics/resources/endurance) Cost
3 | -10 [Endurance](../../../statistics/resources/endurance) Cost