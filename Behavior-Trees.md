A Behavior tree is a tree of hierarchical nodes that control the flow of a program, making it an AI entity. Each leaf of the tree is the commands that are executed whereas the branches are the various conditions which walk the AI down the tree to reach the best suited sequence of commands for each given situation. After being successfully used in games like Halo 2 & Bioshock 2 developers realized they were easy to design, test and implement and therefore became incredibly popular in the games industry[2]. <br/><br/>

There are three parts to a behavior tree[1]:

* **Sequence** consists of a set of tasks. If each task is successfully completed then it will move onto the next task in the sequence until all tasks are successfully completed. If at any point one of the tasks fails the sequence will fail.<br/><br/>
* **Selector** There are two types of selectors, however regardless of which is used, if the task succeeds the selector succeeds, if it fails then the next selector in the sequence is selected or a fail is called. The two types of selector are probability and priority. With probability selectors tasks are selected based on probabilities set by the Designer. With priority selectors tasks are in a list and if one fails it moves through the list.<br/><br/>
* **Decorator** allows more possibilities to child nodes such as the ability to loop tasks or giving tasks time limits.<br/><br/>

![](https://takinginitiative.files.wordpress.com/2014/02/1.png)
Fig 1 A simple behavior tree [4].

In Fig 1 we can see a behavior tree which uses selectors, sequences and decorators as well as the code equivalent, which helps us to visualize and better understand BT's. The BT starts with a selector which picks a sequence based on a condition set out by the decorator, so as you can see if the AI is doesn't have a target it will select the closest target and move to the next task in the sequence which is to check if the target is in melee range and melee. Finally if the target is not in melee range there is a series of selectors to choose a fire rate based on the target's distance to the AI.

<br/><br/>
[1] [Game AI Book - Subsection 2.2.2](http://gameaibook.org/book.pdf)<br/>
[2] [Behavior Trees for AI and How They Work](https://www.gamasutra.com/blogs/ChrisSimpson/20140717/221339/Behavior_trees_for_AI_How_they_work.php)<br/>
[3] [Are Behavior Trees a Thing of the Past](https://www.gamasutra.com/blogs/JakobRasmussen/20160427/271188/Are_Behavior_Trees_a_Thing_of_the_Past.php)<br/>
[4] [Synchronized Behavior Trees](https://takinginitiative.wordpress.com/2014/02/17/synchronized-behavior-trees/)<br/>