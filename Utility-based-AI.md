## Approaches to utility AI
There are two main types of approaches to utility AI<sup>[1](#1)</sup>. Absolute utility and relative<sup>[4](#4)</sup> utility. The first is evaluates every option and uses the option with the highest priority. The second again evaluates the priority of each option and gives them a probability, in which that option will be chosen. Using these two approaches you can create a dual utility [reasoner](https://en.wikipedia.org/wiki/Semantic_reasoner) which assigns two. A priority value/rank and probability/weight. It is also known as weight-based<sup>[2](#2)</sup> random or [weighted random](https://medium.com/@peterkellyonline/weighted-random-selection-3ff222917eb6).

# Behaviour modularity


## Different curves
There are different ways to create response curves<sup>[5](#5)</sup> to affect the weight and or rank given to an option for the AI to take. Alastair Aitchison <sup>[6](#6)</sup> demonstrates in his article using graphs the difference between different mathematical formulas on inputs which can be used to control what actions the AI should take. The same is shown in 
[Utility Theory](http://www.gameaipro.com/GameAIPro/GameAIPro_Chapter09_An_Introduction_to_Utility_Theory.pdf)

## Vs Behaviour trees
[Are Behavior Trees a Thing of the Past](https://www.gamasutra.com/blogs/JakobRasmussen/20160427/271188/Are_Behavior_Trees_a_Thing_of_the_Past.php), looks at how [behaviour trees](https://github.com/Falmouth-Games-Academy/comp250-wiki/wiki/Behavior-Trees) differ from utility based AI. The author(s) note that behaviour trees are harder to maintain as they are more error prone and hard to debug. On the other hand, utility based AI could still be improved upon with machine learning but at the time of the article, games have yet to implement that. However, games have been using utility based AI for a while: Killzone 2, F.E.A.R, Civilization, Quake bots. There have also been attempts at combining behaviour trees with utility based AI<sup>[3](#3)</sup>.

## Sources
<a name="1">1</a> I. Millington and J. Funge, Artificial Intelligence for Games. London: CRC Press, 2016, pp. 37-38. [Online]. Available: http://gameaibook.org/book.pdf#page=59 [Accessed: 13- Feb- 2019]

<a name="2">2</a> Dill, Kevin, et al. "Design patterns for the configuration of utility-based ai." Interservice/Industry Training, Simulation, and Education Conference (I/ITSEC). No. 12146. 2012.

<a name="3">3</a> Kevin Dill and L. Martin. A game AI approach to autonomous control of virtual characters.
In Interservice/Industry Training, Simulation, and Education Conference (I/ITSEC), 2011.

<a name="4">4</a> Dave Mark. Behavioral Mathematics for game AI. Charles River Media, 2009, pp. 221. [Online]. Available: http://gameaibook.org/book.pdf#page=59 [Accessed: 13- Feb- 2019]

<a name="5">5</a> Bob Alexander. The beauty of response curves. AI Game Programming Wisdom, 2002.

<a name="6">6</a> Alastair Aitchison. At-a-glance functions for modelling utility-based game AI. 2013. [Online]. Available: https://alastaira.wordpress.com/2013/01/25/at-a-glance-functions-for-modelling-utility-based-game-ai/ [Accessed: 14- Feb- 2019]

