_Note: bare-boned article created by Louis for note-taking whilst learning about Monte Carlo_

# Overview
The K-armed bandit problem is described in [1]. It is a problem wherein the agent must make one of several choices. Upon making a choice, a numerical reward is given based on a [[stationary probability distribution]] (?). The goal is to maximise the total reward gained over a certain period. This requires an awareness of the probabilities at play, which may initially seem random.

# Applications in Monte-Carlo
The problem partly inspired Rémi Coulom's approach to [[Monte-Carlo Tree Search]] [2], as the probability of a developing plan being best plan is not zero; even if it seems, so far, like a bad idea.

For example, in an FPS, an AI agent has considered two developing choices in their plans: capture the enemy spawn point (guarded by two enemy troops), or go jump off a cliff. In certain algorithms, the "jump off a cliff" decision will be pruned from a decision tree, due to encountering the extremely unfavourable state of being dead.

However, a smart agent will evaluate this idea further despite the odds. The evaluation reveals that their respawn point is being camped by 12 rookie troops, and killing these troops would yield a higher score than capturing the original objective. A further evaluation of this initially unpromising plan might reveal that killing these troops will force them to reappear at their spawn point, leading to a final battle that will amass a bigger total score for the AI.

# References
[1] Reinforcement Learning (http://incompleteideas.net/book/bookdraft2017nov5.pdf)
[2] Efficient Selectivity and Backup Operators in Monte-Carlo Tree Search