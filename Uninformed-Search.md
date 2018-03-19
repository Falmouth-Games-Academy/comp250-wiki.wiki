# Uninformed Search
## Definition
Uninformed search algorithms operate in a brute-force manner that is void of any specific information/knowledge about the goal [1], it builds a search tree to do this [3]

## Examples:

### Breadth-first Search

BFS is an example of Uninformed search where it explores all actions in a single node before expanding to adjacent nodes [2].

### Depth-first search

The opposite of BFS, DFS is a search algorithm that explores each branch as far as possible before backtracking to another. When it reaches a terminal node, DFS advances up the list of visited nodes until it finds one containing unexplored actions [2].

## Pathfinding
From Week 7 - Navigation and Pathfinding [4], we can see how the searches are applied when it comes to AI in games. It shows us that we can use the searches mentioned above to find the most optimal path that an AI character could take to get there. As well as being used to find the most optimal route it can also be used to check whether or not the level can actually be completed by checking every place in can go to. All you need to tell it is where it can move, the start and the end points and it will do the rest.

### References:

[1] [Best-first search](https://en.wikipedia.org/wiki/Best-first_search)

[2] [Game AI Book - Subsection 2.3.2](http://gameaibook.org/book.pdf)

[3] [Uninformed Search](http://cs.lmu.edu/~ray/notes/usearch/)

[4] [Week 7 - Navigation and Pathfinding](http://learningspace.falmouth.ac.uk/mod/page/view.php?id=66723)