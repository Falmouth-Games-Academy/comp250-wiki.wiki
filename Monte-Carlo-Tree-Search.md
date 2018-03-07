# Monte Carlo Tree Search (MCTS)
## How it works / what it is!  
MCTS is a heuristic search algorithm, the heuristic being how many times have I won in this particular branch.  
You can also give the algorithm domain-specific information things like an expert human player would always do this move and this will be added to the heuristic calculation for that specific branch, even if that information turns out to be bad the more simulations are run the less valuable the domain-specific information gets.(See youtube video below where he goes deep into the maths and explains this.)  
There are four stages to the algorithm Selection, Expansion, Simulation, and Backpropagation.  
During Selection you go down from the root node with a high likely hood picking nodes that have a high chance of you winning, reaching a leaf node that has not been played yet.  
From that leaf node, new nodes are expanded.  
And from there a Simulation is run until the end of the game picking moves at random or pseudo-random.
At the end of the simulation, the result of the game is backpropagated up the tree and the whole thing is done again.

This algorithm is best used for games with a high branching factor so the number of moves that can be made from one position. It can also be used for games with imperfect information like Poker or Battleship.

[Heres a video on youtube going into depth on MCTS](https://www.youtube.com/watch?v=hmQogtp6-fs)  
![img](https://upload.wikimedia.org/wikipedia/commons/thumb/6/62/MCTS_%28English%29_-_Updated_2017-11-19.svg/808px-MCTS_%28English%29_-_Updated_2017-11-19.svg.png)

## Uses
The most notable use of the algorithm has been with the recent AlphaGo AI where it beat the best GO player  
[Artificial intelligence: Google's AlphaGo beats Go master Lee Se-dol](http://www.bbc.co.uk/news/technology-35785875)  
It was also used by Creative Assembly campaign AI in their game "TOTAL WAR: ROME II"  
[Monte-Carlo Tree Search in TOTAL WAR: ROME II’s Campaign AI](http://aigamedev.com/open/coverage/mcts-rome-ii/)  
Here is a paper adding the algorithm to Ms Pac man  
[Real-Time Monte Carlo Tree Search in Ms Pac-Man](http://ieeexplore.ieee.org/document/6731713/?reload=true)

### Referances
[1] Memory bounded Monte Carlo Tree Search. http://metamakersinstitute.com/home/wp-content/uploads/2016/10/powley_aiide17.pdf  
[2] Emergent bluffing and inference with Monte Carlo Tree Search. http://nemog.org/sites/default/files/TCIAIG-Player%20Preference%20and%20Style%20in%20a%20Leading%20Mobile%20Card%20Game.pdf  
