# Section A: Advanced Analysis - Neural Learning 

## Methods

More than just a semantic analyzer can do semantic analysis. Well, maybe tautologically that’s not true, but bear with me. We have applied computer learning to suggest optimizations to computer code. Our tool is a neural network. Our implementation is based, in part, on the descriptions by (Heaton 2008)

We propose the postulate, which will be used axiomatically, that there is a quantifiable basis for elegant code, and that this is a function of the structure of the code (see Appendix A). This axiom allows us to claim that a neural network might serve our purposes; if a class can be quantized, then it can be fed as input to a network. We choose the built-in Java classes as our training input on the assumption that they define what is “well written.” 

Must we extract the features ourselves which define elegance? _*No*_.

We use an unsupervised network, namely a Self-Organizing Map (SOM). With this tool, the important features are extracted for us based on our quantization of the classes without our knowing (or caring) what is chosen. Importantly, this will fail splendidly if we do not quantize in a meaningful way; say we fed into the machine the number of characters in a file [10]; our network would still attempt to extract important features, but its results would be as meaningless as its input. Like always, the computer is only as good as what we tell it to do; it doesn’t add IQ points to the programmer.

When we vectorize, we choose a semi-injective function that is not uniquely mapping for all classes, but for classes with “like” structures. We take a vector of the number of important statement and expression nodes, as well as type declarations, normalize appropriately by the number of methods (obviously, a class with 100 methods will have more conditionals than a class with 2 methods), and map a reciprocal function across it. 

Thus, the important features identified by the network are the normalized frequency of important statements and expressions and the frequency of types, methods, and fields. We claim this is enough to classify a program (a better method is proposed in the appendix, but not implemented for practical purposes).

As opposed to a supervised learning machine, our network is feed-forward but does not use back propagation. For elegance, a separate Trainer oversees the iterative training by applying the activation function (here a sigmoid function) across each node with either an additive or subtractive learning method; the cumulative error is calculated for each operation and then minimized by result. We simply optimize to a predefined number of output vectors (in matrix form) the error that comes from classifying the input by the node weights.

## Results

We find the results extremely supportive of our methodology. For more information and an informal study of our effectiveness, see Appendix B.

## Difference Vector

We use the difference vector to compute code elegance. The vectorized form of your program is fed into the pre-trained SOM; the “winning” row of the SOM’s weight matrix, i.e, the row that most closely matches your program  [11] is grabbed. The difference vector is the term-wise difference of your code from the output matrix row.  The magnitude of each term-wise difference determines whether the code matches closely, fairly closely, or not closely at all. These boundaries are empirically decided. The assigned grade is related to the magnitude of this difference vector, and is effectively meaningless but none-the-less fun. For a mathematical musing on this topic, see Appendix A.

## Elegance 

The network, in some places, strives for practicality of elegance. But more importantly, in some it doesn’t! For example, the Matrix class makes ample use of Java 8 features. Using Streams and Lambda functions, we can express complex operations very concisely (almost Pythonically).

***

## Footnotes

[10] It would need to be the reciprocal of this number to satisfy the domain restraints of the SOM, but whatever

[11]  A more SOM appropriate way of thinking of this is the following: the SOM classifies your code and returns the index associated with that classification. We grab the row associated with that classification index.