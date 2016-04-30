# Modifiers #

Modifiers modify the value of a characters [[Statistics]], there are two kinds of Modifiers, Static and Multiplicative.

___

## Static ##

A Static Modifier is an integer value that is simply added to the property being modified, Static Modifiers are applied before Multiplicative Modifiers.

___

## Multiplicative ##
A Multiplicative Modifier is a percentage value, Multiplicative Modifiers are applied after Static Modifiers. For some [[Statistics]] a Multiplicative Modifier might be referred to as "More" or "Less", while for other [[Statistics]] it might be referred to as "Faster" or "Slower".  A "More" or "Slower" Multiplicative Modifier will multiply the [[Statistic]] by 100% + the Modifier, while a "Less" or "Faster" Modifier will multiple the [[Statistic]] by 100% - the Modifier

**Example:**

A character has a Static modifier of -10 to [[Sound]] and is wearing [[Armor]] with a 25% Less [[Sound]] Multiplicative Modifier, and who is affected by an [[Ability]] that has a drawback of 10% More [[Sound]] Multiplicative Modifier.  If this character performed an [[Action]] that generated a base [[Sound]] value of 50, it would actually only generate:

(50 - 10) * (1 - .25) * (1 + .1) = 33 [[Sound]]