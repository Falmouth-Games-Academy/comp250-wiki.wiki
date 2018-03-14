Convolutional neural networks (CNNs) are a common use deep learning algorithm mostly used in image recognition. They use neural networks to look for patterns in images.

A CNN is made up of several layers of neurons. The Convolutional Layer, the RELU layer and the Pooling layer. In any given CNN there can be multiples of these three layers, which each handle different areas of an image. An example of a set of these layers: 
![](http://sciencemag.cz/wp-content/uploads/2016/10/Obr3_princip_CNN.png)

Example of where multiples occur, each yellow spot represents one set of these layers:
![](https://i.imgur.com/HbWt8mn.jpg)

* The Convolutional Layer is made up of several different filters (neurons which have an effect on the output). The convolutional layer takes several different inputs, each with their own weights.  The reason this layer is called the Convolution layer is because each neuron performs a convolution operation. 
Unlike in typical Neural Networks where every neuron in one layer is connected to every neuron in the next, in CNN each layer handles the input neurons which are relative to the area the layer is analyzing (The will only take input from their respective yellow circle on the picture above, for example).
For each layer there is the same amount of input neurons. This additionally means that each layer shares the same weights and biases for each of their inputs. This allows for the same pattern to be searched for throughout the image.

* The next layer is the RELU (Rectified Linear Unit) layer. This layer is used to help to build the simple patterns found by the convolutional layer. CNN's use Backpropigation to be trained, which means there is the problem of the vanishing gradient. The RELU layer tries to stop this using math. 
This should mean that there will be no problems with training the neural network and make it so that at early stages, the learning rate is not heavily impacted.

* The pooling layer takes the patterns discovered by the Convolutional and RELU layers and sorts through them to find the most relevant patterns. These are then sorted into a final layer with the patterns found from all the different layers and can then be put together and sorted to form image recognition.


Convolution operation - In computing this is the process of mapping a tuple of sequences to a sequence of tuples.

References: 
https://www.youtube.com/watch?v=JiN9p5vWHDY