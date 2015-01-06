# Appendix A: Veracity of the Vectorization used in Neural Processing and Details On Quantifying Elegance

We consider “code” to be any encoding that can be compiled under the rules set forth in the Java Language Specification. See (Gosling 2013) for details on this definition.

**Postulate 1**: There exists a quantifiable relationship between the elegance and the structure of code.

Thus, we are characterizing a function that can map code as defined by the JLS into code that has a useful quantization. The term useful will be shaped by the application of this quantization in the following appendix on Neural Processing of code-based projects. 

Consider a project to be its class tree. In Java 7, this means starting with a Compilation Unit node, as specified in chapter 13 of the JLS, and descending into an ordered tree of package statements, type declarations, etc. We map each of those tree nodes types to a unique real number between zero and one. 

Deriving these unique numbers is equivalent to producing a hash code for any node of a parse tree (or one over a hash code). We limit the domain of our numerical identifier so that it conforms to the domain of an SOM used in application. Since there are a finite (and relatively small) number of nodes, producing these identifiers is trivial.

**Definition 1:** _Structure of Code_. We define three types of code structure: (1) architecture, (2) macro-structure, and (3) micro-structure. 

1. We define the **architecture** of a code as the linkage between classes. A Linked List class, for example, might consist of a wrapper structure around a set of nodes, special “null” nodes, and perhaps a reference to the Collections, Serializable, and Iterable interfaces. The directed graph that defines this architecture can be represented as a matrix (say, the Laplacian of the graph), and algebra could be performed on that matrix. This approach will not be taken here.

2. The **macro-structure** will refer to the structure from within a given class. A class might have a given number of methods, fields, inner-classes, etc. By quantifying each of its sub-units, we can quantify and compare macro-structures.

3. The micro-structure will refer to the design of an individual method or block of code. The micro-structure might contain any arbitrary amount of statements and expressions, each witch has, by definition within the tree, a unique numerical identifier.

We will only address the latter two types of code structure. In doing so, we require that our numerical representation be mappable to a finitely sized vector in order to conform to the domain of the SOM used in application. This restriction is non-trivial. We will first see that by attempting to apply what we have so far to a quantization of an arbitrary method.

**Definition 2**:

We define a numerical representation of the parse tree to be the following: each node is a vector, e = {x1,x2,x3 … xn } where x∈R. We define that x1 is the numerical correspondence to that node’s identifier, as described above, and x2,x3 … xn correspond to the numerical representation of each of the node’s sub-nodes, in breadth-traversal order. We call the set of all class members C* such that e = {x} ∈ C*; in particular, we denote M⊂C* as the set of all methods, where μ∈M is an arbitrary method. The notation |μ|=i implies that μ is a method with i-1 subnodes in its parse-tree. In general, we will choose that the identifier of an arbitrary method will be called the real number z.

**Example 1: Defining a Trivial Method**
Consider the method μ as follows: 
`void foo( ){ }` 
This method would be defined as μ={z}.

**Example 2: Defining a Non-Trivial Method**
Consider the method μ as follows: 
`void foo( ){x=3;}`
 If assignment statements are given the identifier x1, variable expressions the id x2, and integer constants the id x3, then this method would be defined as μ={z,x1,x2,x3} (we traverse from left to right to ensure uniqueness). Furthermore, the assignment statement would be defined as e_assign = {x2,x2,x3}, the variable expression as e_var={x2}, and the integer constant expression as e_int={x3}. Clearly, |e|=1 for all constants.

** Definition 3: The Quantization Function, Qn **

We denote the quantization function Qn (e)=q∶ C* → V^n to be a function that maps an arbitrary parse node to a finite vector of real numbers in the range (0,1]. We require (1) that Qn be defined over its entire domain, and (2) that all inputs map to vectors of the same size n, though that size can be arbitrarily large. Furthermore, (3) Qn must be injective or else our quantization would consider two classes that might evaluate differently when run under JLS rules to be equivalent (we will relax this requirement later).

**Example 3: Constructing Q_n (μ)**

We attempt to construct  Qn (μ) under these circumstances. In particular, we look for Qn (μ): M→V^n where Qn (μ)⊂Q. We propose several unusable, one mathematically viable, and one practical method of doing so.

