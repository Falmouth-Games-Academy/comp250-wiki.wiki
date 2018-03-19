Evolutionary algorithms are optimized through similar principles as Darwinians evolution by natural selection. The same ideas and methods found in biological evolution can be applied to algorithms to produce superior solutions.

### The Process [8]
Step 1 Evaluation: Fitness function used to evaluate all solutions in the population and assign a fitness value

Step 2 Parents selection: parents are selected based on fitness function and possibly other criteria

Step 3 Reproduction: Offspring are generated through crossover breeding from parents

Step 4 Variation: Mutation is applied to some or all of the parents

Step 5 Replacement: generational (parents die, offspring replace) Steady state (offspring replaces worst parent if and only if offspring is better) Elitism (generational but best x% of parents survive)

++ generation and repeat 

### Fitness
Each solution is given a fitness value to gauge how good the solution is. The fitness value will be the value applied to the target of the solution. For example, an evolutionary algorithm designed to play a game will often use the score as the fitness value. The ones with the higher score will in turn have the highest fitness value.

### Reproduction
Evolutionary algorithms use a “breeding” concept. The solutions with the higher fitness values will be kept while the others will be thrown away (survival of the fittest). From the ones that have been kept new solutions are made using crossover.

### Crossover
Two or more solutions called parents produce an offspring by combining elements of themselves. The idea is that two good solutions when combined have a good chance to great an even greater solution. Crossover methods include:

![Crossover](https://i.imgur.com/uhfYi3z.png)

image from https://www.tutorialspoint.com/genetic_algorithms/genetic_algorithms_crossover.htm

### Generations and Population

Each run through of the process increases the generation by one. The population is how many solutions will be used for each generation. Having a very small population for example five yields no good results yet having thousands will make the process too long. It is usually better to use a smaller population with more generations.

![](https://i.imgur.com/QKxmUqB.gif)

### Mutation

Random mutation is used to slightly modify the offspring after crossover. The motivations for this is to avoid losing some genetic material forever and to stop premature convergence. [9] 

## Applications of Genetic Algorithms
### Snake [1]
* Fitness is directly determined by the score.
* Evolves heuristics to determine how much to value points over risk.
* Risk is evaluated based on space and smoothness.
* Space rating is based on how much space there is in a direction.
* Smoothness rating is how many sharp turns need to be made.
* Food rating is how close the food is.

### Pac-Man [2]
* AI to play as Pac Man
* Game was simplified by removing power pills and reducing the ghost number to 1
* Has 'explore' and 'retreat' states depending on the location of the ghost.
* Evolves to decide which direction to go based on the ghost's location.
* Fitness is determined by score and time taken.

### FPS Bots [3]
* FPS tend to use predetermined parameters to save computation.
* Genetic algorithms are used here to tune the bots.
* Bots were limited by what they could see to that of a human player.
* Weapon preference, aggression and grenade use were the heuristics.

### Othello [4]
* Similar weightings in nature to snake since this is also 2D.
* Squares are weighted based on importance, differing due to strategic advantages.

### Character Controller Evolution [5]
* Behaviours are presented to participants in the form of gifs.
* The chosen behaviour becomes the parent for future iterations.
* Participants didn't feel fully in control, but felt they had a high impact on the AI.

### Tower Defence [6]
* Used to control the player placing towers.
* Genetic algorithms were used to fine tune, but the bulk of the behaviour came from feed-forward neural networks (FFNN) and Elman recurrent neural networks (ERNN), more info for artificial neural networks can be found on the [[Neuroevolution]] page.

***
### Convergance

By continually selecting and breeding the best individuals in a _population_, replacing the worst fitness measured agent with the resulting child, populations can lose diversity and eventually converge around a single _type_. However, this may not be the optimum solution and once converged, populations cannot adapt well to a dynamic fast-changing environment [7]. To maintain diversity additional methods are needed to allow potential new mutations to flourish such as _speciation_ or by only comparing fitness scores of individuals that have existed for a minimum set amount of time (see [[Neuroevolution]], NEAT, Application to games).
***

## Sources
* [1] J. F. Yeh, P. H. Su, S. H. Huang, and T. C. Chiang, “Snake
game ai: Movement rating functions and evolutionary algorithm-based
optimization,” in 2016 Conference on Technologies and Applications of
Artificial Intelligence (TAAI), Nov 2016, pp. 256–261.
* [2] M. Gallagher and A. Ryan, “Learning to play pac-man: an evolutionary,
rule-based approach,” in Evolutionary Computation, 2003. CEC ’03. The
2003 Congress on, vol. 4, Dec 2003, pp. 2462–2469 Vol.4
* [3] N. Cole, S. J. Louis, and C. Miles, “Using a genetic algorithm to
tune first-person shooter bots,” in Proceedings of the 2004 Congress on
Evolutionary Computation (IEEE Cat. No.04TH8753), vol. 1, June 2004,
pp. 139–145 Vol.1.
* [4] C. Frankland and N. Pillay, “Evolving game playing strategies for
othello,” in 2015 IEEE Congress on Evolutionary Computation (CEC),
May 2015, pp. 1498–1504.
* [5] L. C. Leong, G. K. Soon, T. T. Guan, C. K. On, R. Alfred, and
P. Anthony, “Self-synthesized controllers for tower defense game using
genetic programming,” in 2013 IEEE International Conference on
Control System, Computing and Engineering, Nov 2013, pp. 487–492.
* [6] P. D. Srensen, J. M. Olsen, and S. Risi, “Breeding a diversity of super
mario behaviors through interactive evolution,” in 2016 IEEE Conference
on Computational Intelligence and Games (CIG), Sept 2016, pp. 1–7
* [7] Moriarty, David E., and Risto Miikkulainen. ["Forming neural networks through efficient and adaptive coevolution."](ftp://www.cs.utexas.edu/pub/neural-nets/papers/moriarty.ec98.pdf) Evolutionary Computation 5.4 (1997): 373-399.
* [8] [Game AI Book - Subsection 2.4.2](http://gameaibook.org/book.pdf)<br/>
* [9] D. Corus and P. S. Oliveto, "Standard Steady State Genetic Algorithms Can Hillclimb Faster than Mutation-only Evolutionary Algorithms", 2017, pp 1-1