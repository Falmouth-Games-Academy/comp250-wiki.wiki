# **Introduction**
Minimax is a basic adversarial search algorithm for games which can support 2 parties playing against each other, where the core algorithm loops between the 2 players, such as the black and white pieces in a game of chess [1]. The algorithm gains it's name from the way that the players are named, "min" and "max" Thus, from the standpoint of the max player, it tries to maximise its score, whereas min tries to minimise the score of max; hence, the name Minimax.[1] 

The normal application for the Minimax algorithm is ZERO-SUM games, where the lose of one player equals the gain of the other[2], although it can be applied to other types of games, paper 1 describes how it can be applied to the well known game of Pac-Man, even though it's  a single player game, the minimax algorithm can be applied if we "we assume that Pac-Man plays against adversaries (ghosts) who make optimal decisions."[1] and with this, the tree nodes will instead encapsulate information about the game state, such as the position of Pac-Man in relation to the ghosts, and the amount of pellets left till level completion, with the terminal nodes (The ones at the bottom of the tree) will convey the end game state, much like any other tree.  

<p align="center">
  <img width="420" height="523" src="https://qph.fs.quoracdn.net/main-qimg-e264823c6798f7aa740bd874a735f2b2">
  
  <em>A simple Minimax search tree</em>
  
<em>Source:https://qph.fs.quoracdn.net/main-qimg-e264823c6798f7aa740bd874a735f2b2</em>
</p>

# **The Principals**
For each player, all possible moves are explored. For each of the resulting states, all possible moves by the other player are also explored, and so on until all the possible combinations of moves have been explored to the point where the game ends (e.g., with a win, a loss or a draw). The result of this process is the generation of the whole game tree from the root node down to the leaves. The outcome of the game informs the utility function which is applied onto the leaf nodes. The utility function estimates how good the current game configuration is for a player. Then, the algorithm traverses up the search tree to determine what action each player would have taken at any given state by backing-up values from leaves through the branch nodes.[1]

# **Optimisation**
Only very basic games can have the tree be generated in a short period of time, most other games will take a decade. 
One basic optimisation method is to limit the depth of the search tree. This helps because generating the full tree could
take ages.[2]
The Minimax algorithm can be adapted to provide further strategic information, for example returning the branch that results in a win within the fewest possible moves, or a draw in the most possible moves[3].

# **Drawbacks**
One of flaws is that if the game is too complex the answer will always take too long even with a depth limit, with Plessis stating that "The standard Minimax algorithm requires too much processing time to be useful in all but the simplest games"[3] One solution it limit the time for search. If the time runs out choose the best move found until the moment[2]

A big flaw is the limited horizon problem. A game position that appears to be very good might turn out very bad.
This happens because the algorithm wasn’t able to see that a few game moves ahead the adversary will be able to make
a move that will bring him a great outcome. The algorithm missed that fatal move because it was blinded by the depth
limit.[2]

Another inherit flaw of the Minimax algorithm within it's application to games is that created algorithm can only play with as much skill as the original creator of the program, as states Alan Turing way back in 1953 "the better the standard of play required,-The more ingenious the designer"[4]







# **References** 
* [1] Yannakakis, G.N. and Togelius, J., 2017. [Artificial Intelligence and Games. Springer.](http://gameaibook.org/book.pdf)
* [2] Pinto, P., 2002. [Introducing the Min-Max Algorithm.](http://www.progtools.org/games/tutorials/ai_contest/minmax_contest.pdf) Submitted to the AI Depot article contest, pp.1-10.
* [3] du Plessis, M.C., 2009, October. [A hybrid neural network and Minimax algorithm for zero-sum games.](https://dl-acm-org.ezproxy.falmouth.ac.uk/citation.cfm?id=1632158) In Proceedings of the 2009 Annual Research Conference of the South African Institute of Computer Scientists and Information Technologists (pp. 54-59). ACM.
* [4] Turing, A.M., 1953. [Digital computers applied to games. Faster than thought](http://www.turingarchive.org/browse.php/b/7).