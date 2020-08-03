# Neural Network Basics

Neural networks are used to classify sets of input.

Neural networks were inspired by research of biological neurons.  Frank Rosenblatt introduced/invented the perceptron algorithm in the late 50's (1958 is usually cited).  The intent of this algorithm was to mimic the theoretical behavior of a neuron.  Neurons "fire" when appropriate stimuli are present.  

The perceptron inspired a generation of researchers in artificial intelligence (AI) including Marvin Minsky who, with Seymour Papert, showed that single layer perceptrons were not capable of learning all classes of problems.  In fact, something as simple as an "exclusive or" can not be learned by a single layer of perceptrons.  This discovery led to an unintentional decline in AI research on this topic since some researchers thought that this conclusion meant the algorithm was limited in what it could classify.

In the 80's, research of perceptrons resumed and one can even say exploded.  With the advent of more powerful processors and the use of multi layer neural networks, the concept of deep learning has emerged as a current day hot topic.  Development of tools like TensorFlow and Keras (which is on top of TensorFlow) have greatly simplified the implementation and training of neural networks.

The perceptron and neural networks are quite simple mathematically, but as with other simple things like capacitors, resistors, and inductors, what they can do and how they do it can quickly become complex.

## The Perceptron
Rosenblatt's perceptron was defined as follows:

<p>z(x) = &Sigma; x*w + b </p>

`f(x) = { 1 if z(x) > 0,`<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`0 otherwise }`

`x is a vector of inputs`<br>
`w is a vector of weights`<br>
`b is a bias`<br>

`f(x) is the output of the perceptron which will only take on the values of 0 or 1`

## The neuron as defined in this repository 
The neuron that my class uses is not quite the same as the perceptron defined above.  First of all, I don't have a separate bias term.  I have an extra weight on the weight vector and an extra input on the input vector which is always 1.  This is mathematically the same as z(x) in the perceptron.  Secondly, I don't use a Heaviside step function for the final output, f(x).  Instead, I use the sigmoid function, &Psi;.

<p>z(x) = &Sigma; x*w </p>

`x is a vector of inputs with a constant one tacked onto the end`<br>
`w is a vector of weights`<br>

&Psi;(z(x)) = 1 / (1 + e<sup>-z</sup>)

These modifications in the definition of neuron make the equations continuous and reduce the problems associated with deriving the back propagation equations.

## Neural Layer
My first Python class in this repository is NeuralLayer.  It allows a user to define a layer of neurons that have an arbitrary number of inputs and an arbitrary number of neurons.  Each neuron produces one output between 0 and 1 by applying the equations above.  Typically, when using neural networks, the final layer of a multilayer network has the same number of neurons as the number of classifications one is seeking.  So, for instance, if an image of a digit is being used as input, one would typically expect ten neurons in the final layer - one neuron for each digit 0 to 9.  Ideally, only one neuron of the ten in a well trained network will fire when presented with an image of a digit.

Each neuron in a layer is presented the same set of inputs, but each neuron has its own set of weights which will always equal the number of inputs plus one (for the bias term).

## Model
The second Python class in this repository is Model.  It is a collection of neural layers and can feed forward a set of inputs from layer 0 to subsequent layers ultimately producing the set of outputs.  It can also control the updates of the weights during teaching phases so that the network can learn to produce the expected result.  My network uses gradient decent to update its weights/learn.  What that means is that adjustments are made to the weights in an attempt to move the network's answer closer to the true answer.  I'm attempting to "minimize the error" between what the network produces and the correct answer.  This is done through a process called back propagation.

## Back Propagation

The document at this link illustrates the derivation of the back propagation equations for a specific neural network that I've included in the repository.  It is an example of a neural network that can learn the XOR boolean operator.  In the NeuralLayer and Model classes, I've generalized this process to work with an arbitrary number of layers and outputs.

https://github.com/mbroihier/ml/blob/master/twoLayerXOR.pdf