_**(Unusable) Strategy I**_:  First, we offer a strategy that is unusable. One might try to define Qn (μ) as the following. Let μ0 be μ={z,x1,x2, … x(n-1) }, in which case |μ0|=n. We could say that Qn (μ0 )=μ0. This appears to be an identity function that satisfies our requirements; it is indeed injective, and fully describes μ0. However, if we pass in another function μ1 such that |μ1 |=n+1, then Qn would be tempted to spit out a vector of length n+1, violating the definition of Qn (rule #2).

_**(Unusable)Strategy II**_: We offer another unusable strategy. Say we followed strategy A, but simply ignore all the elements of an input after the first n elements. This would clearly not be injective, nor applying some function to the first n elements using the n+ith elements, without being extremely tricky and circuitous. Not only does this violate rule #3, but, importantly, it does so in a way that potentially loses fundamental structural data about the input.

_**(Practical)Strategy III**_: We offer a third strategy that does not technically satisfy our requirements but is practically quite appealing. Let n be the total number of different types of parser nodes, and give the parser node types an arbitrary ordering (since there are a finite number of them, this is trivial). We let Qn (μ) map to a vector v={o1,o2,… on } where oi is the number of occurrences of the ith type of parser node in μ. We could simplify this to include only the types of nodes that could possibly descend from a method. The failure of this strategy is that it offers no information about the ordering of the method – thus, it is not injective and violates rule #2. 

**_Refining Strategy #3 through Method Normalization_**

Consider two classes that implement the visitor pattern, but one that makes use of many more types of nodes than the other; this vectorization would consider them drastically different simply because there were more occurrences of certain expression patterns, even though that frequency was a consequence of the fact that there were more methods in one class than the other. Thus, for method-derivative quantities, e.g., number of conditional expressions, while loops, etc., this strategy is considerably refined by normalizing against the number of methods in the program. Including the number of type declarations, with varying degrees of specificity, also refines the method. [13]

**_Apparent Shortcomings of Strategy #3 _**

Consider two methods of simple consecutive assignment statements of the same value but not the same order. It could be argued that these two methods should in fact be treated as equivalent, that rule #3 is too strongly stated, and that consequently 𝑺𝒕𝒓𝒂𝒕𝒆𝒈𝒚 𝑰𝑰𝑰 should be accepted. However, consider if those assignment statements affected fields – mismanaged threads could in fact derive different results if the operations are executed, in parallel, in a different order. More broadly, it is far too difficult to surmise at compilation which orderings are important and which aren’t. For this reason, Strategy III, despite its benefits and simplicity, might not be considered optimal. We will use it despite these faults because of its implementation benefits, and find it to be quite effective. We resolve these shortcomings at the end of this section.

**_Proof of Concept_**: It might be questionable whether such a map is even possible. We are mapping from, potentially, vectors of larger size to vectors of smaller size, which might lead us to think that our map cannot mathematically be one-to-one. However, consider that each term of the vector is a real number. Since, when assuming the axiom of choice, it can be shown that |R^n |=|R|, we could in fact, theoretically, map all possible methods to a single real number, injectively. This would be silly and unproductive, so we won’t attempt it.

**_(Potential) Strategy IV_**: We now propose a strategy that satisfies our requirements and is productive. Again, let n be the total number of different types of parser nodes, and give the parser node types an arbitrary ordering. We create n injective functions f0 (x,y),f1 (x,y), … fi (x,y), … fn (x,y) from R^2 → (0,1]. We can correspond the fi with the ith type of parser node. We construct another set of functions, g0,g1, … gi, … gn from {R}→R, such that each g must also be injective; we again associate gi with the ith parser node type.

As before, we construct Qn to map to a vector where the ith index corresponds to the ith parser type. This time however, we determine the value of the term at the ith index quite differently. 

For each xi in μ, lookup the f associated with xi. Let there be k subnodes of xi listed as y1,y2, … yk – the sequence s1,s2,… is generated by placing xi into s1 and recursively defining sn = f(s(n-1),yn ). Into the ith entry of the output of Qn, we place the output of gi of all x of the ith type of parser nodes. In this way, the ith entry is guaranteed to be uniquely generated and completely representative of the method. We make ample use of the fact that the composition of two injective functions must be injective.

The unspecified methods f and g are very flexibly defined. The implementer must also have knowledge of which of the nodes are sub nodes of each other within μ. Although not given from the definition of μ, this is easily obtained from the parse tree. 

We decline to use this strategy simply because deciding on n^2 injective functions in not productive to our educational purposes. This is reinforced by the fact that our results were quite successful using Strategy III.

_**Resolving the Shotcomings of Strategy #3**_

We previously pointed out that, at compilation time, it is too difficult to determine the importance of orderings in relation to equivalence. More broadly, however, if equivalence is considered on the programmatic level, i.e., two programs are equivalent if and only if they evaluate identically for all input, then it is mathematically impossible to compute equivalence in the general case as a consequence of the halting problem.

The preceding, fully injective function, it should be noted, will only ever identify programmatically equivalent code, but it will not identify all programmatically equivalent code. In other words, the set of all pairs of programs that that vectorization will determine are programmatically equivalent is a subset of the set of all pairs of programmatically that are actually equivalent. The latter set can never be determined deterministically in real time.

Thus, it seems more rational to change our definition of equivalence rather than to chase after unrealizable sets, especially since the following appendix demonstrates that our mathematical description matches the intuitive understanding of the equivalence in practical application.
 
**_Definition #4: Structural Equivalence_**

We define two programs to be structurally equivalent if and only if the difference in their vector forms is zero. 

*Final Notes*

The difference function, used to measure how elegant a code is by the neural network and taken to be the function V^n → R that returns how different a vector is from the closest known elegant vector, thus has a kernel of all structurally equivalent functions [14].

***

## Footnotes

[13] Ian Tibbits helped me come up with this strategy of vectorization, minus the method of normalization

[14] Theoretically - not applied to a Neural Networks that is trained on a finite amount of input