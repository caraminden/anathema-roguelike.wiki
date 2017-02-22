A character's Visibility represents how well [[Vision]] can be used to [Detect](Detection) that character.

A character's Visibility is dependent on the following factors

C = The character's [[Concealment]]
M = The [[Motion]] they generated since their last turn
L = The [[Light]] level of the [[Location]] where the character is standing

Visibility = (25 + (L * 0.20)^1.75) - C + M

If a character's Visibility is below 25 they are considered [[Imperceptible]]
If a character's Visibility is below 50 they are considered [[Concealed]]
If a character's Visibility is between 50 and 75 they are considered [[Partially Concealed]]
If a character's Visibility is above 75 they are considered [[Visible]]
If a character's Visibility is above 100 they are considered [[Exposed]]

## Percieved Visibility ##

Once a level of Visibility has been determined it is then modified for each enemy attempting to [Detect](Detection) the character. If there are any [Locations](Location) between a character and an enemy the character is considered [[Obscured]] with respect to that enemy, [[Obscured]] characters are treated as if they had one level lower Visibility than they do. If a [[Visible]] character is [[Obscured]] from a particular enemies perspective, that enemy treats the character as if it were [[Partially Concealed]]. [[Low Light Vision]] also affects percieved Visibility, if a character has [[Low Light Vision]] it treats any enemies in [Locations](Location) with less than 50% [[Light]] as if they had one level higher of Visibility.

**Examples:**

A character with 25 [[Concealment]] is standing somewhere with a relatively low [[Light]] level of 25%, and they did not [[Walk]] or take any other [Action](Actions) on their last turn that would have generated any [[Motion]]. This character's Visibility is 18.3 ((20 + (0.25 * 0.20)^1.75) * (1 + (0 / (0 + 25))) * (1 - (100 / (100 + 50)))), so they are considered [[Concealed]]

A character with 75 [[Concealment]] is standing somewhere with a fairly high [[Light]] level of 80%, and last turn they [Moved](Movement) into this [[Location]] causing 30 [[Motion]], but they are inside a [[Bush]] causing them to appear as [[Obscured]] in all directions. This character's Visibility is 91.4 ((20 + (0.8 * 0.20)^1.75) * (1 - 0.4) * (1 + (30 / (30 + 25))) * (1 - (75 / (75 + 50)))), so they are would be considered [[Visible]], but due to being [[Obscured]] by the [[Bush]], they are perceived as [[Partially Concealed]]

A character with 50 [[Concealment]] is standing somewhere with 0% [[Opacity]] and a [[Light]] level of 65%, and last turn they [Attacked](Basic Attack) an enemy generating 50 [[Motion]]. This character's Stealth is 21 ((20 + (0.65 * 0.20)^1.75) * (1 - 0) * (1 + (50 / (50 + 25))) * (1 - (50 / (50 + 50)))), so they are considered [[Visible]], but if they had [Waited](Wait) instead of [Attacking](Basic Attack), they would have remained [[Partially Concealed]]