# Reinforcement learning

![](https://www.kdnuggets.com/images/reinforcement-learning-fig1-700.jpg)

* Reinforcement learning can be understood using the concepts of agents, environments, states, actions and rewards.

## Definition
Reinforcement learning (RL) is an area of machine learning concerned with how agents ought to take actions in an environment, as to maximize some notion of cumulative reward. Reinforcement Learning (RL) itself is a machine learning method inspired by behaviorist psychology and in particular,the way humans and animals learn to take decisions via (positive or negative) rewards received by their environment. 

In reinforcement learning, the training signal of the algorithm is provided by the environment based on how an agent is interacting with it. At a particular point in time (**T**),the agent is in a particular state (**S**) and takes an action (**A**) from all the available actions in its current state. As a response, the environment delivers an immediate reward, (**R**). 

It is this continuous interaction between the agent and its environment, that allows the agent to gradually select actions that **maximize its sum of rewards**. 

To elaborate, at each time step, the agent performs an action which leads to a change in the environment state and the agent (possibly) receiving a reward (or penalty) from the environment. 

The goal of the agent is to discover an **optimal policy** (i.e. what actions to do in each state) such that it maximizes the total value of rewards received from the environment in response to its actions. MDP (Markov decision process) is used to describe the agent/ environment interaction settings in a formal way.

MDP generally consists of 4 elements:

**S : Set of states**. At each time step the state of the environment is an element s ∈ S.

**A: Set of actions**. At each time step the agent choses an action a ∈ A to perform.

p(s_{t+1} | s_t, a_t) : **State transition model** that describes how the environment state changes when the user performs an action a depending on the action aand the current state s.

p(r_{t+1} | s_t, a_t) : **Reward model** that describes the real-valued reward value that the agent receives from the environment after performing an action. In MDP the the reward value depends on the current state and the action performed.


The way by which the agent chooses which action to perform is called the **agent policy** which is a function that takes the current environment state to return an action. The policy is often denoted by the symbol 𝛑.

## Policy

A policy is a strategy that the agent follows in selecting actions, given the state it is in. If the function that characterizes the value of each action either exists or is learned, the optimal policy (π∗) can be derived by selecting _the action with the highest value_. The interactions with the environment (as mentioned above) occurs in discrete time steps(t ={0,1,2,...}) and are modeled as a **Markov decision process**(MDP).



![markov decision process](https://image.slidesharecdn.com/rlabeginnerstutorial-12572675628392-phpapp02/95/reinforcement-learning-a-beginners-tutorial-8-728.jpg?cb=1291107031)


