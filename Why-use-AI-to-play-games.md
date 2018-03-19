## Brief definition of AI:
Short for Artificial Intelligence, AI in video games is used for interactivity alongside human players to further emphasise the illusion of a living, breathing world by responding and adapting to the player's actions. 

***

One reason for AI is to provide a challenge to the player. When used to create a challenge, the implementation of the AI is very important. Consider, A [[Minimax]] algorithm that controls a bot in a game of noughts and crosses. Players that face this AI will always either lose or draw. That in this kind of game a [[Minimax]] algorithm will always play the perfect game. This is no fun, it is not a challenge, it is futile. Instead, consider the same AI algorithm but once every so often it will make an imperfect move. Now the player may win occasionally making the game possible but still a challenge. 

Similar to game physics, game AI is a source of behaviour actions within a game. It operates as the interface between the desired behaviour and the technical implementation defining a _design space_ of opportunities and constraints for a representation of a behaviour [1]. How a designer defines the intentional behaviour strongly influences the game. Abstracting the desired behaviour from the technical algorithm places more control into the hands of the designers, away from the sometimes less artistic, pragmatic algorithm-writing mindset of a programmer. AI visual scripting such as [behaviour trees](https://github.com/Falmouth-Games-Academy/comp250-wiki/wiki/Behavior-Trees) can be a very useful tool in this abstraction, as a non technical team member can reasonably easily paper prototype pseudo behaviours from which a programmer can decipher and encode the required algorithms.

***

## Examples

To better understand the role of AI in games, we can consider cases where AI has been used effectively or perhaps not so.

### Companion AI
Companion AI is regularly used in games as a NPC sidekick. Usually the companion's behaviour should reflect the player's actions; moving stealthily when the player does, or helping out in a battle etc. A good companion AI must be carefully balanced so as to actually feel impactful to the gameplay, but not to actually play it for you. Often in these games the successful integration of a convincing AI is pivotal to the game's credibility, overriding any graphical prowess or engaging storyline.

[The last of us](http://www.thelastofus.playstation.com/) Ellie provides a convincing AI companion ducking into cover and fleeing when necessary. A really good GDC talk by Naughty dog detailing the design process and technical details can be found [here](https://www.gdcvault.com/play/1020364/Ellie-Buddy-AI-in-The).

[Skyrim](https://elderscrolls.bethesda.net/skyrim/) and similarly [Fallout](https://fallout.bethesda.net/) despite clearly having complex behaviour trees has been criticised for its companion AI, rushing into battle when the player is trying to be stealthy, challenging overly powerful enemies facing near certain death, but mostly through poor pathfinding - sometimes killing the character involved.

[Bioshock Infinite](https://bioshockinfinite.ghoststorygames.com/the-game): As seen in the game for a companion called "Elizabeth". In addition to leading and following the player, she was designed to immerse in other ways such as throwing useful items at the player, finding cover, reacting to the environment, etc.

### Enemy AI
An Enemy AI similarly requires careful balancing. It is obvious to state that a more efficient enemy will make the game harder, but there are many other options to consider. Should the enemy learn from the player to better fight them later, or how quickly should an enemy react to a player's input etc? Often an AI director is employed to pass the AI particular information as it needs it.

[Alien: isolation](http://www.alienisolation.com/) supposedly uses the behaviour director system which continuously keeps track of the player and passes information to the behaviour tree blackboard. It has been received very well and is better explained in this [PCGamesN developer interview](https://www.pcgamesn.com/interview-creative-assembly-alien-isolations-terrifying-alien-ai), or [this Kotaku article](https://kotaku.com/alien-isolations-artificial-intelligence-was-good-too-1714227179), or [even this Kotaku article](https://kotaku.com/how-the-alien-in-alien-isolation-works-1585594283).

What differentiates [DOOM (2016)](https://doom.com/en-us/) AI from other common AI is that the actual characters feel alive through animation. Jake Campbell AI developer at ID software gave a great [GDC talk](https://www.youtube.com/watch?v=3lO1q8mQrrg) going into depth on the way AI directly affects the animation of the characters. This shows that everything in Enemy AI isn't just about its Intelligence, but also its manuerisms. If the enemy has preset static animations its going to feel less realistic, compared to it reacting to being shot in the leg or arm or you moving out of the way and it turning its head to face you.

### Tutorial AI
This kind of AI can be used to control how and when the player receives tutorial help. For example, if the player can't pass a particular obstacle, a tooltip or voice line might activate to help the player overcome the obstacle. Using AI in this way can reduce the amount of tutorial help given to players who don't need it. Another example could be if the player is lost and hasn't been going the right way, an indicator might appear to show them which way they're meant to be headed. 

***

## Research avenues

The use of AI in games has prompted many new and novel research questions. Deep learning challenges that once peaked at learning to master checkers [3] or Go [4], now have a large pool of scenarios with goal states and negative states to explore. Complex games such as _Starcraft_ [5] have become the new zenith of possible achievement. It is beneficial in research that these games are computer based with all of their rules and limits already encoded. The challenge becomes how to insert and inform an AI into a game and measure its success rather than painstakingly recreate a complex board game or real life scenario.

***

## Why use AI to play games?
The literal meaning of the title describes an AI component as the player of a game, using the controls and responding to the results. 

Video games can be an ideal testing pool of many varied topologies. Complex enough that an AI can learn and yield meaningful results, yet simple enough to be represented by a small discrete action space. With a possible second player to explore multi-agent learning, and the ability to run at speeds many thousand of frames per second, AI processes can be trained with little domain-specific knowledge to outperform human players on many games [9].

A fascinating idea is that an AI could discover new ways of playing an established game. When AlphaGo played Lee Sodel (one of the world's best Go players) in the Deep-Mind Challenge, it played a move that no one recognised but was later described as "So beautiful" [10]. AlphaGo went on to win that game. With such an ancient game, it is not unreasonable to assume that all relevant moves have been discovered, but AlphaGo shows us that AI can discover new ways to play that can surprise us.

In the popular real time strategy game [Starcraft 2](https://starcraft2.com/en-gb/) a player built a genetic algorithm (see [[Evolutionary algorithms]]) to find the optimal build order. A build order refers to the exact opening steps you take early in the game that best supports the strategy you are trying to conduct. Using a genetic algorithm to play the game it found efficient ways of reaching certain objectives that players had not discovered before. The build orders discovered by this algorithm were posted online and created some controversy as players who used these in games gained an advantage. [12]

AI playing games could also be used regarding testing and quality assurance, systematically trying every possible play far faster than a human player could. However environmental anomalies require a form of computer vision technology to recognise [11], and despite sophisticated pattern detection capabilities, humans are far better at grading what is fun and entertaining.

In racing games genetic algorithms (see [[Evolutionary algorithms]]) are often used for finding the optimal racing line. In many of these games the player is given the option to show the racing line so that they can learn the track. Using an AI to learn the optimal racing line is much more efficient than using humans. [13]

***

## Why __not__ to use AI in games?

The game just may not suit it. Some games rely upon a reliably predictable agent behaviour such as stealth or puzzle games. With agents learning in a game it will become unpredictable and potentially unwinnable. The agents may become idiosyncratic, or find a state where they cannot learn at all [2]. Perhaps the complexity of the desired behaviour simply does not warrant it. A background NPC in a role playing game may only have one or two desired behaviours which can be encoded in a far more lightweight way in the character's class script.


***

## Single-player games that don't require an internet connection or local multiplayer.

Most games from the late 1970's and early 2000's required AI to immerse the player within their game world. Before online multiplayer was implemented within games there were primarily story-driven single-player, or adcade games. DOOM was played by an estimated 15–20 million people[6], it is also prime example of a game that relied on AI to immerse the player within the game world and to give them an objective throughout the game, fight through hordes of invading demons from Hell. Due to there being no local multiplayer or internet connection the player had to use their fast reaction times to dodge incoming grenades and fire from the enemy AI that would actively seek out the player throughout the level. 

***

## Reward and/or experience
AI can be tuned to enhance a player's immersion and/or to greatly reward them, creating varying experiences. However, it has to be done in a believable and calculated way to avoid having players fight perfect or crippled opponents, e.g. rather than having an enemy simply leave cover at random, consider having them leave cover depending on the player's proximity to them. [7] As a result, implementing imperfect AI is more challenging but provides the player bigger satisfaction and reward.

## Providing scalable training for new players
Games such as Overwatch [8] recommend new players play against AI opponents before diving into real player games. This is because there is more control over the difficulty of a match as opposed to matching up the player to other humans online. Games can be made considerably easier for new players than online games. This also provides a place for new players to practice without causing frustration for other users.

***

## Player AI
AI in games can either be player or non-player, non-player AI refers to AI that does not do what the player does. For example a companion like Elizabeth in [Bioshock Infinite](https://bioshockinfinite.ghoststorygames.com/the-game) is non-player AI, whereas, a [[Minimax]] algorithm that controls a bot in a game of noughts and crosses is player AI. Games are often used as "testbeds" to test the performance of AI. An example of this is [AlphaGo](https://deepmind.com/research/alphago/) an AI program capable of beating the world champion in the game Go, this is achieved through [[Supervised Learning]]. In addition to player AI thats sole purpose is to win, there is also experience based player AI which is tweaked to give the player a chance without making it too easy so they still have a sense of pride and accomplishment.

## Sources

[1] Mateas, Michael. ["Expressive AI: Games and Artificial Intelligence."](http://steel.lcc.gatech.edu/~mateas/publications/MateasDIGRA2003.pdf) DiGRA Conference. 2003.

[2] Stanley, Kenneth O., Bobby D. Bryant, and Risto Miikkulainen. ["Real-time neuroevolution in the NERO video game."](http://citeseerx.ist.psu.edu/viewdoc/download?doi=10.1.1.93.196&rep=rep1&type=pdf) IEEE transactions on evolutionary computation 9.6 (2005): 653-668.

[3] Schaeffer, Jonathan, et al. ["Checkers is solved."](http://liacs.leidenuniv.nl/~stefanovtp/courses/StudentenSeminarium/Papers/KI/CiS.pdf) science 317.5844 (2007): 1518-1522.

[4] Silver, David, et al. ["Mastering the game of Go with deep neural networks and tree search."](https://pdfs.semanticscholar.org/1740/eb993cc8ca81f1e46ddaadce1f917e8000b5.pdf) nature 529.7587 (2016): 484-489.

[5] Ontanón, Santiago, et al. ["A survey of real-time strategy game ai research and competition in starcraft."](https://hal.archives-ouvertes.fr/file/index/docid/871001/filename/survey.pdf) IEEE Transactions on Computational Intelligence and AI in games 5.4 (2013): 293-311.

[6] ["Networking and Online Games: Understanding and Engineering Multiplayer Internet Games"](https://books.google.co.uk/books?id=znUoeG5ulvQC&lpg=PA14&dq=doom+copies+sold&pg=PA14&redir_esc=y#v=onepage&q=doom%20copies%20sold&f=false)

[7] ["Intelligent Mistakes: How to Incorporate Stupidity Into Your AI Code"](https://www.gamasutra.com/view/feature/132339/intelligent_mistakes_how_to_.php?print=1)

[8] Blizzard Entertainment 2016, Overwatch, video game, PlayStation 4, Xbox One, Windows

[9] Hausknecht, Matthew, et al. ["A neuroevolution approach to general atari game playing."](http://citeseerx.ist.psu.edu/viewdoc/download?doi=10.1.1.494.7479&rep=rep1&type=pdf) IEEE Transactions on Computational Intelligence and AI in Games 6.4 (2014): 355-366.

[10] Booch, Grady. ["It Is Cold. And Lonely."](http://ieeexplore.ieee.org.ezproxy.falmouth.ac.uk/document/7458768/#full-text-section) IEEE Software 33.3 (2016): 7-9.

[11] Nantes, Alfredo, Ross Brown, and Frederic Maire. ["A Framework for the Semi-Automatic Testing of Video Games."](http://www.aaai.org/Papers/AIIDE/2008/AIIDE08-033.pdf) AIIDE. 2008.

[12] ["Using genetic algorithms to find Starcraft 2 build orders"](http://lbrandy.com/blog/2010/11/using-genetic-algorithms-to-find-starcraft-2-build-orders/)

[13] L. Cardamone, D. Loiacono, P. L. Lanzi, and A. P. Bardelli, [“Searching for the
optimal racing line using genetic algorithms”](http://ieeexplore.ieee.org.ezproxy.falmouth.ac.uk/document/5593330/) in Proceedings of the 2010 IEEE Conference on Computational Intelligence and Games, Aug 2010, pp. 388–394
