# Q-Learning Reinforcement Learning Algorithm

## What is Q-Learning
Q-Learning is a learning algorithm centered around finding the best possible action based on the current state. It is considered off-policy due to the Q-Learning function learning from actions that are outside the current policy, more specifically the algorithm seeks to learn a policy that maximizes total reward.

## The Q
The 'Q', in Q-Learning stands for quality, in this context quality is the representative value of an action in order to gain future reward.

## Q-Tables
When Q-Learning is executed a table or matrix is created following the shape of `[state,action]`, values are initialized to zero. Values (referred to as Q-Values) are then stored in the Q-Table after each iteration of the algorithm, the table is then used as a reference table for the agent to select the best action for maximum reward.

## Why Q-Learning
Imagine when performing an action, we know the expected reward for each step. This could be considered a 'Cheat Sheet' for the agent, allowing the agent to select the most rewarding action to perform.

Eventually the agent will perform the sequence of actions that generate the greatest possible reward, the strategy to achieve this is outlined as:

