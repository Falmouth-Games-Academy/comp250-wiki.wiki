# **Introduction**
There are many considerations that developers must take into account when creating games. Most importantly, ones that affect or contribute to the "flow" of the game. With the first of which, as noted Sean Baron, is that games need "concrete goals with manageable rules."[1] With the flow of the game breaking down if the player doesn't know the rules of the game.  

# **Characteristics**

When deciding what kind of AI we want to implement in our game we to have a thorough understanding of the characteristics of both the game and the algorithms we could potentially use. With these in mind, we can easily determine the most effective algorithm for each scenario. <br/><br/>

## Player Count
The player count is probably the simplest yet highly useful characteristic to look at, as this can instantly exclude certain algorithms. Various algorithms can be super useful or relatively unusable depending on player count[2].

* **Single player** games work very well with standard single agent tree search algorithms such as breadth-first, depth-first and A*. This is because the state of the game is always determined by the actions of a single player and therefore it is very easy to work around them.
* **Two Player Zero-Sum** games have only two players where the success of player A is always at the expense of player B and vice versa. The sum of all player scores in a zero-sum game is always equal to zero[4]. Both players don't know what actions the other player will take, however, if they act under the assumption that they will do anything they can to win or tie, they suddenly become very predictable. The [[Minimax]] algorithm is incredibly useful here and can compete against even professional level players.
* **Multiplayer** most commonly treat the game as if it were a single player game but have systems in place to do this for each and every player. This is even easier if the multiple players are always against each other as they can use Observed or random behaviour models.


# **References** 
* [1] Baron, S., 2012. Cognitive flow: the psychology of great game design. Gamasutra-The Art & Business of Making Games.
* [2] [Game AI Book 3.2](http://gameaibook.org/book.pdf)
* [3] [Artificial Intelligence in Game Design](http://ai-depot.com/GameAI/Design.html)
* [4] [BACHARACH, M., 1989. Zero-sum Games. Game Theory, p.253.](https://books.google.co.uk/books?hl=en&lr=&id=utivCwAAQBAJ&oi=fnd&pg=PA253&ots=R05hjyB4ZW&sig=H7Pn8AR8SooI46OsypZEzATm-gA#v=onepage&q&f=false)