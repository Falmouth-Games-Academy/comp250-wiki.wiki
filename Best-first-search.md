## What is it?

Best-first search is an algorithm that explores a graph searching for one or more goal nodes, determining the best solution/path. The A* search algorithm is a well known example of best-first search. They are often used for pathfinding in [combinatorial search](https://en.wikipedia.org/wiki/Combinatorial_search) (using these algorithms for solving instances of problems by exploring the large solution space of these instances, e.g. evaluating moves in chess, etc.) [1].
### Examples:

## A* Algorithm
The A* algorithm is an example of a best first search. It is represented as the navigation of 2D or 3D spaces, and so it is commonly used for pathfinding in games. It can also be used to search game states as well as physical locations, meaning it can be used for planning.

A previous research journal upon this topic can be found [here.](https://github.com/Stompyy/comp130-journal/blob/master/ResearchJournal.pdf) detailing optimisations and variations.

## B* Algorithm
B*, related to the A* search algorithm, is a search algorithm that finds the least-cost path from a given initial node to any goal node (out of one or more possible goals).

## MM abstraction
A hierarchical version of A*, where a new method to build automated, minimal-memory state abstractions to speed pathfinding has been presented [2] [3]. This method, with roughly 3% additional memory, provides a large reduction in computational costs, resulting in pathfinding working 100 times faster than using A* [3]. Additionally, it has been successfully implemented and proven to work in BioWare's title, "Dragon Age".

***
As stated above, best-first search can also be used for planning in addition to navigation, where it takes the dynamic state of the world into account [2]. This has been demonstrated by the 2009 Mario AI Competition winner, R. Baumgarten as shown in the image below [4].

![Mario](https://image.ibb.co/nhaUuc/unknown.png)

*Image taken from reference [[2](http://gameaibook.org/book.pdf)] and [[4](http://ieeexplore.ieee.org.ezproxy.falmouth.ac.uk/stamp/stamp.jsp?arnumber=5586133)]*.

The red lines indicate the potential paths that the A* controller considers, updating itself upon detection of obstacles at the right-hand side of the screen. 

For added clarity, here's the video illustrating this by Baumgarten himself:

https://www.youtube.com/watch?v=DlkMs4ZHHr8&ab_channel=RobinBaumgarten



### References:

[1] [Best-first search](https://en.wikipedia.org/wiki/Best-first_search)

[2] [Game AI Book - Subsection 2.3.2](http://gameaibook.org/book.pdf)

[3] [Memory-Efficient Abstractions for Pathfinding](https://pdfs.semanticscholar.org/1db7/68430053960134faff7707585b43c5140369.pdf)

[4] [The 2009 Mario AI Competition](http://ieeexplore.ieee.org.ezproxy.falmouth.ac.uk/stamp/stamp.jsp?arnumber=5586133)