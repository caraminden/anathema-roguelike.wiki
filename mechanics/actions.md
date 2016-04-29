# Actions #

An Action is anything a character can do in the game, while every character in the game has [Basic Actions](actions/basic_actions) like [Movement](actions/basic_actions/movement) and [Equipping Items](actions/basic_actions/equip_item), additional Actions are often granted to characters by [Perks](../perks).

Each Action has several properties that describe what they do and how their Effect can be applied.

## Properties of Actions ##
* Action Type
    * There are many types of Actions the type of an Action describes how it can be used and what their Effect will be applied to.
* [Conditions](actions/conditions)
    * [Conditions](actions/conditions) that must be met for the Action to be usable, for example, [Line of Sight](actions/conditions/line_of_sight)
* [Action Speed](actions/action_speed)
    * Represents how much time performing that Action will consume by default, this is relevant to the [Turn System](turn_system).
* [Stimuli](awareness/stimuli) Generation
    * How much [Motion](awareness/stimuli/motion), [Sound](awareness/stimuli/sound), and/or [Arcane Resonance](awareness/stimuli/arcane_resonance) is generated when using the Action
* [Cooldown](actions/cooldown)
    * How long you must wait before activating the Action a subsequent time.
* Effect
    * What the Action actually does.

## Types of Actions ##

* [Attacks](actions/attacks)
* [Targeted Actions](actions/targeted_actions)
* [Basic Actions](actions/basic_actions)