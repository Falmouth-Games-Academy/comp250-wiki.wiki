#  Behavior Trees
**_[[Home]]_**

A Behaviour tree is a tree of hierarchical nodes that control the flow of a program, making it an AI entity. Each leaf of the tree is the commands that are executed whereas the branches are the various conditions which walk the AI down the tree to reach the best-suited sequence of commands for each given situation [3]. After being successfully used in games like Halo 2 & Bioshock 2 developers realized they were easy to design, test and implement and therefore became incredibly popular in the games industry[2]. <br/><br/>

There are three parts to a behaviour tree[1]:

* **Sequence** consists of a set of tasks. If each task is successfully completed then it will move onto the next task in the sequence until all tasks are successfully completed. If at any point one of the tasks fails the sequence will fail.<br/><br/>
* **Selector** There are two types of selectors, however regardless of which is used, if the task succeeds the selector succeeds, if it fails then the next selector in the sequence is selected or a fail is called. The two types of selector, they are probability and priority. With probability selectors, tasks are selected based on probabilities set by the Designer. With priority selectors, tasks are in a list and if one fails it moves through the list.<br/><br/>
* **Decorator** allows more possibilities to child nodes such as the ability to loop tasks or giving tasks time limits.<br/><br/>

![Standard Behavior Tree](https://takinginitiative.files.wordpress.com/2014/02/1.png)<br/>
**_Fig 1 Simple Behavior Tree [4]_**<br/><br/>

In **_Fig 1_** we can see a behaviour tree which uses selectors, sequences and decorators as well as the code equivalent, which helps us to visualize and better understand BT's. The BT starts with a selector which picks a sequence based on a condition set out by the decorator, so as you can see if the AI doesn't have a target it will select the closest target and move to the next task in the sequence which is to check if the target is in melee range and melee. Finally, if the target is not in melee range there is a series of selectors to choose a fire rate based on the target's distance to the AI.<br/><br/>

![Halo 2](https://www.gamasutra.com/db_area/images/feature/130663/figure02.jpg)<br/>
**_Fig 2 behavior tree used in Halo 2 [5]_**<br/><br/>
**_Figure 2_** shows one of many behaviour trees used within Halo 2. From this you can see a more hands-on approach in video games, they use several different states to determine the AI's next moves and each state has its own set of unique tasks. Ms Pacman also used similar if not a little simpler trees to this one[1].

The whole idea behind BT's is that everything is customizable and therefore we can break this down even further, from **_Fig 2_** we are able to see several different decision schemes:

* **Prioritized Lists** The first task in the list that can complete is run, however a task higher up in the list can always interrupt and take control. 
* **Sequential Lists** Each task is run in order, ignoring all irrelevant tasks completely. When all tasks are completed the parent node is considered successful and completes.
* **Sequential Looping** This is similar to a sequential list however when the list of tasks finishes it loops back round to the first task.
* **Probabilistic** A random task is selected from any relevant child nodes.
* **One-Off** A random task is selected but will never be reselected.

However, we can quickly notice a key problem here, what if the priority of a task isn't fixed? For example, Task 1 has priority over Task 2 but under certain circumstances we want Task 2 to take priority. To resolve this problem we use Behavior Impulses which is a free-floating trigger which acts as a reference to another behaviour. The key here is to separate out the condition that affects both tasks desirability into an impulse, therefore, redirecting the current behaviour to a different section of the tree.

## History
Before behaviour trees, game NPCs were programmed and tested using [finite state machines](https://github.com/Falmouth-Games-Academy/comp250-wiki/wiki/Finite-State-Machines)<br/> which used one-way control transfer. This meant when an action was completed it will jump to a completely different part of the programming and continue execution from there. Behaviour trees create a two-way control transfer. When a task has finished execution, go back to where that task began and continue execution from there. Today two-way control transfer is the norm even when using finite state machines[7].

<br/><br/>
[1] [Game AI Book - Subsection 2.2.2](http://gameaibook.org/book.pdf)<br/>
[2] [Behavior Trees for AI and How They Work](https://www.gamasutra.com/blogs/ChrisSimpson/20140717/221339/Behavior_trees_for_AI_How_they_work.php)<br/>
[3] [Are Behavior Trees a Thing of the Past](https://www.gamasutra.com/blogs/JakobRasmussen/20160427/271188/Are_Behavior_Trees_a_Thing_of_the_Past.php)<br/>
[4] [Synchronized Behavior Trees](https://takinginitiative.wordpress.com/2014/02/17/synchronized-behavior-trees/)<br/>
[5] [GDC 2005 Proceeding: Handling Complexity in the Halo 2 AI](https://www.gamasutra.com/view/feature/130663/gdc_2005_proceeding_handling_.php)<br/>
[6] [Behavior Trees](https://en.wikipedia.org/wiki/Behavior_tree#History)<br/>
[7] [Behavior Trees in Robotics and AI](https://arxiv.org/pdf/1709.00084.pdf)<br/>