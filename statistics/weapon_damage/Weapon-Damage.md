# Weapon Damage #

Weapon Damage is the amount of [[Damage]] that is dealt by a character's currently equipped [Weapon](Weapons), this value is used by [[Weapon Attacks]].

## Statistics that affect Weapon Damage ##
* [[Base Weapon Damage]]
* [[Weapon Weight]]
* [[Accuracy]]
* [[Bonus Weapon Damage]]
* [[Weapon Damage Multiplier]]

The calculation for computing Weapon Damage is as follows:

(([[Base Weapon Damage]] * [[Accuracy]] Modifier) + [[Bonus Weapon Damage]]) * ([[Weapon Damage Multiplier]] + ([[Weapon Weight]] * 10%))