# Introduction
Procedural content generation in games usually occurs during the runtime allowing every run of the game to feel new and different. In doing so increases the replayability of the game.

# Types of PCG
Yannakakis, G.N. and Togelius discuss four types of PCG in games in their book Artificial Intelligence and Games [4], chapter 4.4.  


_**The four types being:**_  
* Mixed-Initiative
* Autonomous
* Experience-Driven
* Experience-Agnostic

# Map generation
Level design can be a tedious cycle of designing and playtesting to achieve the perfect level. As the design of the level should aim to be challenging enough for the player to enjoy, but not too challenging it discourages the player[1]. This process is not only time-consuming for the game designer(s) but also expensive for the company employing the game designer(s). One way to achieve a well-designed level is by automating this process through the use of PCG. Not only will this save the resources spent in the design of the map but also may keep the players engaged for longer if done correctly.

Using PCG to generate maps can come with difficulties. These may include but are not limited to circular dependencies, common coupling and content coupling. 

Content coupling ”is considered the worst type of coupling” [2, p. 95]. This occurs when objects rely on instanced variables or methods in another object to be functional.

Circular dependencies occur when two or more
modules are dependent on each other to function correctly[3]. By trying to implement
a class or function with circular dependence the end result could be a deadlock or a
loss of data [3]

Common coupling is where methods are coupled by the data they accsess[2]

Before using a PCG algorithm one must first check for any of the types of coupling described above. The result of a map containing coupling may show undesired behavior or not work at all depending on the type of coupling present in the system.

# Mixed-Initiative PCG
Mixed-Initiative Procedural Generation is AI-assisted game design. Its is a set of tools made for the designers that suggests, produces, evaluates, modifies, and selects creative outputs in response to the other.[5]  
There are two types of mixed-initiative design one where the humans think of an idea and use a computer to help with the idea, and the second where the computer generates the content and humans curate it. This solution is often times the best of both worlds where you get the quick iterative design that comes with procedural generation but you do not get the most common criticism of procedurally generated levels that being "This doesn't feel fun to play, this feels bland[6]".  
Since the designer is the one in control of what makes it into the game, it ends up being the best of what a randomly generated level ,piece of art or character can offer, instead of the hundreds of bland and uninteresting levels that could be created if a PCG is left unchecked.
This also appeals to artists and designers, since this model still requires human interaction it does not put them out of a job. As Yannakakis and Togelius stated in their book: "content generation, especially embedded in intelligent design
tools, can augment the creativity of individual human creators"[4].


# References
[1] F. Kayali and J. Schuh, “Retro evolved: Level design practice exemplified by
the contemporary retro game,” in Proceedings of DiGRA 2011 Conference: Think
Design Play, 2011.

[2] L. C. Briand, J. W. Daly, and J. K. Wust, “A unified framework for
coupling measurement in object-oriented systems,” IEEE Transactions on software
Engineering, vol. 25, no. 1, pp. 91–121, 1999.

[3] S. Nair and R. Jetley, “Solving circular dependencies in industrial automation
programs,” in Industrial Informatics (INDIN), 2016 IEEE 14th International
Conference on. IEEE, 2016, pp. 397–404.

[4] Yannakakis, G.N. and Togelius, J., 2017. Artificial Intelligence and Games. Springer  

[5] Deterding, Christoph Sebastian, et al. "Mixed-Initiative Creative Interfaces." CHI EA'17: Proceedings of the 2016 CHI Conference Extended Abstracts on Human Factors in Computing Systems. ACM, 2017.

[6] [Reddit rant on PCG](https://www.reddit.com/r/Games/comments/13v58v/is_anyone_else_tired_of_seeing_procedurally/)