# Section 1: The GUI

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
