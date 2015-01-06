# Section 2: The Compiler

The compiler currently consists of a Lexer, Parser, and Semantic Analyzer. None of these classes use any external packages; the Lexer uses in part the Java standard Regex package, but the Context Free Grammar (CFG) class used in the Parser is entirely custom built, as is the CFG Matcher and various tree building classes. (The Lexer is custom built too, but the regular expression matcher is a built-in Java feature, making the job slightly easier to design).

## The Scanner / Lexer

The scanner is a minimalist  procedure, amounting to under 200 lines.

### Regular Expressions

It has, statically defined, a set of regular expression wrappers type-defined by the interface Rule which has three methods: matches, hitEnd, and getTokenID. Implementing classes contain either a regular expression, or a slight variant on one that might use internal states to do a more complex recognition (like recognizing strings and block comments); the two methods matches, and hitEnd are taken directly from the regular expression underlying the Rule. The identifier is an enumerated one that represents the token type to be passed on if the rule is matched. 

### Matching

The single public method in the Scanner is getNextToken. It attempts to collect from the unmatched characters in its input, sequentially, the longest possible sequence such that there are still rules that match. We only eliminate a rule from the set of matching rules if the hitEnd method returns false (see the Regular Expression class), but we only accept the sequence by a rule if the matches method returns true. As the rules are iterated through sequentially, their ordering in the static list defined their priority; if multiple rules match the step before no rules match, then the last rule to be matched is accepted. 

To parse a sequence of n characters given k rules takes time O(n,k⋅n) time. As the number of rules is relatively small compared to the potential number of characters in an input (between two and four magnitudes smaller), we might reasonably reduce this to O(n,n)=O(n^2) time . [1]

# The Parser

### Context Free Grammars 

The context free grammar class is a fail-slow, easy-to-read and easy-to-operate structure.  Explicit instructions on its usage are given in its JavaDocs. It totals about 50 lines of code. The only argument a CFG accepts is a string constructor; constructing the Bantam grammar is done by the concatenation of the strings:

_Figure 9: Snippet of Bantam Java encoding_

