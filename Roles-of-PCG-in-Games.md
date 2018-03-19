# Introduction
Procedural content generation in games usually occurs during the runtime allowing every run of the game to feel new and different. In doing so increases the replayability of the game. PCG is used in defined roles by a large amount of commercially released game titles, PCG is used to create an interesting and pleasing game experience. It also helps by dampening the burden on designers by automating part of the generation.[9]

# Types of PCG

_**The four types being:**_  
* Mixed-Initiative
* Autonomous
* Experience-Driven
* Experience-Agnostic

# Map generation
Level design can be a tedious cycle of designing and playtesting to achieve the perfect level. As the design of the level should aim to be challenging enough for the player to enjoy, but not too challenging it discourages the player[1]. This process is not only time-consuming for the game designer(s) but also expensive for the company employing the game designer(s). One way to achieve a well-designed level is by automating this process through the use of PCG. Not only will this save the resources spent in the design of the map but also may keep the players engaged for longer if done correctly. One of the earliest uses of PCG was data compression allowing whole galaxies in _Elite_ to be explored as a larger map.[8] Although there had to be mostly made by a human designer and used lightweight algorithms to piece these pieces together such as games like _Robot Unicorn Attack _([adult swim games] 2010). On the other hand data-driven PCG uses external data instead of a designer making the tiles to be placed, real-world topography can be used to create items such as monopoly boards. Data being one of the many components that helps the algorithms decisions. [10]

With the large number of levels that modern games now include and the companies want for fresh and exciting new maps, companies are motivated and want to use PCG to create their levels. This includes games such as _Rogue_ (Toy and Wichman 1980), _Civilization 4 _ (Firaxis 2005) and the massive hit game _Minecraft_ (Persson 2011) [9].Although these maps are new and random every time the increased use of level generators by games companies has made these maps novel instead of being focused on quality.[9]

Using PCG to generate maps can come with difficulties. These may include but are not limited to circular dependencies, common coupling and content coupling. 

Content coupling ”is considered the worst type of coupling” [2, p. 95]. This occurs when objects rely on instanced variables or methods in another object to be functional.

Circular dependencies occur when two or more
modules are dependent on each other to function correctly[3]. By trying to implement
a class or function with circular dependence the end result could be a deadlock or a
loss of data [3]

Common coupling is where methods are coupled by the data they accsess[2]

Before using a PCG algorithm one must first check for any of the types of coupling described above. The result of a map containing coupling may show undesired behaviour or not work at all depending on the type of coupling present in the system.

# Mixed-Initiative
Mixed-Initiative Procedural Generation is AI-assisted game design. It is a set of tools made for the designers that suggests, produces, evaluates, modifies, and selects creative outputs in response to the other.[5]  
There are two types of mixed-initiative design one where the humans think of an idea and use a computer to help with the idea, and the second where the computer generates the content and humans curate it. This solution is often times the best of both worlds where you get the quick iterative design that comes with procedural generation but you do not get the most common criticism of procedurally generated levels that being "This doesn't feel fun to play, this feels bland[6]".  
Since the designer is the one in control of what makes it into the game, it ends up being the best of what a randomly generated level, a piece of art or character can offer, instead of the hundreds of bland and uninteresting levels that could be created if a PCG is left unchecked.
This also appeals to artists and designers, since this model still requires human interaction it does not put them out of a job. As Yannakakis and Togelius stated in their book: "content generation, especially embedded in the intelligent design
tools, can augment the creativity of individual human creators"[4].

# Autonomous
Arguably, the most common type of content generation is Autonomous PCG. This is where the generation algorithm does not consider the designer during the creation process [4]. An interesting blend of Autonomous PCG and mixed-initiative would be to combine an autonomous system with a reinforcement-learning algorithm. By definition, mixed-initiative PCG requires some human input either at the beginning or the end of the generation process. This requires the designer to be more hands-on with the generation process. To my knowledge, Reinforcement-learning techniques applied in conjunction with PCG are not seen in the game development industry. Researchers suggest that doing the traditional evaluative feedback at the end of a complete level generation is undesirable. Instead, providing incremental rewards to the RL algorithm, during content creation is more likely to produce a desired terminal state.[7] 

# Experience-Driven
Experience-Driven PCG is when the generation adapts throughout the game being played. For example, If you can track that a player prefers to use one particular gun you would start spawning enemies based on that, enemies that are hard to kill with that gun if you want the player to try other guns or enemies that are satisfying/easy to kill if you want the player to have a more fun experience. This way you can tailor the gameplay directly for the player, and what kind of experience everyone is going to have.  
This doesn't have to be limited to the enemies reacting to the player, but the world, the items, the colors and lighting could change based on what the player is doing.  

# References
[1] F. Kayali and J. Schuh, “Retro Evolved: Level design practice exemplified by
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

[7] A. Laskov, “Level generation system for platform games based on a
reinforcement learning approach,” MSc Thesis, School of Informatics
The University of Edinburgh, 2009

[8] Smith, Gillian. "An Analysis of the Role of Procedural Content Generation in Game Design." (2013).

[9] Liapis, Antonios, Georgios N. Yannakakis, and Julian Togelius. "Computational Game Creativity." ICCC. 2014.

[10] Smith, Gillian. "The future of procedural content generation in games." Proceedings of the Experimental AI in Games Workshop. 2014.