A character's Stealth represents how well [[Vision]] can be used to [Detect](Detection) that character.

A character's Stealth is dependent on the following factors

C = The character's [[Concealment]]
M = The [[Motion]] they generated since their last turn
L = The [[Light]] level of the [[Location]] where the character is standing
O = The [[Opacity]] of the [[Location]] where the character is standing

Stealth = C * (1 - (M / (M + 75))) * ((100% - L) * 2) / (100% - O)

If a character's Stealth is below 25 they are considered [[Visible]]
If a character's Stealth is between 25 and 75 they are considered [[Partially Concealed]]
If a character's Stealth is above 75 they are considered [[Concealed]]

**Examples:**

A character with 100 [[Concealment]] is standing somewhere with 0% [[Opacity]] a relatively low [[Light]] level of 25%, and they did not [[Walk]] or take any other [Action](Actions) on their last turn that would have generated any [[Motion]]. This character's Stealth is 150 (100 * (1 - (0 / (0 + 75))) * ((100% - 25%) * 2) / (100% - 0%)), so they are considered [[Concealed]]

A character with 100 [[Concealment]] is standing somewhere with a fairly high [[Light]] level of 80%, and last turn they [Moved](Movement) onto this [[Location]] causing 15 [[Motion]], but they are inside a [[Bush]] giving the [[Location]] an [[Opacity]] of 50%. This character's Stealth is 67.3 (100 * (1 - (15 / (15 + 75))) * ((100% - 80%) * 2) / (100% - 50%)), so they are considered [[Partially Concealed]]

A character with 75 [[Concealment]] is standing somewhere with 0% [[Opacity]] and a [[Light]] level of 65%, and last turn they [Attacked](Basic Attack) an enemy generating 50 [[Motion]]. This character's Stealth is 21 (75 * (1 - (50 / (50 + 75))) * ((100% - 65%) * 2) / (100% - 0%)), so they are considered [[Visible]], but if they had only [Walked](Walk) instead of [Attacking](Basic Attack), they would have remained [[Partially Concealed]]