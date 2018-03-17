## Artificial neural networks

An artificial neural network (ANN) attempts to simulate a biological neural network's approach to problem-solving by using layers of connected nodes that can pass a signal (usually a real number) to the next. Each node, or artificial neuron, performs a calculation upon its inputs before an output signal is then sent out to the next layer. Each node is connected to others by a connection with a value or _weight_. These weights and connections form what is referred to as a _topology_. However, the sheer size of the topology of many ANNs can limit their practical application to 'real-world' fields such as Drones, Robotics, Mobile and IoT (Internet of Things) devices [11].

***
![img](https://icdn5.digitaltrends.com/image/artificial_neural_network_1-791x388.jpg?)
[image source: digital trends website](https://www.digitaltrends.com/cool-tech/what-is-an-artificial-neural-network/)
***

## Topology and weight evolving ANNs (TWEANNs)

To improve an ANN's efficiency we look to evolve the weights of the topology as the simulation progresses. Evolutionary algorithms are not to be confused with learning algorithms such as back-propagation [10], instead providing an interesting alternative or complement. They are a class of population-based, stochastic (having a random probability distribution) search methods inspired by the principles of Darwinian evolution. Instead of using a conventional learning algorithm, the characteristics of neural networks can be encoded in artificial genomes and evolved according to a performance criterion [1]. 

Neuroevolution specifically does not program an ANN to learn, it focuses on the architecture of the ANN, evolving the weights and connections, and sometimes even adding new neuron, or _agent_ into the topology. Each node can learn by adjusting it's weight as a result of previous input, resulting in a _lean_ towards a result from subsequent signals. Inherent 'gracefulness' is intended, where the system can operate incrementally, testing new structures and hypotheses while steadily improving its performance [5].

Evolutionary algorithms work by continually selecting and breeding the best individuals in a node subset _population_ or from other populations in a _crossover_ [12].  Although through this process, populations can lose diversity and eventually converge around a single _type_ of individual. However, such convergence is undesirable for two reasons: 

1. populations can often converge on suboptimal peaks
2. once converged, even if on an optimal solution, populations cannot adapt well to a dynamic fast-changing environment [2]

Eventually, by cooperating with neurons from other populations in _cooperative coevolution_ fully working networks are formed.

There are tested and emerging methods to protect against convergence and encourage new behaviour testing 






They can use random symbiotic, adaptive neuroevolution (SANE) [2]

`Conventional Neuro-evolution (CNE)`

`CMA-ES`

## NEAT
In addition to evolving weights of connections, NeuroEvolution of Augmenting Topologies (NEAT) can build a structure from a starting population of small, simple genomes differing only in their initial weights, and systematically elaborate on them by adding complexity through mutation. In NEAT this mutation either adds a connection between two previously unconnected nodes or adds a new node along an existing single connection.

***
![img](https://github.com/Stompyy/ResearchJournalImages/blob/master/NEATMutation.png?raw=true)

NEAT mutation adding a new connection, and adding a new node [3]
***

The weights of newly created connections when adding a node are given the default value of one on the section towards the start and the original weight on the section towards the end. This way, old encoded behaviours are not destroyed, and can now be elaborated upon. NEAT requires that a number be assigned to every new piece of network structure as a _historical marking_ based on its order of appearance to keep track of which gene is which in later generations. 

Finally, by dividing the population into _species_, new innovations can be protected from the evolution of other population niches until they have had time to optimise and reach their potential. [3] [6] [7] [8]

### Application to games

While the simple network start state (which will only expand the search space when beneficial) suits complex tasks such as video games, NEAT will swap in a new population per generation once the whole old population has been tested. As this sudden behaviour change would appear unnatural to a player, a method called _real time_ NEAT (rtNEAT) has been developed which instead will replace one of the individuals with the worst _adjusted fitness_ (i.e. not a newly created topology agent), and that has played for more than a set minimum amount of time (giving it a chance to execute substantial behaviour), every few game ticks, and replace it with a child of parents chosen from among the best. [3] This allows players to interact with agents as they evolve over a gradual population giving a more interactive experience.


### HyperNEAT

NEAT, while one of the most popular algorithms in neuroevolution, has difficulty in scaling well as it _directly encodes_ every connection in the ANN as a single gene in the genome. ANNs with trillions of connections require trillions of genes to describe them. Compositional pattern-producing networks (CPPNs) have subsequently been developed to _indirectly encode_ connectivity patterns of regularities and symmetries into a much smaller set of genes. The result is called hypercube-based NEAT (hyperNEAT).

Consider local relationships in topological geometry, for instance as found in a checkers board. NEAT would rediscover these multiple times, whereas HyperNEAT will learn the geometric regularities as a pattern of connectivity across the entire neural structure. An indirect relationship representation can then be encoded that just describes the pattern of values in the solution space, rather than the connection weights of the ANN itself. [7] [9]

***
![img](https://github.com/Stompyy/ResearchJournalImages/blob/master/comp250_geometryGrouping.png?raw=true)

Blondie24 checkers playing ANN topology showing subsquares linked by geometry [7]
***






***

[1] Floreano, Dario, Peter Dürr, and Claudio Mattiussi. ["Neuroevolution: from architectures to learning."](https://infoscience.epfl.ch/record/112676/files/FloreanoDuerrMattiussi2008.pdf) Evolutionary Intelligence 1.1 (2008): 47-62.

[2] Moriarty, David E., and Risto Miikkulainen. ["Forming neural networks through efficient and adaptive coevolution."](ftp://www.cs.utexas.edu/pub/neural-nets/papers/moriarty.ec98.pdf) Evolutionary Computation 5.4 (1997): 373-399.

[3] Stanley, Kenneth O., Bobby D. Bryant, and Risto Miikkulainen. ["Real-time neuroevolution in the NERO video game."](http://citeseerx.ist.psu.edu/viewdoc/download?doi=10.1.1.93.196&rep=rep1&type=pdf) IEEE transactions on evolutionary computation 9.6 (2005): 653-668.

[4] Hausknecht, Matthew, et al. ["A neuroevolution approach to general atari game playing."](http://citeseerx.ist.psu.edu/viewdoc/download?doi=10.1.1.494.7479&rep=rep1&type=pdf) IEEE Transactions on Computational Intelligence and AI in Games 6.4 (2014): 355-366.

[5] Goldberg, David E., and John H. Holland. ["Genetic algorithms and machine learning."](https://deepblue.lib.umich.edu/bitstream/handle/2027.42/46947/10994_2005_Article_422926.pdf?sequence=1&isAllowed=y) Machine learning 3.2 (1988): 95-99.

[6] Stanley, Kenneth O., and Risto Miikkulainen. ["Evolving neural networks through augmenting topologies."](http://citeseerx.ist.psu.edu/viewdoc/download?doi=10.1.1.28.5457&rep=rep1&type=pdf) Evolutionary computation 10.2 (2002): 99-127.

[7] Gauci, Jason, and Kenneth O. Stanley. ["A case study on the critical role of geometric regularity in machine learning."](http://www.aaai.org/Papers/AAAI/2008/AAAI08-100.pdf) AAAI. 2008.

[8] Stanley, Kenneth O., and Risto Miikkulainen. ["Competitive coevolution through evolutionary complexification."](https://www.jair.org/media/1338/live-1338-2278-jair.pdf) (2004): 63-100.

[9] D'Ambrosio, David B., and Kenneth O. Stanley. ["A novel generative encoding for exploiting neural network sensor and output geometry."](http://eplex.cs.ucf.edu/papers/dambrosio_gecco07.pdf) Proceedings of the 9th annual conference on Genetic and evolutionary computation. ACM, 2007.

[10] Nolfi, Stefano, and Domenico Parisi. ["Learning to adapt to changing environments in evolving neural networks."](http://citeseerx.ist.psu.edu/viewdoc/download?doi=10.1.1.840.6832&rep=rep1&type=pdf) Adaptive behavior 5.1 (1996): 75-98.

[11] Liu, T., Jiang, L., Jin, Y., Quan, G. and Wen, W., 2018, January. PT-spike: [A precise-time-dependent single spike neuromorphic architecture with efficient supervised learning](http://ieeexplore.ieee.org/abstract/document/8297383/). In Design Automation Conference (ASP-DAC), 2018 23rd Asia and South Pacific (pp. 568-573). IEEE.

[12] Yao, Xin. ["Evolving artificial neural networks."](http://www.cs.bham.ac.uk/~xin/papers/published_iproc_sep99.pdf) Proceedings of the IEEE 87.9 (1999): 1423-1447.



* [[Home]]