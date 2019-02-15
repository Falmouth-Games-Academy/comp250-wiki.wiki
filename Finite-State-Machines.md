# Overview
*Each state a being,  
Back and forth the ebb and flow,  
We are all cycles*

A finite state machine or *FSM* is a construct of states, actions within the states, and transitions between them. FSMs were a common feature in game AI up to the early 2000's [1]. In this application, the state can reflect the action of the agent, such "chasing player". The transitions are the conditions that make them change to a different action, such as "player picks up death ray", wherein the state will subsequently change to a different one, such as "run away".

A finite state machine can be implemented in a multitude of ways. Hand-programming using function delegates or enums as state descriptors is possible; however, some game engines provide visually-oriented approaches alternatives. Unity, for example, utilises state machines for its animation system [4].

# Pros
* FSMs are relatively simple to understand, and easy to illustrate as simple diagrams [2], using modelling languages such as UML [5].

# Cons
* As AI becomes more complex, FSMs can prove inefficient, as the number of potential states required grows exceedingly large [2].

# Example
![A simple finite state machine in action](http://gameprogrammingpatterns.com/images/state-flowchart.png)
*A simple example of a state machine used for character control. Image from [3]*

In the above example, the possible actions of the player are described in a simple state machine. From a standing state, the player has the ability to duck or crouch by pressing different buttons. Their current state affects the abilities they can use, i.e. the transitions they can take.

This example also illustrates a disadvantage of state machines. For example, a player may want to jump while crouching. Not only that, but perhaps they would like to dive as they are falling, not just jumping; but should also be unable to dive if they are falling while ducking. As the number of potential **combinations** of states increases, the graph becomes more complex [2, 6], and could be replaced by an alternative, such as a fuzzy state machine [6] or [[behaviour tree|Behaviour Trees]].

# References
* [1] G. N. Yannakakis and J. Togelius, Artificial Intelligence and Games. Springer, 2018.
* [2] G. G. Pihlgren, M. Nilsson, M. Larsson, O. Olsson, T. Foughman, and V. Gustafsson, "Realistic NPCs in video games using different AI approaches," 2016. Available: http://publications.lib.chalmers.se/records/fulltext/245348/245348.pdf [Accessed: 15-Feb-2019]
* [3]  R. Nystrom, "Game Programming Patterns." Genever Benning, 2014. Available: http://gameprogrammingpatterns.com/state.html [Accessed: 15-Feb-2019]
* [4] Unknown author, "Unity - Manual: State Machine Basics", unknown date. Available: https://docs.unity3d.com/Manual/StateMachineBasics.html [Accessed: 15-Feb-2019]
* [5] Unknown author, "UML State Machine Diagrams - Overview of Graphical Notation", unknown date. Available: https://www.uml-diagrams.org/state-machine-diagrams.html [Accessed: 15-Feb-2019]
* [6] J. Brownlee, "Finite State Machines", unknown date. Available: http://ai-depot.com/FiniteStateMachines/FSM-Background.html [Accessed: 15-Feb-2019]