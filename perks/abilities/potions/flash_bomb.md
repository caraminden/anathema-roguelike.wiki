# Flash Bomb #

## Description ##

You throw a [Bomb](bombs) that explodes in a cacophony of loud noises and searingly bright [Light](../../../mechanics/light), [Blinding](../../../mechanics/actions/effects/status_effects/blinded) and [Deafening](../../../mechanics/actions/effects/status_effects/deafened) anything close to the explosion.

## Action Properties ##

Action Type | [Range](../../../mechanics/actions/range) | [Conditions](../../../mechanics/actions/conditions) | [Action Speed](../../../mechanics/actions/action_speed) | [Stimuli](../../../mechanics/awareness/stimuli) Generation | [Endurance](../../../statistics/resources/endurance) Cost | [Charges](charges)
:-- | :-- | :-- | :-- | :-- | :-- | :-- | :--
[Physical Action](../../../mechanics/actions/physical_actions), [Targeted Action](../../../mechanics/actions/targeted_actions) | Short + [Strength](../../../attributes/statistics/strength) / 4 | [Line of Sight](../../../mechanics/actions/conditions/line_of_sight) and [Line of Effect](../../../mechanics/actions/conditions/line_of_effect) | Standard | 50 [Motion](../../../mechanics/awareness/stimuli/motion) and 30 [Sound](../../../mechanics/awareness/stimuli/sound) | 50 | 1

## Effect ##

[Blinds](../../../mechanics/actions/effects/status_effects/blinded) and [Deafens](../../../mechanics/actions/effects/status_effects/deafened) characters in [Burst](../../../mechanics/actions/effects/area_of_effect/burst):2.

Creates 300 [Sound](../../../mechanics/awareness/stimuli/sound) at the targeted location.
Creates a bright [Light Source](../../../mechanics/light/light_sources) that lasts 1 [Segment](../../../mechanics/turn_system/segment) the targeted location.

## Potion Mastery Bonus ##

[Blind](../../../mechanics/actions/effects/status_effects/blinded) and [Deafen](../../../mechanics/actions/effects/status_effects/deafened) caused by Flash Bomb gain 5% increased duration per [Potion Mastery](../../masteries/potions)

## Benefits of Specialization ##

[Specialization](../../ability_specializations) Level | Benefit
:-- | :--
1 | +1 [Segment](../../../mechanics/turn_system/segments) to the [Duration](../../../mechanics/actions/effects/duration) of [Deafened](../../../mechanics/actions/effects/status_effects/deafened) applied by Flash Bomb
2 | +1 [Segment](../../../mechanics/turn_system/segments) to the [Duration](../../../mechanics/actions/effects/duration) of [Blinded](../../../mechanics/actions/effects/status_effects/blinded) applied by Flash Bomb
3 | Increases the [Area of Effect](../../../mechanics/actions/effects/area_of_effect) to [Burst](../../../mechanics/actions/effects/area_of_effect/burst):3