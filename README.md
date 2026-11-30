# Feedforward neural network

## MNIST database 
The MNIST database is a well known set of 70.000 handwritten black and white numbers, which consists of 60.000 training pictures and another 10.000 testing images. Each Image is made up of 28x28 pixels. 
There are a total of 10 classes, with 7,000 images (6,000 train images and 1,000 test images) per class.
The numbers in the dataset look something like this: 

![alt text](images/MNIST_dataset.png)

A Feedforward neural networks purpose is to learn the pattern of the given trained data and try to recognize the learned patterns when seeing the test data.

## Converting pictures to input
To convert the 28x28 pixel MNIST images, I have reshaped each into a 784-dimensional vector and converted pixel values from uint8 to float32 for numerical stability.

## Architecture
My code is implememted using only numpy so I can understand the different steps of maschine learning.
The neuronal network consists of one Input Layer, two Hidden Layers, and an Output Layer.
The Input Layers only function is to read the dataset. Each neuron in the Input Layer represents a feature of the input data.
Hidden Layers represent the learning function of a neuronal network and each neuron applies a weighted sum of inputs followed by a non-linear activation function. 
After the learning step is completed the, now weighted, neurons correspond to a final output.

![alt text](images/neural_network.webp) 
