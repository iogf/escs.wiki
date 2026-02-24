The Fsniffer plugin is used to locate files using the unix locate command.
The results are shown on a modal dialog window.

It demands to have the following lines to be uncommented in your ~/.escs/escsrc file.

    # It is used to open files quickly. 
    # It makes usage of unix locate program. The results
    # are displayed on an option window.
    
    # from cspkg.plugins import fsniffer
    # load_module(fsniffer)
    
Given the following string.

    user lo screen

It would search for.

    user.+lo.+screen

Which would find files whose path are like.

    user/downloads/screenshot.jpg

The following keystrokes are implemented.

Display results in Main mode.

    <Alt-t>

That displays a listbox that contains all the possible matches.

Find files.

    <Alt-y>

Once the pattern is inserted then return is pressed it performs the file name search
then it displays the matches. Such a keystroke works in Main mode as well.

