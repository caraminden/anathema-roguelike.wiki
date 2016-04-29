# Awareness #

Awareness represents how precisely, if at all, a character knows where a specific enemy is. The more you have [Detected](awareness/detection) an enemy the easier it is to associate stimuli with the enemy that generated it.

The level to which a character is Aware of a particular enemy is represented by Awareness points which will [Decay](awareness/awareness_decay) over time.

There are five levels of Awareness that each correspond to a different amount of Awareness points, some monsters may have different thresholds, but generally the levels are as follows:

* 0-24
    * Completely unaware, no background color
* 25-49
    * Interested, has an extremely vague idea of the source of the [Stimuli](awareness/stimuli), dark blue background color
* 50-79
    * Alerted, has an general idea of the source of the [Stimuli](awareness/stimuli), lighter blue background color
* 80-99
    * Alerted, has an very good idea of the source of the [Stimuli](awareness/stimuli), yellow background color
* 100
    * Fully Aware, can see the exact location of the source of the [Stimuli](awareness/stimuli), red background color