# Stealth #

A character's Stealth represents how well [[Vision]] can be used to [Detect](Detection) that character.

A character's Stealth is dependant on 3 factors

* The character's [[Concealment]]
* The [[Motion]] they generated since their last turn
* The [[Light]] level of the [[Location]] where the charater is standing
* The [[Opacity]] of the [[Location]] where the charater is standing

Stealth is equal to [[Concealment]] * (1 - ([[Motion]] / ([[Motion]] + 75))) * ((1 - [[Light]]) * 2) / (1 - [[Opacity]])

If a character's Stealth is below 25 they are considered [[Visible]]
If a character's Stealth is between 25 and 75 they are considered [[Partially Concealed]]
If a character's Stealth is above 75 they are considered [[Concealed]]

**Examples:**

A character with 100 [[Concealment]] is standing somwhere with 0 [[Opacity]] a relatively low [[Light]] level of 0.25, and they did not [Move](Movement) or take any other [[Action]] on their last turn that would have generated any [[Motion]]. This character's Stealth is 150 (100 * (1 - (0 / (0 + 75))) * ((1 - 0.25) * 2) / (1 - 0)), so they are considered [[Concealed]]

A character with 100 [[Concealment]] is standing somwhere with a fairly high [[Light]] level of 0.8, and last turn they [Moved](Movement) onto this [[Location]] causing 15 [[Motion]], but they are inside a [[Bush]] giving the [[Location]] an [[Opacity]] of 0.5. This character's Stealth is 67.3 (100 * (1 - (15 / (15 + 75))) * ((1 - 0.8) * 2) / (1 - 0.5)), so they are considered [[Partially Concealed]]

A character with 75 [[Concealment]] is standing somwhere with 0 [[Opacity]] and a [[Light]] level of 0.65, and last turn they [Attacked](Basic Attack) an enemy generating 50 [[Motion]]. This character's Stealth is 21 (75 * (1 - (50 / (50 + 75))) * ((1 - 0.65) * 2) / (1 - 0)), so they are considered [[Visible]], but if they had only [Moved](Movement) instead of [Attacking](Basic Attack), they would have remained [[Partially Concealed]]