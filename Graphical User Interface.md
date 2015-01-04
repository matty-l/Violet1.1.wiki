# Section 1: The GUI

## Directory Panel

The directory panel is the leftmost frame, and it displays the files and folders with their respective icons in the current directory. Clicking on a folder opens the folder in the frame; clicking on a file opens the file in the Text Editor region (clicking on an open folder closes it). Files and folders that cannot be opened are marked as such. The filter field in the bottom of the area restricts the files shown to the ones that contain the filtered phrase; the panel is dynamically updated with input from the filter. The Choose Directory button brings up the standard dialog window for navigating to a directory, and switches the top-level directory in the frame to the chosen folder. The directory panel remembers the last top-level directory visited and automatically restores it at session start-up

_**Figure 1**: The interface for project Violet, featuring a "Settings" dialog shown on the "Info" tab. The preferences tab allows for disabling of the background parser, and the "Ascetic" tab allows for changing the colors of all features (foreground, background, keywords, etc.) The Grammar options are shown, currently including Java 7, C88, and Bantam Java (C88 not in image). A fully functional ArrayList, shown with field highlighting, was entirely coded in this IDE, and is shown in the main text area._
![Violet Interface](https://github.com/matty-l/Violet1.1/blob/master/docs/Interface1.png)

## Output Panel

The output panel displays system messages and the result from running a program. Messages can be passed to a static error handler method accompanied by a Normal, Warning, or Error signature, and are colorized accordingly. When running the program, the results of execution are displayed here, with compilation errors and runtime exception displaying under the Error classification.

This panel is designed from the Observer Pattern. FX properties in the error handling class are updated to register changes in error message status or severity; the output agent is notified of those changes and displays them in this panel. In this way, the expert pattern is better fulfilled; an agent that might want to display a message does not need to have the capacity to display that message. Furthermore, it does not need the unnecessary forward linkage to the error handler – it simply needs the appropriate properties, and the error handler will watch it for changes. Anyone else who might want to act when those errors occur - e.g., if a change in text color were to occur around the erroneous areas – is also privy to that information without unnecessary linkages.

As the interface is only updatable from the FX thread per Java FX rules, this use of the observer pattern facilitates the reporting of error messages from separate threads by adding a delay between the interaction in which the FX thread can grab information from the parallel evaluation. This will be seen in more detail later.