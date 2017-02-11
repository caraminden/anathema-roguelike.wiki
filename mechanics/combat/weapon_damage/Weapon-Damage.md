Weapon Damage is the amount of [[Damage]] that is dealt by a character's currently equipped [Weapon](Weapons), this value is used by [[Weapon Attacks]].

The calculation for computing a character's Weapon Damage with a specific [Weapon](Weapons) is as follows:

* WD = [[Base Weapon Damage]]
* A = [[Accuracy]] Modifier
* BD = [[Bonus Weapon Damage]]
* WDM = [[Weapon Damage Multiplier]]
* W = [Weapon](Weapons) [[Weight]]

((WD * A) + BD) * (WDM + (W * 5%))