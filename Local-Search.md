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




# Ethical considerations with the future of AI

Ethical consideration is very important with AI, on occasion it can have a negative ethical effect even when it was not intentional. This can be a multitude of things such as phycological impacts on people who play games. Even the late Steven Hawking shared his view that we need to be careful of AI [2]. 

One of the most controversial AI is player modelling [1], it is very hard to distinguish between taking information about us to improve our experience and people keeping track of us and disrespecting our privacy. This AI is used by big software companies such as Google and Facebook. Governments also use player modelling to keep track of people for people’s safety, Americans NSA and UK’s GCHQ. With the latest technologies it has become much easier to dig down into people and their lives with digital traces they leave behind. Player modelling can be used for a good gaming experience, a good example of this a horror game called Hello Neighbor [3] where the game analyses how you play and adapts the game to result in dedicated scare for you. Another example is an experiment carried out by Yee and colleagues. They investigated how player choices in World of Warcraft would relate to the personalities of players. They used data about players’ characters from the world of Warcraft database and compared this with personality tests administered to players. They found many strong correlations [2].

[1] Game AI Book - Subsection 7.3

[2] Nick Yee, Nicolas Ducheneaut, Les Nelson, and Peter Likarish. Introverted elves & conscientious gnomes: the expression of personality in World of WarCraft. In Proceedings of the SIGCHI Conference on Human Factors in Computing Systems, pages 753–762. ACM, 2011

[2] http://www.bbc.co.uk/news/technology-30290540

[3] https://kotaku.com/a-horror-game-where-the-ai-learns-from-your-every-move-1787241885 
