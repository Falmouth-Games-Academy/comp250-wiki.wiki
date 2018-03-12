## What is Search Based Procedural Content Generation

search based procedural content generation, is a method of generating content as specified by an algorithm which can be very simple or very complex depending on the desired results you which to achieve. This means that a method for measuring the quality or fitness of the generated content is required to ensure that you are getting the results you want.

There are a number of parts to this process, as mentioned before there has to be an algorithm which helps to generate the content. This however doesn't have to be complex, but in adding certain constraints for example limiting the distance between platforms in a game you can ensure that levels are able to be completed by the end user. 

A method for representing this data is also very important, even if you generated the best possible level for a game it wouldn't matter if you can't show that information. It's important to note that using the correct representation for data can have an impact on what kind of content you'll be able to generate. E.g if you  are trying to generate new quests for your game, having that information displayed as an array of integers wouldn't be particularly useful. If you were to generate a map, an array of integers would be quite useful.

Finally and from the players perspective most importantly, you'll also need an evaluation method. This is to ensure that you can tell if the content that has just been generated is actually good. Though with search based PCG, things aren't rated as good or bad they instead are given a fitness score. It's with this fitness score that you can then check to ensure that you are getting the results you want.

## How does one get the Fitness

The fitness score as mentioned above is how you keep track of how useful or good something is once it's been generated. A great example of this is the work done by Lucas Ferreira and Claudio Toledo. They used a search-based approach to generating levels for an Angry Birds style game, which they made. The approach they took is for their fitness algorithm to check the structures generated are stable and that there is at least one pig. This doesn't have any method for measuring difficulty beyond how structurally sound something is at creation.




## Sources

[Artificial Intelligence and Games - Georgios N. Yannakakis and Julian Togelius](http://gameaibook.org/book.pdf)
[A search-based approach for generating Angry Birds levels - Lucas Ferreira and Claudio Toledo](http://ieeexplore.ieee.org.ezproxy.falmouth.ac.uk/document/6932912/)