Uninformed searches generate the search tree without specific information relating to the task.

## Breadth-First
In a breadth-first search, the tree is evaluated by examining the outcome of every branch of a single node. Only once all branches have been explored is the next node examined. Because of this, the search traverses each level of the tree completely before moving to a deeper level. 

Breadth-first searches are fairly easy to implement and are also considered complete, as (in a tree with finite breadth) the search will eventually reach it's goal since each level of the tree has to be generated before the next level is explored. This prevents the search becoming trapped in a single deep branch that does not lead to the goal. However, the memory requirements for a breadth-first search are high as each level of the tree has to be saved as it is generated. It can also take a large amount of time if the goal is far from the root of the tree.


## Depth-First
Conversely, a depth-first search starts at one node and explores to the end of that branch. When the search cannot go any deeper, it examines previously explored nodes to find any unexplored branches that connect to them. In this way, the search moves back up the tree, completely traversing any nodes it finds on the way.

### Depth-Limited  


### Iterative-Deepening  


## Bi-Directional


### References
http://gameaibook.org/book.pdf
http://cs.lmu.edu/~ray/notes/usearch/
https://en.wikiversity.org/wiki/Search_techniques
http://intelligence.worldofcomputing.net/ai-search/breadth-first-search.html#.XFrVtFz7SCo
