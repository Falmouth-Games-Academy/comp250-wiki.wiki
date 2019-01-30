_WIP article. This may not necessarily be as amazing as the final version. However, it may also in several ways be more amazing than the final version, as it can get away with various academically inappropriate writing styles, puns and fun adventures._

# Overview
The Monte-Carlo Tree Search, commonly abbreviated MCTS, is a hot new family of AI algorithms. It combines state-of-the-art precision tree searching with wild random guesses [1].

MCTS became the hot new thing after being proposed by Rémi Coulomb in 2006, in his application of an AI designed to become the next top speedrunner of the hot new Chinese computer game, Go (~1000-2000BC). [citation needed] [3]

However, its inspirations in random sampling may be traceable back to the 1940's [2].

# Method
The technique involves four main steps corresponding roughly to the average programming student experience

1. Find a good idea
2. Append random ideas to the best idea I thought I had
3. Play out the ideas in my imagination, alone, and check if that solved all my problems
4. Re-evaluate whether that was actually a good idea
5. My collection of ideas is now expanded for my next iteration of programming mistakes

## Selection
Choose a really good idea

## Expansion
Add a lot of really random ideas (actions) to it

## Simulation
Simulate the outcome of the actions chosen, either finding a result, or stopping at a certain point and using an evaluation function.

## Backpropagation
Update the tree based on the result of this simulation/evaluation/imaginary game playing.

# Advantages and disadvantages
Unlike methods such as Minimax, a Monte-Carlo Tree Search does not require an evaluation function to determine the game state, except where the game has ended or the desired goal has been achieved. [1] This makes the method attractive to people who don't know what they're doing and would rather let the computer figure it out.

This also makes the method attractive to problems where the programmer does not _want_ to write an evaluation function; for example, the [[trolley problem|https://en.wikipedia.org/wiki/Trolley_problem]]. In fact, the Monte-Carlo Tree Search could become the go-to solution to the ethics issue prevalent in self-driving cars, where the car and its programmers share the burden of deciding who should be sacrificed in an emergency scenario. It is always worth entertaining the idea that all of the blame should go to that one poor programmer tasked with implementing the rand() function.

The absence of an evaluation function makes it useful for games whose end state is not sensitive to the current state and/or have large number of possibilities - also known as a high [[branching factor]] - however this one doesn't put innocent lives at stake

The use of random plays may also help to diversify the playing decisions, where a more deterministic algorithm may become stuck. [citation needed]

Disadvantages WIP

# References
[1] A Survey of Monte Carlo Tree Search Methods  
[2] MCTS.ai - http://mcts.ai/about/index.html  
[3] Efficient Selectivity and Backup Operators in Monte-Carlo Tree Search