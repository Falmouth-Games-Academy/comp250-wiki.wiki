Backpropagation which is short for "backward propagation of errors" is a supervised learning algorithm using artificial neural networks and a gradient descent.

What do we need for this:
1. Data set, containing inputs and outputs.
2. Some starting weights

The method consists of two main parts: propagation, where we go through the network and receive an output() and weight updating, where we change the weights so that the network will do the process better on the next run. 

These can be broken down as such: 

Propagation:
1. Run through the network and get an output.
2. Calculate the possibility for errors.
3. Calculate the difference between the output from the AI and the expected output from the datasheet.

Weight update:
1. Using the possibility for errors we then go back through the network and adjust the weights so that the AI's output will be closer to the desired output.

Example:

Lets say we want to teach an AI to count in binary up to the number. 

Firstly we would set up our neural network to take 4 inputs (each binary digit E.G (1,0,1,0)). We would then put that input through the network and do some math to each input based on weights. This would then produce a number between 0 and 1 (E.G (0.6, 0.2, 0.4, 0.8)). This output is then compared to the expected output (In this case(1,0,1,1)). The AI will then judge how far away from the correct answer the output is and adjust the weights so that the output is closer to the expected output.

Example datasheet: 
![](https://i.imgur.com/i9jUOcO.png)

The Vanishing gradient problem - 
This is a potential problem with using Backpropagation for deep learning.
The problem being that when updating the weights of the network the gradient calculated using the error amount may be extremely small which will prevent the ability to change the weight. This may in turn completely stop the neural networks training from progressing any further.
