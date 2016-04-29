# Fire Arrow #

## Description ##

Fires an arrow that burns with a bright hot fire.

## Action Properties ##

Action Type | [Range](../../../mechanics/actions/range) | [Conditions](../../../mechanics/actions/conditions) | [Action Speed](../../../mechanics/actions/action_speed) | [Stimuli](../../../mechanics/awareness/stimuli) Generation | [Endurance](../../../statistics/resources/endurance) Cost
:-- | :-- | :-- | :-- | :-- | :-- | :-- | :--
[Physical Action](../../../mechanics/actions/physical_actions), [Targeted Action](../../../mechanics/actions/targeted_actions) | [Weapon Range](../../../mechanics/actions/range/weapon_range) | [Line of Sight](../../../mechanics/actions/conditions/line_of_sight), [Line of Effect](../../../mechanics/actions/conditions/line_of_effect), and [Weapon Type](../../../mechanics/actions/conditions/weapon_type): [Bow](../../../items/bows) or [Weapon Type](../../../mechanics/actions/conditions/weapon_type): [Crossbow](../../../items/crossbows) | Standard | 50 [Motion](../../../mechanics/awareness/stimuli/motion) and 30 [Sound](../../../mechanics/awareness/stimuli/sound) | 75

## Effect ##

Creates a very bright [Light Source](../../../mechanics/light/light_sources) that lasts 10 [Segments](../../../mechanics/turn_system/segment) at the targeted location.

Creates [Fire](../../../environment/fire) at the targeted location.

## Benefits of Specialization ##

[Specialization](../../ability_specializations) Level | Benefit
:-- | :--
1 | -10 [Endurance](../../../statistics/resources/endurance) Cost
2 | -10 [Endurance](../../../statistics/resources/endurance) Cost
3 | Creates [Fire](../../../environment/fire) in [Burst](../../../mechanics/actions/effects/area_of_effect/burst):1 at the targeted location.