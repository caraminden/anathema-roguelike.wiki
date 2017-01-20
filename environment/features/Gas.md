Gas can be generated in various ways and may have different effects on characters standing on [Locations](Location) with the Gas, there are a few properties that all Gases share.

## Properties of Gases ##

* Gas has a density value between 0 and 1
* Every [[Segment]] Gases will propogate to adjacent [Locations](Location), decreasing the density of that [[Location]] and increasing it in the adjacent [Locations](Location)
* Gases decrease the [[Opacity]] of the [[Location]] they are in by half of thier density
* if density drops below 0.1 the Gas is considered completely dissipated and will no longer spread or have an effect on the characters at that [[Location]]