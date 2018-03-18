[[Home]]

# Finite State Machines
A Finite State Machine is an AI method that dominated the control and decision making
processes of non-player characters in games up until the mid-2000s[1]. A Finite State Machine graph is a representation of interconnected set of symbols, events, ations, objects and properties. The graph contains states which embed transitions between the different states. The FSM can only be in one current state at any one time, the current state can only change to another state if the condition on the corresponding transition is completed. FSMs can be split into three main components, these are:
* A number of states which store information about a task—e.g., you are currently
on the explore state.
* A number of transitions between states which indicate a state change and are
described by a condition that needs to be fulfilled—e.g., if you hear a fire shot,
move to the alerted state.
* A set of actions that need to be followed within each state—e.g., while in the
explore state move randomly and seek opponents[1].

Due to their simplicity to implement, design and also debug they are often used in many ways other than designing AI for video games. A FSM are  significant in many different areas, including electrical engineering, linguistics, computer science, philosophy, biology, mathematics, and logic[2].

The example below is for a basic enemy AI for a shooter:
![alt text](https://cdn.tutsplus.com/gamedev/uploads/2013/10/fsm_enemy_brain.png) [3]

The graph above represents the various states of an enemies AI. The AI will start off on wander, if the player is near it will then change it's state to attack the player. If the player is out of sight from the AI then it will go back to its previous state of being on wander. From its attack state and the player is attacking the enemy it will change its state to evade the player. If the player is idle then it will return to its state of attacking the player. If it was in it's state of evading and had lost a certain amount of health then it will change its state to find aid and will then finally change it's state back to wander and is able to complete the cycle again until either the player or enemy dies.

Another example of a state machine outside of game AI:
![](https://cdn-images-1.medium.com/max/1200/1*z-cGUTYS40cSjcMWgiOLww.png)

This representation shows the different states of most working individuals. States here represent the locations that the individual is currently.

States:
* Work
* Home
* Bed

Transitions:
* Sleep
* Wake up
* Take train

Actions to be followed in state:
* Work
   * Do work tasks
* Home
   * Relax
      * Watch TV
      * Play games
* Bed
   * Do nothing

<br/><br/>
[1] [Game AI Book - Subsection 2.2.1](http://gameaibook.org/book.pdf)<br/>
[2] [Finite-stare machine](https://en.wikipedia.org/wiki/Finite-state_machine)<br/>
[3] [Finite-State Machines: Theory and Implementation](https://gamedevelopment.tutsplus.com/tutorials/finite-state-machines-theory-and-implementation--gamedev-11867)<br/>