![Java encoding example](https://github.com/matty-l/Violet1.1/blob/master/docs/BantamJavaEncoding.png)

The constructor string is extremely easy to read, and what’s better, trivial to debug. The entire encoding took only a few minutes to input and a few more to fix up! Adding more features is also a trivial task, as evidenced by the extreme flexibility of the CFG class. The capital letters are a convention, the CFG gladly accepts anything that has a production rule as a non-terminal, and anything that does not as a terminal; thus, there is no such thing as a malformed grammar. Want to add unreachable rules? Go ahead, waste your time, the grammar won’t stop you.

### Java 7 Grammar and its Side-Effects

A major improvement to this version is the inclusion of the Java 7 Grammar (and later again, C88). This was a demonstration of the ease of use of the Context Free Grammar class. In addition, a more advanced CFG was developed, as explained in the next section. 

Several interesting questions regarding parsing arose from introducing the Java 7 grammar. For example, consider the following expression: 

`List〈Object〉  myList=getList(); `

This could be interpreted by the grammar as an expression, _List_, is less than another expression, _Object_, which equals a third expression _getList_ – perfectly valid! However, we’d prefer that it is interpreted as a variable declaration, and in fact the former is not valid Java code. The problem: the first derivation is shorter. Thus, unlike the _if/else_ prioritization, there is no apparently simple way to indicate to the Parser which path it should take. 

There are three possible solutions, as we see it:
1. _Grammatical_: edit the grammar so these problems disappear. This is not a general solution
2. _Parser_: edit the parsing algorithm to handle these prioritizations
3. _Builder_: let the Parser parse - the Builder has all the possible derivation trees anyways, just let it sort out which to build off of.

The second is very difficult to manage. A Parser cannot simply loop forever – if it does not accept the shorter paths, it might not ever know when to terminate. When paths are of equal length, this problem is manageable, but here we have trouble.

The third is impractical, though simple in theory. The problem is that the number of possible derivation trees accessible to the builder appears to increase exponentially with the number of original input tokens. Even if there were a limited number, discovering prioritizations within these disorganized patterns is not evidently easy.

By default, the Advanced Grammar has been given prioritization functionalities from which it simply adds abstract assemblies to a given production, distancing it and making it a less appealing option to the Parser. In the above example, we only need one such abstraction, and the time cost is not significant. However, this is a very un-appealing solution. For one, it is not clear that it will work in all cases, or that it will not lead to conflicts. For another, it obtrusifies our grammar in an ugly way.

We might conclude from this discussion that **the Java 7 grammar is not context free**. Context free (by which, formally, we mean _deterministic_ context free), by definition, must be recognizable by a pushdown automata. In this case, we are also attempting to imbue the automata with additional prowess, something that is not feasible mathematically. We might conclude that the grammar given by (Gosling 2013) is something slightly more than context free and that a context free grammar parser is insufficient for parsing it. This does not mean that there does not exist an equivalent grammar for Java 7 that is, in fact, context free.

### Matching  (Details)

There are three accepted types of CFG parsers [2]: top-down parsers, parser-generators, and chart-based parsers.

 Top down parsers are the easiest to implement, but reduce to exponential time when given ambiguous or non LR(k)grammars in worst case; even if a good one is rarely actually exponential complexity, and most modern languages have grammars that are “somewhat” LR(k), this method suffers from efficiency issues and handling ambiguities.

Parser generators, like JLex, have their advantages. Although JLex’s input system was a monstrosity, the matching system was self-generated. Although ideally generators are slower than self-made chart parsers, an imperfect implementation of a chart parser might wind up being even slower that a generated parser. However, chart parsers are not customizable –what you get is what you get. (Note: making a Parser Generator was far too difficult and has no real advantage).

We went with a chart parser, ideally the most efficient and far more customizable than a Parser Generator. We include in ours the Builder Pattern, allowing any builder to take the result of the Matching process and, say, build an Abstract Syntax Tree; since our Parser actually outputs multiple possible valid derivations, builders have a lot of power over what they do.

The chart parsing algorithm we used is Earley’s algorithm. The implementation details are discussed in the JavaDocs of the Matcher class, but a brief overview is given here. Tokens are added as States to a the first row in a Chart structure; we iterate through the Chart and attempt to “complete” a state if all of the constituents of the state have been accounted for by some procedure – we add all of those constituents to a new row in the Chart if so. If not, we “predict” on the state if it’s a non-terminal – add it’s productions to the row, and “scan” on the state if it’s a terminal – add it to the row if it contains the current token being considered. The procedure might seem complicated, but each of those methods is at most 8 lines, and there are a lot of great resources freely available for reference.

Where Earley writes about a look-ahead token in his original paper, we have dismissed that, since it has since been shown to be of little use. We followed (Grune 2008), particularly chapter 7.  Our Matcher is well under 100 lines and highly readable, as opposed to a long list of arbitrary states produced by a Parser Generator. At any point in the process, we can intercept tokens and do with them as we want or view the chart at any level of precision, something impossible in a generated parser. As opposed to some Chart algorithms, Earley’s is nice because it accepts all grammars indiscriminate of ambiguity.

Our parser runs in O(n^3) in worst case, but reduces to O(n) time for LR(k) grammars. For the LR-like grammar of the Bantam language, the real time probably falls somewhere in-between. It might be fair to expect that our grammar has a high constant factor of time complexity, given the simplicity of its implementation. There are several optimizations readily available.

## The Semantic Analyzer

The semantic analysis process kills several birds with several stones. Two grievances with the elegancy of JLex’s semantic analysis process were (1) their massive list of ASTNode classes spanning thousands of lines, many of which were redundant, and (2) their overloading of visitor methods using the same number of parameters. Our solution to the first forces on us a solution to the second, makes us dependent on the **Visitor Pattern**, and greatly enhances our appeal to the **Expert Pattern** (something subtly lost in JLex’s parsing technique).

Instead of using double-dispatch, we use _triple dispatch_. A single ASTNode class of about 50 lines stores a reference to an enumerated type class. When a visitor asks a node to accept it, the node asks it’s type to accept the visitor instead. The type then asks the visitor to visit in the appropriate way; as an individual enum term can’t be passed as a type in Java, this requires separate method names. Thus, if we have reached the visitFormalStmt method of a visitor, its parameter will simply by ASTNode, but we know that this node is a Formal Stmt node. We can then treat its children as appropriate. 

This also makes the transition from Grammar rule to ASTNode seamless and O(1) time complexity. We use the built-in valueOf enum lookup of the rule name; if the rule is found by that name, then we add it to the AST. Otherwise, it is considered abstract if it is a non-terminal, and its children are added to the tree while it is dropped out. In this way, we generate the exact same tree that JLex would generate without an expensive or inelegant conversion system between parser and semantic analyzer, and without using the same node class for both and violating the expert pattern.

You may have noticed in our parsing structure that the constructor string makes no mention of what to do with a match – it simply adds the matched children nodes, but how does it know what the “ref” is, or “type” should be. It doesn’t. We build the tree and leave it to visitors to do all the work. We don’t splice ourselves in half, doing some of the AST building in the Parser, and some in Visitors – we leave each person to do their own job, fulfilling the expert pattern. In doing so, we make ourselves rely on the visitor pattern; several clear visitors makes this extremely easy to do.

Our visitors still need to store the information – it might be nice, when generating code, if we could just reference the methods field of a class. We do this Pythonically  - we give the ASTNode a hashmap of “properties” – any visitor can add to or retrieve from this property list in a fail-slow manner. Thus, properly-built Visitors will have no trouble retrieving information that other visitors have discovered previously. Most of the fields of JLex node classes are redundant anyways, and there is little need to make dozens of classes for one or two fields in each. The Pythonic solution wins out.

We note that we have built a symbol table class as a utility for visitors.  

### Class Tree

The class tree is a self-built structure for containing parsing information in a less-raw form than the syntax tree. It contains information about the methods and fields (with reference to the appropriate ASTNodes). It contains information about finalization, pointers to the parent class-tree-node, and other useful information.

It is clear that a class tree node is much more useful for semantic analysis than a raw syntax tree. For example, it was trivial to implement a visitor that looked for type declarations and checked the class tree for the referenced type (lookup time in the tree is O(1) for all methods). A class tree is made automatically when the syntax tree is generated. 

There are two constructors for the class tree node – one takes a RawSyntaxTree, the other a Class object. When a class tree is constructed, it does not simply handle the current tree; statically the built-in Java classes – the ones located in the java.lang package, are added to any tree.

Retrieval of these classes utilizes the fact that our parser is built in java. The compiler reflects against the run-time String class to retrieve its source location. It then iterates the source package for other classes, and populates a static class tree with them. The most important of these is the Object class. If this fails (see the table of internal exceptions in the GUI section), the Object class and String class are added as dummy classes to the tree so that the program can run on a limp instead of crash and burn dramatically.

### Gentrification of The Node Type To Handle All Grammars

With the inclusion of Java 7, we require diversified semantic node types. As before, we would consider a solution that required a map or series of conditionals to determine which node type to assign an inelegant solution. Rather, we use the built-in static lookup of the generic Enum class with a parameterized Class type of the specified grammar. The primary benefit is this: correct assignment is created without the ASTNode class being aware of either (1) the different grammars accessible to it or even (2) the number of different grammars it must handle. The ASTNode class is now general enough to handle all possible grammars without extension

### Gentrification of the Visitor Class To Fit Arbitrary Grammars

The structure of the Visitor class was updated to fit a more sophisticated and versatile design. A grandparent Visitor class still resides over its children, with a new non-final, protected defaultVisit method that determines the behavior of non-overwritten visits. In this way, if for efficiency it was desirable that the Visitor did not automatically traverse the whole parse tree, that would trivial to implement; if a pre or post traversal was more useful, that too would be an easy specification.
Immediate children of the Visitor class are not recommended to be an implemented class. Rather, the children are BantamVisitor or Java7Visitor or etc., which contain, with default behavior, all the visiting methods associated with non-abstract Nodes of the time that the children must handle. Extending children implement those methods as is fit. In this way, the expanded capacity for node types is met with a flexible Visitor infrastructure , a critical feature since semantic analysis is entirely Visitor based with little help from the parser.

## Failures

###  Earley Parse-Forest Recovery 

The matching process is highly efficient; the building process is not. It is pointed out in (Masaru 1986) 

> “Earley, on the other hand, gave in his book a parse forest representation which takes at most O(n^3 ) space for arbitrary context-free grammars. However, the next section shows that his representation has a defect, and should not be used in natural language processing” (5.3, pg 74)

It is unfortunate that a great deal of sources, including prominent university sources, reference Earley as a practical and powerful parser, yet few point out this defect. We have used  (Grune 2008) significantly; he alludes to the problem, but offers the Ulgar generic parse-tree recovery method as an alternative which does operate in polynomial time; this is not practical. Sources that do mention this issue, like Stanford University’s undergraduate course on the topic, claim that “Real grammars rarely trigger this behavior.” (Schwarz 2012), though evidently this cannot be relied on. After significant effort, I was not able to enhance the Builder to accommodate for this; the neural network suffered, as some complex built in classes cannot be parsed in real time, and the system has become less stable. This is very sad.

### Error in Jl7

The Java Language Specification (Gosling 2013) enumerates Java 7 grammar in Chapter 18. There is, here, a mistake in the Java grammar in which the authors omit the correct for-loop syntax in that expression’s initialization. The correct grammar is given in the proceeding expository section of the Jl7.
***

## Footnotes

[1] If you read section 1.d.ii, the two layer text editor system makes it O(n+n^2) reduces to O(n^2)

[2] I should have added a source here