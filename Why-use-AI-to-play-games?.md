## Brief definition of AI:
Short for Artificial Intelligence, AI in video games is used for interactivity alongside human players to further emphasise the illusion of a living, breathing world by responding and adapting to the player's actions. 

***

Another reason is to provide a challenge to the player. When used to create a challenge, the implementation of the AI is very important. Consider, A [[Minimax]] algorithm that controls a bot in a game of noughts and crosses. Players that face this AI will always either lose or draw. That in this kind of game a [[Minimax]] algorithm will always play the perfect game. This is no fun, it is not a challenge, it is futile. Instead, consider the same AI algorithm but once every so often it will make an imperfect move. Now the player may win occasionally making the game possible but still a challenge. 

Similar to game physics, game AI is a source of behaviour actions within a game. It operates as the interface between the desired behaviour and the technical implementation defining a _design space_ of opportunities and constraints for a representation of a behaviour [1]. How a designer defines the intentional behaviour strongly influences the game. Abstracting the desired behaviour from the technical algorithm places more control into the hands of the designers, away from the sometimes less artistic, pragmatic algorithm-writing mindset of a programmer. AI visual scripting such as [behaviour trees](https://github.com/Falmouth-Games-Academy/comp250-wiki/wiki/Behavior-Trees) can be a very useful tool in this abstraction, as a non technical team member can reasonably easily paper prototype pseudo behaviours from which a programmer can decipher and encode the required algorithms.

***

## Research

The use of AI in games has prompted many new and novel research questions. Deep learning challenges that once peaked at learning to master checkers [3] or Go [4], now have a large pool of scenarios with goal states and negative states to explore. Complex games such as _Starcraft_ [5] have become the new zenith of possible achievement. It is beneficial in research that these games are computer based with all of their rules and limits already encoded. The challenge becomes how to insert and inform an AI into a game and measure its success rather than painstakingly recreate a complex board game or real life scenario.
***

## Why __not__ to use AI to play games?

The game just may not suit it. Some games rely upon a reliably predictable agent behaviour such as stealth or puzzle games. With agents learning in a game it will become unpredictable and potentially unwinnable. The agents may become idiosyncratic, or find a state where they cannot learn at all [2]. Perhaps the complexity of the desired behaviour simply does not warrant it. A background NPC in a role playing game may only have one or two desired behaviours which can be encoded in a far more lightweight way in the character's class script.


***

## Single-player games that don't require an internet connection or local multiplayer.

Many games within the late 1990's and early 2000's required AI to immerse the player within their game world. Before online multiplayer was implemented within games there were primarily story-driven single-player games. Bethesda's game series 'The Elder Scrolls' relied heavily on AI rather than other players due to its lack of local multiplayer within the games up until their release of 'The Elder Scrolls Online'. In order for the player to immerse themselves within a single-player game they often have to feel an emotional connection to NPCs such as companions or quest essential NPCs that may assist the player in various quests, most if not all of these require AI to function in such a way. 

Although not all games that are single-player require AI, many visual novel games don't require any AI within their game because the player merely reads text on their screen and will often choose multiple options following a tree-branch like speech structure.

[1] Mateas, Michael. ["Expressive AI: Games and Artificial Intelligence."](http://steel.lcc.gatech.edu/~mateas/publications/MateasDIGRA2003.pdf) DiGRA Conference. 2003.

[2] Stanley, Kenneth O., Bobby D. Bryant, and Risto Miikkulainen. ["Real-time neuroevolution in the NERO video game."](http://citeseerx.ist.psu.edu/viewdoc/download?doi=10.1.1.93.196&rep=rep1&type=pdf) IEEE transactions on evolutionary computation 9.6 (2005): 653-668.

[3] Schaeffer, Jonathan, et al. ["Checkers is solved."](http://liacs.leidenuniv.nl/~stefanovtp/courses/StudentenSeminarium/Papers/KI/CiS.pdf) science 317.5844 (2007): 1518-1522.

[4] Silver, David, et al. ["Mastering the game of Go with deep neural networks and tree search."](https://pdfs.semanticscholar.org/1740/eb993cc8ca81f1e46ddaadce1f917e8000b5.pdf) nature 529.7587 (2016): 484-489.

[5] Ontanón, Santiago, et al. ["A survey of real-time strategy game ai research and competition in starcraft."](https://hal.archives-ouvertes.fr/file/index/docid/871001/filename/survey.pdf) IEEE Transactions on Computational Intelligence and AI in games 5.4 (2013): 293-311.

