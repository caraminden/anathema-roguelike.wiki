# Range #

Range represents the distance from a character which a [Targeted Actions](targeted_actions) be used. While the Range of [Actions](../actions) can be increased, usually with [Ability Specializations](../../perks/ability_specializations), the default Ranges are as follows:

Range | Range in Tiles
:-- | :-- 
Point Blank | 0 (at the character's current square only)
Melee Range | [Melee Range](range/melee_range)
Weapon Range | [Weapon Range](range/weapon_range)
Very Short | 1
Short | 3
Medium | 5
Long | 10
Very Long | 15

**Example:**

If a [Targeted Action](targeted_actions) has a Range of Very Short, it can be used only on the square a character is standing on, or the squares directly adjacent to the character. Instead, if it has a Range of Medium, the [Action](../actions) can be used on any square within a 5 square radius of the character.