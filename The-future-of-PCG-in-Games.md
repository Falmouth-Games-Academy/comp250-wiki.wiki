# **Current state of Procedural Content Generation in games**

PCG solutions for games currently are mostly limited to the games they are made for. For example, a First-Person Shooter game that incorporates a method for PCG may work well for one First-Person Shooter game but not for another. Similarly, PCGs that attempt to generate games and rules for games are often only capable of creating games within a certain genre. 

## **Potential futures for Procedural Content Generation**
### _Orchestrating the many Aspects of Game Design_

The current state of PCG in games would suggest that the future of this field is to create systems which can be used to procedurally create games and levels across a variety of genres. While there are currently projects and competitions in place to begin the forwarding of this field there is nothing yet which brings all these topics together. An example of one such competition is the GVG-AI competition [(1)](http://www.gvgai.net/index.php) for General Video Game Level Generation. Which focuses on creating solutions to generate levels for unseen games [(2)](http://www.diego-perez.net/papers/GVGLG.pdf).

Another project which moves in the direction of PCG for multiple aspects of games is the Sonanica project [(3)](http://www.autogamedesign.eu/sonancia). The project creates levels and soundscapes for a horror game where the objective is to find a stone statue. The system allows for designers to input the number of rooms and the tension in each room into a graph. This graph is then used to randomly generate the rooms, the enemies in the rooms and the lights in the room. A soundscape is then created using the same graph which places audio trigger box's around the rooms as well as the background music. While this system could not be used for any genre other than horror games, it shows that the combining of two different aspects of game design (Level design, sound mapping) can be orchestrated to a single system, is a possibility. Which will mean in the future of intelligent PCG systems can be created to incorporate many more (if not all) aspects of game development.

### _Deep Machine Learning for Procedural Content Generation_

Another direction for the future of PCG in games is the use of Deep Machine Learning to create content generation systems. Many PCG systems currently use predetermined algorithms, parameters, constraints and objectives[(4)](https://arxiv.org/pdf/1702.00539.pdf). This means that any system that is created cannot be run autonomously. By using Machine Learning to create PCG systems we can create completely independent systems for many aspects of game development, such as Level Design, Soundscaping or Designing a player goal. While these systems may take time to learn these aspects and become good at them they will act as a huge stepping stone in the direction to creating games without any form of human input.

### _Other Uses for PCG_
There are other uses for PCG in games, one interesting example of this is the case of .kkrieger,, where the developers, by utilising a multitude of PCG techniques, managed to fit an FPS into 97,280 bytes of disk space[(5)]. An example of how they did this was to make all of the meshes primitive shapes, and then deformed in engine as and when they are needed, as to save on disk space[(6)]  

### **References:**
1) http://www.gvgai.net/index.php
2) http://www.diego-perez.net/papers/GVGLG.pdf
3) http://www.autogamedesign.eu/sonancia 
4) https://arxiv.org/pdf/1702.00539.pdf
5) https://www.gamasutra.com/view/feature/174311/procedural_content_generation_.php
6) https://en.wikipedia.org/wiki/.kkrieger