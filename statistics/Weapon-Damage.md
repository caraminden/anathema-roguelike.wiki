# Weapon Damage #

Weapon Damage is the amount of [[Damage]] that is dealt by a character's currently equipped [[Weapon]], this value is used by [[Weapon Attacks]].

## Factors affecting Weapon Damage ##
* [[Base Weapon Damage]]
* [[Weapon Weight]]
* [[Accuracy]]
* [[Static Weapon Damage Bonus]]
* [[Multiplicative Weapon Damage Bonus]]

The calculation for computing Weapon Damage is as follows:

(([[Base Weapon Damage]] * [[Accuracy]] Bonus) + [[Static Weapon Damage Bonus]]) * ([[Multiplicative Weapon Damage Bonus]] + ([[Weapon Weight]] * 10%))