## **Introduction**
There are many considerations that developers must take into account when creating games. Most importantly, ones that affect or contribute to the "flow" of the game. With the first of which, as noted Sean Baron, is that games need "concrete goals with manageable rules."[1] With the flow of the game breaking down if the player doesn't know the rules of the game.

## Leveraging AI as a Design Tool  
It's easy to think of an AI agent as the enemy or companion in a game, however they can also have a great use during the development cycle of a game. In terms of computational creativity this is still a quite new field of research but one interesting application of this research is the application of AI agents to assist in optimising the skill-depth of a game [6].

## Using AI to Complement the Game Experience
AI should be used to support the experience of the game, and avoid breaking flow and immersion. This could mean adding  depth, challenge (in the case of enemies), humor, or aid the player in traversing through the game. If the AI doesn't fit into the game, which could mean being too complex in comparison to the rest of the game, it can break immersion for the player and detract from the experience. On the other hand, AI could hinder the progress for the player such as a "perfect" fps bot which headshots the player every time [5].

Making the AI behave more like a human can also improve both how well the AI operates, and how immersive the experience is for the player. As described in source [8], in the context of a racing game, human players constantly make small adjustments to the car while they are driving, such as steering and throttle inputs to keep the car within the limits of the track, and thus the AI should also mimic these small inputs as they both can improve how well they'll perform the in the race and look much more realisitic to the human players. 

## **Characteristics**

When deciding what kind of AI we want to implement in our game we to have a thorough understanding of the characteristics of both the game and the algorithms we could potentially use. With these in mind, we can easily determine the most effective algorithm for each scenario. In many games the AI you will require must behave as a human player would. Often the best technique for this is to use a [[Supervised Learning]] technique, using past player data to allow the agent to learn how to play like a human player. <br/><br/>


## Player Count
The player count is a simple yet highly useful characteristic to look at, as this can instantly exclude certain algorithms. Various algorithms can be super useful or relatively unusable depending on player count[2].

* **Single player** games work very well with standard single agent tree search algorithms such as breadth-first, depth-first and A*. This is because the state of the game is always determined by the actions of a single player and therefore it is very easy to work around them.
* **Two Player Zero-Sum** games have only two players where the success of player A is always at the expense of player B and vice versa. The sum of all player scores in a zero-sum game is always equal to zero[4]. Both players don't know what actions the other player will take, however, if they act under the assumption that they will do anything they can to win or tie, they suddenly become very predictable. The [[Minimax]] algorithm is incredibly useful here and can compete against even professional level players.
* **Multiplayer** most commonly treat the game as if it were a single player game but have systems in place to do this for each and every player. This is even easier if the multiple players are always against each other as they can use Observed or random behaviour models.

## Process for Creating AI for Games
In the case of AI replacing a human opponent, watch how people play the game and base behaviours off of this. Implement the most simple form of the AI, this applies to any AI. Since the behaviour of the AI is based purely on the perception of the player of the game, complex behaviours can be perceived even in simple implementations. Starting off too complex can result in these perceived complex behaviours being coded out. Once you've got this footing, fix anything that breaks the immersion and then iterate from there [5]. In many cases game designers will cheat and create an illusion of intelligence. Players will perceive an NPC to be intelligent although the code controlling it is very simple. [2]

Another way to create AI for games is to create an agent that contains a function that has learnt in a supervised manner. This is useful as it creates an agent that exhibits far fewer unexpected or completely unpredictable behaviors [7], which helps to maintain the players immersion. The [[Supervised Learning]] page contains more information on how an agent can learn in a supervised manner.

## Engine Considerations
As with any programming task, the restrictions that the engine and the target architecture must be taken into account, and using less demanding functions may improve the performance of the game, which in turn can better the players experience. One example of this is Source [9], the point of this paper was to show off their techniques for implementing an AI system that was both, inexpensive and emulated human behaviour well, the most stand out technique they used to cut down on the demands of the system was to not implement "explicit path planning" but rather use "attractors", where the AI pawns are attracted to places on the map such as door ways, which give them a similar amount of locomotion to that of an AI system equipped with a more advance path finding technique, for a lot less computing power.   

## **References** 
* [1] Baron, S., 2012. Cognitive flow: the psychology of great game design. Gamasutra-The Art & Business of Making Games.
* [2] [Game AI Book 3.2](http://gameaibook.org/book.pdf)
* [3] [Artificial Intelligence in Game Design](http://ai-depot.com/GameAI/Design.html)
* [4] [BACHARACH, M., 1989. Zero-sum Games. Game Theory, p.253.](https://books.google.co.uk/books?hl=en&lr=&id=utivCwAAQBAJ&oi=fnd&pg=PA253&ots=R05hjyB4ZW&sig=H7Pn8AR8SooI46OsypZEzATm-gA#v=onepage&q&f=false)
* [5] [Less is More: Designing Awesome AI for Games - Kimberly Voll GDC Talk](https://youtu.be/1xWg54mdQos)
* [6] [Evolving Game Skill-Depth using General Video Game AI Agents](https://arxiv.org/pdf/1703.06275.pdf)
* [7] Miyashita, S., Lian, X., Zeng, X., Matsubara, T. and Uehara, K., 2017, June. Developing game AI agent behaving like human by mixing reinforcement learning and supervised learning. In Software Engineering, Artificial Intelligence, Networking and Parallel/Distributed Computing (SNPD), 2017 18th IEEE/ACIS International Conference on (pp. 489-494). IEEE.
* [8] Chan, M.T., Chan, C. and Gelowitz, C., 2016, August. [Development of a cognitive vehicle system for simulation of driving behavior. In Cognitive Informatics & Cognitive Computing](http://ieeexplore.ieee.org.ezproxy.falmouth.ac.uk/document/7862065/) (ICCI* CC), 2016 IEEE 15th International Conference on (pp. 383-387). IEEE.
* [9] Khoo, A. and Zubek, R., 2002. Applying inexpensive AI techniques to computer games. IEEE Intelligent Systems, 17(4), pp.48-53.