Backpropagation which is short for "backward propagation of errors" is a supervised learning algorithm using artificial neural networks and a gradient descent.

This consists of two main parts: propagation and weight updating. 

These can be broken down as such: 


Propagation:
1. For each neuron in the network generate an output value.
2. Calculate the overall value for errors.
3. For each output neuron in the network, use training pattern to calculate the difference between the desired output and the actual output.

Weight update:
1. For each weight, the difference between desired and actual output is multiplied by the input activation to find the gradient of the weight.
2. The weight's gradient is subtracted from the weight to generate a ratio/percentage.

This ratio / percentage influences the speed and quality of learning, the "learning rate" of an AI. The greater this ratio the faster the neuron learns. The lower the ratio the more reliable the data from training is.