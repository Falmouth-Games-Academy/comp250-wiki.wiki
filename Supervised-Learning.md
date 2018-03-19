# Supervised Learning

_" Supervised learning is the algorithmic process of approximating the underlying function between labelled data and their corresponding attributes or features_" [1].

Supervised learning involves taking a set of data and linking them to a certain object or attribute, then observing the outcome and adjusting there method based on the result. A method evident in all living organisms when interacting with their environment [4]. It is critical, therefore, that supervised learning requires a set of labelled training examples. A common example of these training examples is the use of fruit or other multiple kinds of labelled data, where the machine is given the features or attributes of an object. The machine then 'learns' to classify the two different fruit by seeing a number of fruit with their attributes and corresponding names. It should then, in theory, be able to see unknown fruit and be able to categorise it's name based on its attributes as either of the two learnt fruit [1]. 


![img](https://lucidworks.com/wp-content/uploads/2016/08/PastedGraphic-13.png?)
[Image source: Lucid Works website](https://lucidworks.com/2016/08/22/17382/)



### Generalisation

Generalisation is the idea that rather than creating an AI agent that merely uses input and output pairs to learn unseen pairs of data, supervised learning should create an agent that has a function to predict and/or approximate the relationship between new unseen pairs of data[1]. Generalisation would allow the agent to make informed decisions based on it's past experiences with the situation it is involved with. That is to say it could receive a completely new set of data it's never seen for the given output, and will be able to decide the best output for that data based on it's learnt patterns [3].
****

## Supervised Learning in Computer Game AI

Supervised learning can create a very 'life-like' AI agent in games. That is to say that they will exhibit far fewer 'odd' or unnatural behaviours than agents who have learnt in different ways. This is because they often learn from data created by human players as they play the game [2]. This may appear as life-like behaviour to the designer of the program. Some authors argue that true life-like AI agents should not have designer inputs, instead should learn from stimuli provided by the environment when acted upon by the agent[4]. An example of an input-output pair for an FPS game would be:

 _**`(Health, PlayerHealth, myDamage, PlayerDamage) ---> (Behaviour (Shoot, Flee))`**_

This would allow the agent to take into account the players health, it's own current health and the damage per attack of both, and then allow the agent to decide it's future course of action based on it's past experience of both choices.
***

## Artificial Neural Networks (ANNs)

***
_**Note:**_
Although we won't be going into immense detail on the inner workings of ANNs (the [[Neuroevolution]] page does that) we will be going into detail on how ANNs use supervised learning. 
***

Artificial Neural Networks (ANNs) are a very exciting area of development for supervised learning and Artificial Intelligence in general. They have many 'real-world' applications such as drones [5], robotics, mobile and IoT (Internet of Things) devices [6]. ANNs have some major advantages when compared to other supervised learning approaches in areas that involve a large amount of input data, such as pattern recognition, speech and audio recognition and image recognition [1]. 

## Support Vector Machines (SVMs)

Support Vector machines are another very common form of supervised learning. They are a **Binary Linear Classifier** which means they combine the methods of classification of both Binary and linear classification.

***
### Binary Classification

![img](http://malxo.com/wp-content/uploads/2017/08/Classifier.png?)

[Image source: Malxo Website](http://malxo.com/machine-learning-101/)

Binary classification is a method of classifying a set of data in to two separate groups based on their attributes [7]. An example of this would be splitting circles and crosses into two different sets by tracing a line down the middle like the above image. This is a form of binary classification. However, one downfall of binary classification is that it can only really be used to successfully categorise two different attributes.

### Linear Classifiers
![img](https://www.researchgate.net/profile/Shruti_Upadhyaya2/publication/269987578/figure/fig1/AS:295033187127296@1447352801170/Optimal-Separating-Hyperplane-Hard-Margin-linear-SVM.png?)

[Image Source: Researchgate Website](https://www.researchgate.net/figure/Optimal-Separating-Hyperplane-Hard-Margin-linear-SVM_fig1_269987578)

Linear Classifiers use a linear combination of attributes in order to make a classification decision in order to sort different objects into categories. There are often many different kinds linear classifiers for any given pair of objects, however, the best linear classifier is the one with the greatest difference between each set of data [7]. The above image shows a few of the linear classifiers between the sets of data in blue. All of these are correct, however, the red line shows the linear classifier with the greatest distance between data, and is therefore the most correct linear classifier.
***

Similarly to ANNs, SVMs create a hyperlane that divides the input space [1]. This acts much like the line in the above diagrams, splitting the input types. It maintains the Maximum-Margin, which is the greatest distance from any training point (the same as a linear classifier). This allows the data to be split in the most correct way. However, SVMs can also  deal with non-linear classification too. They do this by creating **kernels** which behave like an individual SVM. 

### Advantages of SVMs

SVMs are at their most useful when dealing with data sets that are very large, but at the same time very sparse [1]. Examples of these are handwriting recognition [8] and facial recognition [9]. While the handwriting recognition uses a modified version of an SVM, the facial recognition uses a binary SVM to obtain a 95.62% accuracy [9] This shows that SVMs can be a very effective supervised AI.
***

## Decision Tree Learning

Decision tree learning attempts to map input attributes to their respective outputs. The input attributes are mapped to the nodes of the tree and the outputs are the leaves of the tree [1]. They can be very useful for evaluating things, such as images [10] and predicting behaviours. The goal of Decision tree learning is to create a mapping that predicts outputs based on certain inputs. It will learn this by giving each branch a weighting and then it will only go on to any child nodes or leaves once that weight has been fulfilled [1]. The most common approach for learning trees is a recursive top-down approach. This means that it follows an almost greedy approach [1]. As with the two previous approaches to supervised learning, Decision tree learning requires data to be trained on. The more training undertaken, the more correct the AI agent will be.



***
### References

[1] Yannakakis, G.N. and Togelius, J., 2017. Artificial Intelligence and Games. Springer.

[2] Miyashita, S., Lian, X., Zeng, X., Matsubara, T. and Uehara, K., 2017, June. Developing game AI agent behaving like human by mixing reinforcement learning and supervised learning. In Software Engineering, Artificial Intelligence, Networking and Parallel/Distributed Computing (SNPD), 2017 18th IEEE/ACIS International Conference on (pp. 489-494). IEEE.

[3] Christopher, M.B., 2016. PATTERN RECOGNITION AND MACHINE LEARNING. Springer-Verlag New York.

[4]F. L. Lewis and D. Vrabie, "Reinforcement learning and adaptive dynamic programming for feedback control," in IEEE Circuits and Systems Magazine, vol. 9, no. 3, pp. 32-50, Third Quarter 2009.

[5] A. A. Zhilenkov and I. R. Epifantsev, "The use of convolution artificial neural networks for drones autonomous trajectory planning," 2018 IEEE Conference of Russian Young Researchers in Electrical and Electronic Engineering (EIConRus), Moscow and St. Petersburg, Russia, 2018, pp. 1044-1047.

[6] Liu, T., Jiang, L., Jin, Y., Quan, G. and Wen, W., 2018, January. PT-spike: A precise-time-dependent single spike neuromorphic architecture with efficient supervised learning. In Design Automation Conference (ASP-DAC), 2018 23rd Asia and South Pacific (pp. 568-573). IEEE.

[7] Smola, A and Vishwanathan, S.V.N., 2008, ["INTRODUCTION TO MACHINE LEARNING"] (http://alex.smola.org/drafts/thebook.pdf),  University Press, Cambridge

[8] Guerbai, Y., Chibani, Y. and Hadjadji, B., 2017, November. Handwriting gender recognition system based on the one-class support vector machines. In Image Processing Theory, Tools and Applications (IPTA), 2017 Seventh International Conference on (pp. 1-5). IEEE.

[9] Gautam, G., Choudhary, K., Chatterjee, S. and Kolekar, M.H., 2017, December. Facial expression recognition using krawtchouk moments and support vector machine classifier. In Image Information Processing (ICIIP), 2017 Fourth International Conference on (pp. 1-6). IEEE.

[10] Liu, H., Cocea, M. and Ding, W., 2017, March. Decision tree learning based feature evaluation and selection for image classification. In International conference on machine learning and cybernetics, Ningbo.