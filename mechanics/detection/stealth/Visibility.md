# Visibility #

Visibility represents whether a character is [[Visibile]], [[Concealed]], or [[Partially Concealed]]

## Calculating Visibility ##

Visibility is caclulated by first subtracting a character's [[Concealment]] by  the [[Light]] level of their location, and then adding any [[Motion]] they generated since their last turn. if Visibility is above 0, the character is [[Visibile]] and if it is below 0, they are [[Concealed]]

**Examples:**

A character with 100 [[Concealment]] is standing somwhere with a relatively low [[Light]] level of 50, and they did not [Move](Movement) or take any other [[Action]] on their last turn that would have generated any [[Motion]]. This character's Visibility is -50 (50 - 100), so they are considered [[Concealed]]

A character with 100 [[Concealment]] is standing somwhere with a fairly high [[Light]] level of 200, and last turn they [Moved](Movement) into this square causing 10 [[Motion]]. This character's Visibility is 110 (200 + 10 - 100), so they are considered [[Visible]]

A character with 100 [[Concealment]] is standing somwhere with [[Light]] level of 60, and last turn they [Attacked](Basic Attack) an enemy generating 50 [[Motion]]. This character's Visibility is 10 (60 + 50 - 100), so they are considered [[Visible]], but if they had only [Moved](Movement) instead of [Attacking](Basic Attack), they would have remained [[Concealed]]