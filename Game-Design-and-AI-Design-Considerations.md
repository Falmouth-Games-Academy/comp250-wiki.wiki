# Overview
Choosing effective AI methods for a game is largely determined by the characteristics of the game and the characteristics of the AI algorithms you wish to design. These two aspects need to be considered independently of one another. 

# Game Characteristics
## Number of players
### Single-player Games
### One-and-a-half-player Games
### Two-player Games
### Multi-player Games

## Stochasticity
Some games are purely deterministic, each state is predetermined by the last state. Other games are stochastic however, in that some of what happens is random and cannot be practically predicted. The stochasticity in games varies from completely deterministic as in Chess to games such as Roulette which are largely based on stochastic random outcomes. These random elements mean that player actions don't necessarily determine the outcome of the playthrough of a game and several playthroughs where the player took the exact same actions may not lead to the same outcomes. This can lead to problems when designing AI algorithms. Standard [[Tree Search]] algorithms for example require modifications to account for this uncertainty and this will generally lead to a programmer having to design much more complex algorithms with more computational requirements.

## Observability

## Time Granularity

# Characteristics of AI Algorithm Design


