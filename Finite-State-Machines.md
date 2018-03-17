# Finite State Machines
A Finite State Machine an AI method that dominated the control and decision making
processes of non-player characters in games up until the mid-2000s[1]. A Finite State Machine graph is a representation of interconnected set of symbols, events, ations, objects and properties. The graph contains states which embed transitions between the different states. The FSM can only be in one current state at any one time, the current state can only change to another state if the condition on the corresponding transition is completed. FSMs can be split into three main components, these are:
* A number of states which store information about a task—e.g., you are currently
on the explore state.
* A number of transitions between states which indicate a state change and are
described by a condition that needs to be fulfilled—e.g., if you hear a fire shot,
move to the alerted state.
* A set of actions that need to be followed within each state—e.g., while in the
explore state move randomly and seek opponents[1].

Due to their simplicity to implement, design and also debug they are often used in many other ways than designing AI for video games. A FSM are  significant in many different areas, including electrical engineering, linguistics, computer science, philosophy, biology, mathematics, and logic[2].

The example below is for a basic enemy AI for a shooter:



<br/><br/>
[1] [Game AI Book - Subsection 2.2.1](http://gameaibook.org/book.pdf)<br/>
[2] [Finite-stare machine](https://en.wikipedia.org/wiki/Finite-state_machine)<br/>

