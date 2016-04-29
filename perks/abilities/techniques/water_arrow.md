# Water Arrow #

## Description ##

Shoots the target with an arrow that causes a large splash of water on contact.

## Action Properties ##

Action Type | [Range](../../../mechanics/actions/range) | [Conditions](../../../mechanics/actions/conditions) | [Action Speed](../../../mechanics/actions/action_speed) | [Stimuli](../../../mechanics/awareness/stimuli) Generation | [Endurance](../../../statistics/resources/endurance) Cost
:-- | :-- | :-- | :-- | :-- | :-- | :-- | :--
[Physical Action](../../../mechanics/actions/physical_actions), [Targeted Action](../../../mechanics/actions/targeted_actions) | [Weapon Range](../../../mechanics/actions/range/weapon_range) | [Line of Sight](../../../mechanics/actions/conditions/line_of_sight), [Line of Effect](../../../mechanics/actions/conditions/line_of_effect), and [Weapon Type](../../../mechanics/actions/conditions/weapon_type): [Bow](../../../weapons/bows) | Standard | 30 [Motion](../../../mechanics/awareness/stimuli/motion) and 30 [Sound](../../../mechanics/awareness/stimuli/sound) | 30

## Effect ##

Extinguishes non-magical fire and creates a pool of [Water](../../../environment/water) on the targeted square.

[Specialization](../../ability_specializations) Level | Benefit
:-- | :--
1 | -5 [Motion](../../../mechanics/awareness/stimuli/motion) generation
2 | -5 [Sound](../../../mechanics/awareness/stimuli/sound) generation
3 | Creates a [Square](../../../mechanics/actions/effects/area_of_effect/square):1 of [Water](../../../environment/water) centered around the targeted square.
