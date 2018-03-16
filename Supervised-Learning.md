# Supervised Learning

Supervised learning is the "_algorithmic process of approximating the underlying_
 _function between labelled data and their corresponding attributes or features_" [1].

Supervised learning involves taking a set of data and linking them to a certain object or attribute, then observing the outcome and adjusting there method based on the result. A method evident in all living organisms when interacting with their environment [4]. It is critical, therefore, that supervised learning requires a set of labelled training examples. A common example of these training examples is the use of fruit or other multiple kinds of labelled data, where the machine is given the features or attributes of an object. The machine then 'learns' to classify the two different fruit by seeing a number of fruit with their attributes and corresponding names. It should then, in theory, be able to see unknown fruit and be able to categorise it's name based on its attributes as either of the two learnt fruit [1].

### Generalisation

Generalisation is the idea that rather than creating an AI agent that merely uses input and output pairs to learn unseen pairs of data, supervised learning should create an agent that has a function to predict and/or approximate the relationship between new unseen pairs of data[1]. 

## Supervised Learning in Computer Game AI

Supervised learning can create a very 'life-like' AI agent in games. That is to say that they will exhibit far fewer 'odd' or unnatural behaviours than agents who have learnt in different ways. This is because they often learn from data created by human players as they play the game [2]. This may appear as life-like behaviour to the designer of the program. Some authors argue that true life-like AI agents should not have designer inputs, instead should learn from stimuli provided by the environment when acted upon by the agent[4]. An example of an input-output pair for an FPS game would be:

 _**(Health, PlayerHealth, myDamage, PlayerDamage) --- (Behaviour (Shoot, Flee))**_

This would allow the agent to take into account the players health, it's own current health and the damage per attack of both, and then allow the agent to decide it's future course of action based on it's past experience of both choices.









### References

[1] Yannakakis, G.N. and Togelius, J., 2017. Artificial Intelligence and Games. Springer.

[2] Miyashita, S., Lian, X., Zeng, X., Matsubara, T. and Uehara, K., 2017, June. Developing game AI agent behaving like human by mixing reinforcement learning and supervised learning. In Software Engineering, Artificial Intelligence, Networking and Parallel/Distributed Computing (SNPD), 2017 18th IEEE/ACIS International Conference on (pp. 489-494). IEEE.

[3] Christopher, M.B., 2016. PATTERN RECOGNITION AND MACHINE LEARNING. Springer-Verlag New York.

[4]F. L. Lewis and D. Vrabie, "Reinforcement learning and adaptive dynamic programming for feedback control," in IEEE Circuits and Systems Magazine, vol. 9, no. 3, pp. 32-50, Third Quarter 2009.