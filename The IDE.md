# Section 1: The GUI

This section explores Violet's home-made integrated development environment, which combines a custom compiler with a custom graphical user interface. This section discusses the core features of the interface, including its layout (directory control, multi-tab support, etc.), debugging features (semantic and syntax highlighting, semantic error checking, refactoring, etc.) and various dialogs. This section also covers design decision on the backend and elegance decisions about the code. The code is designed to comply with object-oriented design principles as much as possible.

## Directory Panel

The directory panel is the leftmost frame, and it displays the files and folders with their respective icons in the current directory. Clicking on a folder opens the folder in the frame; clicking on a file opens the file in the Text Editor region (clicking on an open folder closes it). Files and folders that cannot be opened are marked as such. The filter field in the bottom of the area restricts the files shown to the ones that contain the filtered phrase; the panel is dynamically updated with input from the filter. The Choose Directory button brings up the standard dialog window for navigating to a directory, and switches the top-level directory in the frame to the chosen folder. The directory panel remembers the last top-level directory visited and automatically restores it at session start-up

_**Figure 1**: The interface for project Violet, featuring a "Settings" dialog shown on the "Info" tab. The preferences tab allows for disabling of the background parser, and the "Ascetic" tab allows for changing the colors of all features (foreground, background, keywords, etc.) The Grammar options are shown, currently including Java 7, C88, and Bantam Java (C88 not in image). A fully functional ArrayList, shown with field highlighting, was entirely coded in this IDE, and is shown in the main text area._
![Violet Interface](https://github.com/matty-l/Violet1.1/blob/master/docs/Interface1.png)

## Output Panel

The output panel displays system messages and the result from running a program. Messages can be passed to a static error handler method accompanied by a Normal, Warning, or Error signature, and are colorized accordingly. When running the program, the results of execution are displayed here, with compilation errors and runtime exception displaying under the Error classification.

This panel is designed from the Observer Pattern. FX properties in the error handling class are updated to register changes in error message status or severity; the output agent is notified of those changes and displays them in this panel. In this way, the expert pattern is better fulfilled; an agent that might want to display a message does not need to have the capacity to display that message. Furthermore, it does not need the unnecessary forward linkage to the error handler – it simply needs the appropriate properties, and the error handler will watch it for changes. Anyone else who might want to act when those errors occur - e.g., if a change in text color were to occur around the erroneous areas – is also privy to that information without unnecessary linkages.

As the interface is only updatable from the FX thread per Java FX rules, this use of the observer pattern facilitates the reporting of error messages from separate threads by adding a delay between the interaction in which the FX thread can grab information from the parallel evaluation. This will be seen in more detail later.

## Menu Bar

The menu bar is a standard feature. Under File it contains options for loading, making, and saving projects, as well as opening the dialog. Under it contains options for running the project, changing the grammar, and opening help documentation. The menu item opens the preferences dialog. At the far right of the menu is the current column index, inconspicuously lurking underneath the close button. When exiting the program, each tab is closed, and if the program cannot verify that the tab has been saved it will prompt the user. Running a program does not automatically save that program; it compiles and executes the last saved version. Upon opening Violet, all tabs that were open last session are re-opened if possible.

## Text Area

### Tabs
The text area is tab based. Right clicking on the tab name brings up the options to close the tab (unless it is the only tab open) or to add a new tab. Closing a tab will prompt the user if the program cannot verify that the tab has been saved. Dragging across the tab pops it out of the window into its own stage.

### Rich Text 
The text enhancement interface is simple in implementation but slightly complex in concept. The RichTextArea class natively handles “rich-text” enhancement, but does none on its own; extending classes are responsible for overwriting functions that identify tokenized text sequences and assigning them rich text formatting. As any RichTextArea can be added to tabs, text of different formatting rules – e.g., one tab that highlights Python and one that highlights Java, are trivially implemented beyond the implementation of Python/Java text recognition.

The enhancements are added in HTML; there are only two methods that a subclass of RichTextArea needs [1] to overwrite: getStartModifier and getEndModifier, each of which is passed a token. If the getStartModifier method returns <b> then getEndModifier must return </b> to avoid unexpected behavior and correctly embolden the token. In practice, this street is one-way; excessive close formatting options will not affect the result, where too few close formatting brackets will lead to bad results. Unbeknownst, perhaps, to many html editors who code by hand, there is an apparent maximum recursion depth, of sorts, to html - enough text modifications without proper closure will strip new-lines from break statements, a very weird, unexpected behavior. This could be because the "proper" usage for text formatting would be css, which is too inconvenient in auto-generated code; technically, our model is preferential to a deprecated structure (though there isn't any reason you couldn't use css in your code, I use a little).

All of the colors can be seen in their actual rendering in Figure 2.5 in the next section.

The implementation has subtlety. The Java FX support for rich text fields is grossly inefficient for our causes [2]. The java HTML editor has an HTML bar to let users change their text to bold, colored, etc.; we don.t want the user to do any enhancements, that.s for our processes to do. More importantly, there is no native way to retrieve just the text from an html field, without the html tags in it; manually stripping an html field of its tags is very laborious without external packages (there isn't, say, a regular expression to do the job (Goyvaerts 2007).

On the other hand, the plain java text editor supports all the normal functionalities that an input field for text would require – caret tracking, input retrieval, selection control, etc. It has no rich text functionality whatsoever.

Our solution is to extend the plain text editor in a class called RichTextArea. Internally, we also store an HTMLView; we add the method addToTab parameterized by an FX Tab; the method adds both the HTMLView and the TextArea to a StackPane in that order, and places the StackPane into the Tab. Importantly, **the HTMLView is disabled**. Thus, though one sees the HTMLView (it‟s on top), they type into the normal TextArea. We use the _Observer Pattern_, binding to any changes in the plain editor a linkage method that adds that text to the HTML editor. The linkage method must loop through and convert HTML specific characters to their encodings and do other menial tasks, [3] which includes modifying key characters (like changing “>” to “&lt”).

_The user types plain text into an TextEditor and HTML-rich text is displayed in a view. Our structure is at heart an editor, with a pretty viewer on top. There are no unsafe practices involved here._

Isn't there a hit in efficiency - an O(n) operation added where n is the number of characters? **No.**.

We take the opportunity of looping through to drop text from the plain editor into the HTML editor and run the text through the Scanner/Lexer . something we would have had to do anyway. Thus, we aren.t adjusting the time complexity of our text editing by including this procedure. The tokens returned from the scanner are the ones used to determine enhancement relevance; only after the scanner has figured out the importance of a character sequence is that sequence passed onto the HTML editor for submission.

### Other Elegance Enhancements

The newest version handles a pressing inelegance . how to decide how to stylize text in a dynamic and efficient way. Instead of using a map of token ids to styles or an equivalent series of conditionals, we assign to each Lexer Rule a style in the form of an observable string the value of which gets passed to a Lexer Token at its construction. Not only can the Rule.s string be watched for changes, but it allows for an extremely easy way to add functionality for choosing color schemes, which is done through the Preferences dialog. It is slightly tricky to manage the color of a mutable Lexer Rule . like a rule for recognizing strings, but amounts to more thought than work.

An attentive and picky skeptic might complain that we have now removed what was before an important quality of the Rule classes – immutability. In some cases, Token fields are allowed to be public only because they are final. The fact that the property itself is final does not really undo the fact that the value of the property can change. Technically, this is true, but technically, nothing is ever “immutable” in Java without tremendous and unnecessary work. By “immutable,” we mean “largely” immutable.

**Example: Consequence of Weaker Immutability**

From (Skrien 2008), 150, we have that

> …consider a class in which its objects are immutable. In that case, you typically want to consider two objects > to be equal if their final fields are equal

Technically, the style is a final, but not immutable field; we ignore it when determining equality; the final enumerated type of the Lexing Token (which has received the result of the Rule) is used instead.. The “guaranteed behavior” that Skrien explains makes immutable objects shareable is thus preserved by our change.

In a further push towards elegance, we have applied the **Factory Pattern** to the Lexing Rules, so that every scanner does not construct a new collection of rules. This, in two steps, protects the constructors of the Rules and, as (Bloch 2001) explains, “Reuse can be both faster and more stylish. An object can always be reused if it is immutable. Subtle pitfalls in mis-claiming mutability, like violations of clone architecture are not relevant here. Where Bloch advises against making even immutable fields final (49), we are very confident that we will not need additional getter functionalities. [4]

We note the logical trap here, that because the side effects are preserved that the cause is also preserved, but more mention this as an Object Oriented point of interest rather than a proof of rightness. Bloch.s definition of immutability on page 51 is not technically met by most of my ¡°immutable¡± classes.

**Utility Window Abstraction**

One simple way to improve the readability of the code was to add an abstract utility window class. This class allows for new utility windows, like the Preferences dialog showed in Figure 2.5, to be created very concisely, and greatly reduces code reuse in its constituents. The abstract class can also be anonymously populated for very simple dialogs like error messages that don.t require their own class file.

**Threading the Parser**

Threading the Parser
For very large files, the parser can take up to seconds. Although that seems subtle, if the Parser is run once a second or so, it is noticeable and annoying. To subvert this handicap, we put run the parser on its own thread. All Visitors are given their own observable list (which doesn.t really fit with the visitor pattern but oh well) which they can populate with error messages or the like. After the Parser thread has executed, it grabs those messages and handles them . Java FX expressly forbids other threads from modifying a Stage or its sub-nodes. We don.t allow multiple parsing threads to spawn at once, as that would be silly and superfluous, not to mention slow down the process dramatically. The Threads are managed via a separate Thread Factory Class

### Error Reporting

There are three ways to report errors in the GUI.

1. As discussed, the output panel gives some error messages, though this is typically reserved for when running a project.

2. Also as discussed, rich text can be used to indicate a bad token; when the scanner finds a LEX_ERROR, that word is bolded, underlined, and set in red.

3. We also involve numbers, which are displayed to the right of the text region for coding convenience. When the parser or Semantic Analyzer find an error, the line number of the error appears in pink. Hover over that line number generates a popup (which fades over time, or can closed with escape) which displays the error message. Current reports include Parser errors; i.e., code that doesn't match the grammar, duplicate variable declarations, lines that are more than 90 characters long (a stylistic complaint), undeclared variables or methods, undeclared types, and others. These errors do not stop the compiler from running, should you try and execute the project.

_Figure 2: Example error balloons in semantic analysis. In the first image, the author successfully instantiates an Object on line 11, but on line 12, Violet detects the meaningless type "Shmobject". In the second image, the author successfully declares an integer "x" overwriting the field "x" in its scope, but on line 8, Violet detects a duplicate variable detection._ 

![Error detection of undeclared object types](https://github.com/matty-l/Violet1.1/blob/master/docs/balloon1.png)

![Error detection of duplicate variable declaration](https://github.com/matty-l/Violet1.1/blob/master/docs/balloon2.png)

### Dialogs

Various dialogs are accessible, all of which are covered in full detail in this section.

**Finding And Replacing**

One of the most important of these dialogs is the find/replace dialog, accessible through _Menu→Program→Find_ or by pressing _Ctrl+F_ (Note that Ctrl and ⌘ are interchangeable). 

_Figure 3: Search Dialog open, highlighting the word "Object" wherever it appears in the open file, case sensitively_

![Find dialog](https://github.com/matty-l/Violet1.1/blob/master/docs/FindDialog.png)

In this dialog, the features are self-evident. Typing into the top entry field will dynamically highlight all matches; clicking Enter/Return or the Find Next button will highlight the next matching token. Finding is done on token, not inner/inter-token basis only. All options can be combined; i.e., Regex, Case Sensitive searches are allowable. The “This File Only” option is not de-selectable in this version. The subtle blue buttons on the bottom alter the opacity of the window. Replacing operates as expected.

**Replacement Implementation**

It would be trivial to implement replacement on the TextArea level, especially “Replace All”; simply going into the underlying TextArea and using String methods would accomplish this in a matter of lines. We use a much more extensible system, which will be applied in the next section to local refactoring.

Another inelegance of the above proposal is that it involves altering the RichTextArea class directly in a nontrivial way, when in fact we are implementing something particular to our extending SmartRichTextArea. In this way, we would strongly prefer to modify the “getStartModifier” and getEndModifer” methods that are protected-accessible in the subclass, rather than its parent.

Thus, opting to “Find” a given input does nothing but create a SearchToken, and mark it within the SmartTextArea. This immutable token is solicited on the next update loop through at each getStartModifier; a static method in an auxiliary class validates, **using double dispatch against the token**, whether the given string is matched. If so, it either highlights or replaces it. Adding more functionalities to the search is in this way a trivial extension, with no more time required than to add an new enumerated type to the SearchToken and implement the given matching method.

**Local Refactoring**

In this way, local (within a class) refactoring becomes manageable. Once the parse has completed at least once, pressing _Alt+Enter_ will bring up the Refactor Dialog, which allows local refactoring.

_Figure 4: Refactor Dialog opened, ready to refactor locally the field "data" into "myData"_

![Refactor Dialog](https://github.com/matty-l/Violet1.1/blob/master/docs/RefactorDialog.png)

The user navigates the caret to be placed directly before, or in the middle of a variable (methods, operators, etc., cannot be refactored by this dialog). The user then types the new variable name and clicks enter – if the refactoring is successful, then all references to that variable (not all variables by that name), are updated; otherwise, nothing happens. This is done by using the same, SearchToken double-dispatch methodology from the previous section and the ClassTree which is constructed at parse time.

**Settings Dialog**

The Settings Dialog is mentioned earlier – it enables the user to disable parsing, and change the color scheme as they see fit. It, as a matter of preference, does not save these settings in between sessions. The interface is accessible through Menu → Settings, and accepts any verbal or hexadecimal color encoding. Below is an example

![Settings Dialog](https://github.com/matty-l/Violet1.1/blob/master/docs/Settings.png)

Neural Evaluation Dialog

The Stasticial Neural Evaluation-Addressing Capturer (S.N.E.A.K [5]), accessible by pressing Ctrl+G once the parse has completed at least once, generates a set of statistical advice about your code.

The dialog is a self-designed neural network, the details of the structure of which are discussed in its respective section. The network, a self-organizing map, is premised on unsupervised learning. The system is pre-trained on the built-in Java classes and iterated to a medium-well (a compromise degree that errs towards over-training). The closest vectorization of built-in code to your code is determined by the network. Then, the magnitude of the difference between the respective terms of the vectorizations is used to evaluate whether particular node types are under or over-used.

In Appendix B, we discuss the method of class-tree vectorization. The important thing is that the methodology produces from a class tree a finite vector representing the class with terms between 0 and 1 (as required by the input to an SOM). Although mathematically the vectorization function should be injective, we settle on weak injectivity for ease of coding, as discussed in the appropriate section. 

The effectiveness is based on one key principle: **there is a quantifiable structural component to elegance**. We attempt here, without rigidly understanding that quantization, to analyze and make use of it.

_Figure 6: Code statistics for a test class with an exaggerated number of conditional statements_

![Neural Code Statistics](https://github.com/matty-l/Violet1.1/blob/master/docs/CodeStats.png)

### Summary of Important Accelerators ("Hot-Keys")

Figure 7: Summary of Important Accelerators

| Keys          | Effect        |
| ------------- |:-------------:|
| Ctrl+S        | Save Project  |
| Ctrl+L        | Load Project  |
| Ctrl+W        | Close Tab     |
| Ctrl+F        | Find/Replace  |
| Ctrl+N        | New Tab       |
| Ctrl+C        | Copy Text     |
| Ctrl+V        | Paste Text    |
| Ctrl+G        | Code Analysis |
| Alt+F4        | Close Program |
| Alt+Enter     | Refactor      |

### Handling Internal Exceptions

The interface uses several tools to report an eclectic range of possible errors that happen internally, independent of user code. These are summarized in the following table

Figure 8: Directory of exceptions thrown and their handling

| Method of Handling   | Type of Problem           | Possible Cause |
| -------------------- |-------------------------| --------------|
| Output Panel         | Built-in loading problem           | Missing Lang directory or jr.rt; IO failure; JVM cannot dynamically load String class. (These are posted at program execution) |
| Pop-Up               | Neural Construction                | Can only occur if retraining the Neural Network, which should not be done by user.  |
| Written to Error Log | All **known** possible errors      | Io problem reading and writing protected or in-use data; Important visitor cannot find class object relating to class; Built-in class compile has a failure; Close-request fails for top-level DesktopController; Preferences critically corrupted; Neural Netowrk experienced a failure, like mismatched matrix dimensionality due to corrupted code or mismatched program versions |
| Internal Observable  | Intermediary logs                  |    (These are non-printed logs that have not yet been displayed). E.g., missing lang log in-between program executions. |
| Ignore               | [1] FX Null Pointer. [2] Preferences/last open file or directory missing      |    [1] Nobody but god knows. [2] Somebody deleted or moved a file or folder that was open last time.  |
| Crash the Program    | [1] Unexpected Critical Exceptions. [2] Missing Neural Matrix. [3] Missing .class file      |    [1] If I know I'd fix 'em [2] Somebody deleted the pre-trained matrix. [3] Somebody deleted a file critical to the program's execution. |
| Other                | Non-terminating loop on alternate thread      |    See "Early Parse-Forest Failure |

***

## Footnotes

[1] In order to highlight the text. They are not abstract, so not technically required

[2] The word "grossly" here is a thin guise over my bias. I did review the new mechanism and it seemed very hard to work with. If I change my mind about that later, don't hold it against me, please

[3] I've been told the \<pre\> tag might alleviate this bother, though I haven't been able to implement that

[4] Read: InteliJ has a "refactor" for that anyway

[5] The letter K is substituted in place of the letter C for obvious reasons