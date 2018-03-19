# **Introduction**
Minimax is a basic adversarial search algorithm for games which can support 2 parties playing against each other, where the core algorithm loops between the 2 players, such as the black and white pieces in a game of chess [1][PG.43]. The algorithm gains it's name from the way that the players are named, "min" and "max" Thus, from the standpoint of the max player, it tries to maximise its score, whereas min tries to minimise the score of max; hence, the name Minimax.[1][PG.43] 

The normal application for the Minimax algorithm is ZERO-SUM games, where the loss of one player equals the gain of the other[2][PG.4]. It can be applied to other types of games, paper[1][PG.66] describes how it can be applied to the well-known game of Pac-Man, even though it's a single player game. The minimax algorithm can be applied if we "we assume that Pac-Man plays against adversaries (ghosts) who make optimal decisions."[1][PG.66]. The tree nodes will instead encapsulate information about the game state, such as the position of Pac-Man in relation to the ghosts, and the number of pellets left until level completion. The terminal nodes (The ones at the bottom of the tree) will convey the endgame state, much like any other tree.  

<p align="center">
  <img width="420" height="523" src="https://qph.fs.quoracdn.net/main-qimg-e264823c6798f7aa740bd874a735f2b2">
  
  <em>A simple Minimax search tree</em>
  
<em>Source:https://qph.fs.quoracdn.net/main-qimg-e264823c6798f7aa740bd874a735f2b2</em>
</p>

# **The Principals**
For each player, all possible moves are explored. For each of the resulting states, all possible moves by the other player are also explored, and so on until all the possible combinations of moves have been explored to the point where the game ends (e.g., with a win, a loss or a draw). The result of this process is the generation of the whole game tree from the root node down to the leaves. The outcome of the game informs the utility function which is applied to the leaf nodes. The utility function estimates how good the current game configuration is for a player. Then, "the algorithm traverses up the search tree to determine what action each player would have taken at any given state by backing-up values from leaves through the branch nodes".[1][PG.65]

# **Optimisation and Considerations**
Only very basic games can have the tree be generated in a short period of time, most other games will take a decade. 
One basic optimisation method is to limit the depth of the search tree. This helps because generating the full tree could
take a long time.[2][PG.3]
The Minimax algorithm can be adapted to provide further strategic information, for example returning the branch that results in a win within the fewest possible moves, or a draw in the possible moves[3].

Minimax can be further adapted to provide important information, for example, the algorithm can be expanded to return the branch that will terminate in a win state[3][PG.1], this technique could be used to create an AI that can always play a perfect game, for example, with the earlier mention of how Minimax can be applied to Pac-Man in paper 1, the tree nodes would be assessed as to how the level could be completed in the quickest way possible taking into account factors such as the location of the pills and how they can be collected in the most efficient way, but this could possibly be adapted further, as I'll discuss next. 

One consideration that could have to be made is about the way the in which the players take turns to play the game the algorithm is applied to, games such as Checkers and Chess mentioned in Source 1, the players always take turns one after the other, never deviating from this pattern, while in games such as Bridge, the winner of the previous turn, plays first the next turn[6][PG.221]. So to adapt to this, the algorithm could be modified to have a winner function, to notify which player won that turn, which would let the algorithm know if it needs to wait for the other player to make a turn or run through the tree again; this kind of modification would also come in handy with the Pac-Man example above, with the changes such as the location of the ghosts would have to be taken into account, as if they were updated on the fly rather than having to create nodes for every different state, it would take a lot less time.  


# **Drawbacks and Limitations**
One of the flaws is that if the game is too complex the answer it will always take too long even with a depth limit, with Plessis stating that "The standard Minimax algorithm requires too much processing time to be useful in all but the simplest games"[3][PG.1]. One solution is to limit the time of the search. If the time runs out to choose the current best move found.[2][PG.4]  Utilising the algorithm only towards the end of a game when the number of branching trees becomes limited, is an approach often used. It is however limited, as the beginning of the game is not being perfectly computed the damage may already be done. Minimaxing in conjunction with other approaches has proven to be a success such as examples found in[5]. In these cases, they use a simplified minimax which averages values during backpropagation to get rough success rates for a given play. This is by no means perfect, instead of getting a route to success they get the route with the best minimax value built from values evaluated on lower subtrees. They then use this value (if it's not a terminal state) to act as a heuristic for their solver which implements a [[Monte Carlo Tree Search]] algorithm.

Although utilising the depth limit makes the algorithm usable in game applications, the limited horizon could make moves that seem very good could turn very bad further down the tree, which could allow the opponent to pull out a win. So in regards to the depth limit, it really is up to the developer to balance the depth limit with how long they find it is acceptable for the algorithm to take to come to a conclusion, which again really depends on the program they are utilising it in. 

Another inherent flaw of the Minimax algorithm within it's application to games is that created algorithm can only play with as much skill as the original creator of the program, as states Alan Turing way back in 1953 "the better the standard of play required,-The more ingenious the designer"[4][PG.2]. This statement is false in games where the computer has enough time to compute all possible outcomes and it's a Zero-sum game. This can be seen in a game of noughts and crosses. A minimax algorithm for noughts and crosses will ALWAYS play the perfect game provided it has no hard coded limitations. When a minimax algorithm is supplemented with heuristics by the designer, then we see algorithm limited by the designer's knowledge. A heuristic is a hardcoded rule which "helps" the algorithm come to a quicker solution. 







# **References** 
* [1] Yannakakis, G.N. and Togelius, J., 2017. [Artificial Intelligence and Games. Springer.](http://gameaibook.org/book.pdf)
* [2] Pinto, P., 2002. [Introducing the Min-Max Algorithm.](http://www.progtools.org/games/tutorials/ai_contest/minmax_contest.pdf) Submitted to the AI Depot article contest, pp.1-10.
* [3] du Plessis, M.C., 2009, October. [A hybrid neural network and Minimax algorithm for zero-sum games.](https://dl-acm-org.ezproxy.falmouth.ac.uk/citation.cfm?id=1632158) In Proceedings of the 2009 Annual Research Conference of the South African Institute of Computer Scientists and Information Technologists (pp. 54-59). ACM.
* [4] Turing, A.M., 1953. [Digital computers applied to games. Faster than thought](http://www.turingarchive.org/browse.php/b/7).
* [5] M. Lanctot, M. H. M. Winands, T. Pepels and N. R. Sturtevant, "Monte Carlo Tree Search with heuristic evaluations using implicit minimax backups," 2014 IEEE Conference on Computational Intelligence and Games, Dortmund, 2014, pp. 1-8.
* [6] Russell, S.J., Norvig, P., Canny, J.F., Malik, J.M. and Edwards, D.D., 2003. Artificial intelligence: a modern approach (Vol. 2, No. 9). Upper Saddle River: Prentice hall.