# Visibility #

Visibility represents how easy it is for enemies to see a character. Visibility is most often the largest contributor to the [Detection](../detection) of a character.

## Determining Visibility ##

In order to determine how Visible a character is to one of its enemies first it must be determined how well the character can see the square the enemy is standing on. This base amount of Visibility is then multiplied by the enemies [Concealment](../../../statistics/concealment)

**Examples:**

The character has an unobstructed view of the square a well [Concealed](../../../statistics/concealment) (75%) enemy is on: 100 Visibility * .75 [Concealment](../../../statistics/concealment) = 75 Visibility

The character is on the other side of a fully opaque wall from a poorly [Concealed](../../../statistics/concealment) (90%) enemy: 0 Visibility * .90 [Concealment](../../../statistics/concealment) = 0 Visibility

The character is on the other side of a semi-transparent wall (50%) from a very well [Concealed](../../../statistics/concealment) (70%) enemy: 50 Visibility * .70 [Concealment](../../../statistics/concealment) = 35 Visibility

## Reducing Visibility ##

If a character wants their enemies to remain [Unaware](../../awareness) of their presence one of the best ways to do that is to reduce their Visibility, there are many ways to accomplish this but some of the most effective are:

1. Stay out of [Line of Sight](../../line_of_sight) of your enemies.
2. Wear [Armor](../../../items/armor) with a high [Concealment](../../../statistics/concealment)
3. Stay in dark areas (which grant additional [Concealment](../../../statistics/concealment))
4. Take advantage of [Hide](../../../perks/abilities/techniques/hide)