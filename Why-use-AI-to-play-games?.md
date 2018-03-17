Short for Artificial Intelligence, AI in video games is used for interactivity alongside human players to further emphasise the illusion of a living, breathing world by responding and adapting to the player's actions. 

Another reason is to provide a challenge to the player. When used to create a challenge, the implementation of the AI is very important. Consider, A [[Minimax]] algorithm that controls a bot in a game of noughts and crosses. Players that face this AI will always either lose or draw. That in this kind of game a [[Minimax]] algorithm will always play the perfect game. This is no fun, it is not a challenge, it is futile. Instead, consider the same AI algorithm but once every so often it will make an imperfect move. Now the player may win occasionally making the game possible but still a challenge. 

Similar to game physics, game AI is a source of behaviour actions within a game. It operates as the interface between the desired behaviour and the technical implementation defining a _design space_ of opportunities and constraints for a representation of a behaviour. [1] How a designer defines the intentional behaviour strongly influences the game. Abstracting the desired behaviour from the technical algorithm places more control into the hands of the designers, away from the sometimes less artistic, pragmatic algorithm-writing mindset of a programmer. AI visual scripting such as [[Behavior Trees]] can be a very useful tool in this abstraction, as a non technical team member can reasonably easily paper prototype pseudo behaviours from which a programmer can decipher and encode the requisite algorithms.

***

## Research

The use of AI in games has prompted many new and novel research questions.
***

## Why not to use AI to play games?

The game just may not suit it. Some games rely upon a reliably predictable agent behaviour such as stealth or puzzle games. With agents learning in a game it will become unpredictable and potentially unwinnable. The agents may become idiosyncratic, or find a state where they cannot learn at all [2].


***

[1] Mateas, Michael. ["Expressive AI: Games and Artificial Intelligence."](http://steel.lcc.gatech.edu/~mateas/publications/MateasDIGRA2003.pdf) DiGRA Conference. 2003.

[2] Stanley, Kenneth O., Bobby D. Bryant, and Risto Miikkulainen. ["Real-time neuroevolution in the NERO video game."](http://citeseerx.ist.psu.edu/viewdoc/download?doi=10.1.1.93.196&rep=rep1&type=pdf) IEEE transactions on evolutionary computation 9.6 (2005): 653-668.