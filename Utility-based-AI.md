Utility based AI is a type of Artificial Intelligence architecture that, instead of looking at each possible state individually, looks at the whole decision tree and weighs which decision is best in that current situation.

An example of where this is useful and needed is in military training for squads[1]. With a FSM the agent which may be under fire will stop in combat and just reload because his ammo dropped below 20. With Utility based AI the agent which may be under fire will assess the danger he is in and decide whether it is safe and reasonable to reload. 
The way this works is that the architecture lays out the possible options for the agent to undergo and assigns each option a utility value.
So if the agent is low on ammo but also on 1HP, finding a health pack will have higher utility than finding ammunition because living is more important than killing.

Another approach to utility based AI is to score each decision and then divide by the sum of all the other options which results in a more random AI behaviour. An example of this is if you had an option with a score of 2 and an option with a score of 1, the first option would be selected 2/3 of the time and the second option would be selected 1/3 of the time[2].

# References
* [1] Dill, K., Pursel, E.R., Garrity, P., Fragomeni, G. and Quantico, V., 2012. Design patterns for the configuration of utility-based ai. In Interservice/Industry Training, Simulation, and Education Conference (I/ITSEC) (No. 12146, pp. 1-12).
* [2] Dill, K. and Martin, L., 2011. A game AI approach to autonomous control of virtual characters. In Interservice/Industry Training, Simulation, and Education Conference (I/ITSEC).