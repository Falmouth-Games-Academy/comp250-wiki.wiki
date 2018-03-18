# Local Search

Local search is a form of optimization. A Local search algorithm will go through the given local area and find the single most feasible solution that will satisfy all if not most constraints. 

Hill climber is one form of local search. Its way of finding the solution is [1]:
1. Initialization: Create a solution s by choosing a random point in search space. Evaluate its fitness. 
2. Generate all possible neighbors of s. A neighbor is any solution that differs from s by at most a certain given distance (for example, a change in a single position). 
3. Evaluate all the neighbors with the fitness function. 
4. If none of the neighbors has a better fitness score than s, exit the algorithm and return s. 
5. Otherwise, replace s with the neighbor that has the highest fitness value and go to step 2.

![](http://www.smartdo.co/Software/SmartDO_DS02.JPG)
 
Above is a diagram from a company that makes searching AI [2], it shows how local search works as opposed to global search.

Local search is used for many tasks one example used in artificial intelligence in games is Pac-Man [1]. So, when the ghosts in Pac-Man are chasing you they must make decisions of which way to go. To do that they can use local search finding the optimum route to trap the player in their path. The issue with local search is it doesn’t always find the best solution as shown in the diagram above so that does limit its uses but means it makes good at imitation of players in games.

[1] Game AI Book - Subsection 2.4.2

[2] http://www.smartdo.co/Software/index_e.html