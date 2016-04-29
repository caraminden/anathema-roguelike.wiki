# Fixate #

## Description ##

You focus intently on a single [Enemy](../../../enemies).

## Action Properties ##

Action Type | [Duration](../../../mechanics/actions/effects/duration) | [Range](../../../mechanics/actions/range) | [Conditions](../../../mechanics/actions/conditions) | [Action Speed](../../../mechanics/actions/action_speed) | [Endurance](../../../statistics/resources/endurance) Cost
:-- | :-- | :-- | :-- | :-- | :-- | :-- | :--
[Physical Action](../../../mechanics/actions/physical_actions), [Targeted Action](../../../mechanics/actions/targeted_actions), [Buff Action](../../../mechanics/actions/buff_actions) | Permanent | Long | [Line of Sight](../../../mechanics/actions/conditions/line_of_sight), Target: [Enemy](../../../enemies) and Not [Fatigued](../../../statistics/resources/endurance/fatigued) | Long | 10 per [Segment](../../../mechanics/turn_system/segment)

## Effect ##

As long as the Fixate [Buff](../../../mechanics/actions/effects/buffs) remains active you cannot lose full [Awareness](../../../mechanics/awareness) of the target.

Fixate will last until canceled, the character attacks the target, or the character falls below 0 [Endurance](../../../statistics/resources/endurance) and becomes [Fatigued](../../../statistics/resources/endurance/fatigued)

## Benefits of Specialization ##

[Specialization](../../ability_specializations) Level | Benefit
:-- | :--
1 | -1 [Endurance](../../../statistics/resources/endurance) Cost per [Segment](../../../mechanics/turn_system/segment) 
2 | +1 [Sneak Attack Damage Multiplier](../../../mechanics/weapons/sneak_attack/sneak_attack_damage_multiplier) to the Fixated target
3 | -1 [Endurance](../../../statistics/resources/endurance) Cost per [Segment](../../../mechanics/turn_system/segment)