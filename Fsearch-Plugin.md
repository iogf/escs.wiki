The Fsearch plugin is used to searches for files it uses the unix locate
command.

The results of the execution of the locate command are dumped in the
current Xstr instance.

It demands to first uncomment the lines below in your ~/.escs/escsrc file.

    # Search for filenames using unix locate command.
    # It dumps the results in the current Xstr instance.
    
    # from cspkg.plugins import fsearch
    # load_module(fsearch)
    
In order to perform a search just press the key in Normal mode.

    <Key-C>

For reloading the results just press in Normal mode.

    <Key-S>

The Fsearch plugin plays a better role with Mc plugin in order to browse directories
or open files whose path is under the cursor.
