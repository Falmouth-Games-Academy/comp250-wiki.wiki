# Overview
Solver-based methods are a method of using algorithms to solve specific problems using constraints solvers, to help generate a set of solutions or a single best solution to a problem.[1]

Solver based methods can be implemented in many different ways, such as mathematically or logically using logic based languages, such as [ASP (Answer Set Programming)](https://en.wikipedia.org/wiki/Answer_set_programming).[1][2]

“Constraint Programming represents one of the closest approaches computer science has yet made to the Holy Grail of programming:
the user states the problem, the computer solves it.” [E. Freuder][6]

## Constraint Solvers
Constraint Solvers are used to constraint the limits of RNG (random number generation) and give logic to it so the PCG generates a desired result.[3]

You have some known values and a problem, you have a near infinite set of answers, you work with a set of constraints to reduce that to a single solution or a set of good solutions.

e.g. I want to place 10 towns over the map, but they all must be 5km away from each other AND they must each be 2km from a water source AND ...

# Method Uses
A list of different uses for Solver Based Methods:

### IK solving
IK (Inverse kinematics) solving is a way of figuring out the location of a joint between 2 other joints which are bound by constraints such as limb segment lengths and joint bending/twisting constraints.[2]

### Level generation
Level generation can use constraint solvers for good number of reasons such as programming in hard rules and constraints that the generator needs to follow to create a playable level.[3][4]

# References
[1] G. N. Yannakakis and J. Togelius, "Artificial Intelligence and Games". Springer, 2018.  

[2] [Kate Compton - Practical Procedural Generation for Everyone](https://youtu.be/WumyfLEa6bU?t=1436)  
[3] http://pcgbook.com/wp-content/uploads/chapter08.pdf  
[4] Tanagra: A Mixed-Initiative Level Design Tool  
[5] http://galaxykate0.tumblr.com/post/139774965871/so-you-want-to-build-a-generator   
[6] http://www.constraintsolving.com/ 