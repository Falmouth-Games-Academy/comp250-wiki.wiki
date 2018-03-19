# Definition

Reinforcement learning (RL) is a machine learning strategy that is meant to emulate the way humans and animals learn. Where a decision made results with either a positive or negative reward[1]. In other approaches, one often sees heuristics. These help the AI establish a scale to define what is good and bad behaviour. In reinforcement learning, examples of the right behaviour are not present, instead, the training signals for good and bad behaviours are received from the environment[2]. 

# Similarities
Reinforcement learning IS a machine learning strategy and its outcomes may seem similar to other strategies like supervised learning and unsupervised learning. Reinforcement learning emulates the way animals and humans evolved. The agent is given the ability to interact and receive stimuli to and from an environment. Unlike the aforementioned techniques, the agent can only base the successfulness of their action(s) by the response of their environment[3].

# Implementation
Agents have a directive, a goal. This allows them to perceive what is a successful response and what is not. Actions that produce a response that is deemed positive should be remembered so that they can be performed again. Some implementations of reinforcement learning quantify the actions based on their optimisation. Optimal based reinforcement learning mimics the way some organisms behave by trying to fulfil their directives in the least resource intensive manner. When talking about RL it is traditionally assumed the algorithm is always trying to be optimal. Traditional reinforcement Learning algorithms are normally slow and have poor scalability[5]. Through the use of other techniques such as prioritised sweeping (where it uses previous states and rewards to guide the exploration of new space)[6] we can increase the speed of computation, usually at the cost of precision. Researchers also use Dynamic Programming whereby optimal solutions to previously encountered problems are stored. When the AI comes across a repeat problem they will use the previously found solution. This means no repeat computation will be required. 


# Markov decision processes(MDPs)
Within the research field of RL, the theory of Markov decision processes frequently appears. An MDP is a stochastic decision process where the cost of transition to the decision maker is only dependent on the state of the system and the action of the decision maker (RL algorithm)[7].


# Limitations
The behaviour of the agents created by RL is unpredictable. This limits RL as a tool to use in games. Game AI tends to be more structured so as to give the player set difficulty levels. Deciding how to reward the learning AI is pivotal. Providing positive stimuli for the creation of content that defeats the player will inevitably end up with impossible to complete content. On the reverse side providing rewards for solutions that the player can solve will have the exact opposite outcome. 



# References
[1]Richard S. Sutton and Andrew G. Barto. Reinforcement learning: An introduction. MIT
Press, 1998.

[2] Yannakakis, G.N. and Togelius, J., 2017. Artificial Intelligence and Games. Springer

[3]F. L. Lewis and D. Vrabie, "Reinforcement learning and adaptive dynamic programming for feedback control," in IEEE Circuits and Systems Magazine, vol. 9, no. 3, pp. 32-50, Third Quarter 2009.

[4] Szita, István. "Reinforcement learning in games." Reinforcement Learning. Springer, Berlin, Heidelberg, 2012. 539-577.

[5] A. Laskov, “Level generation system for platform games based on a reinforcement learning approach,” MSc Thesis, School of Informatics The University of Edinburgh, 2009

[6] Moore, A. W., & Atkeson, C. G. (1993). Prioritized sweeping: Reinforcement learning with less data and less time. Machine learning, 13(1), 103-130.

[7]Puterman, Martin L. "Markov decision processes." Handbooks in operations research and management science 2 (1990): 331-434.