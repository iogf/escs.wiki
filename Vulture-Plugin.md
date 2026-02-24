Escs integrates with Vulture that is used to find and remove unused or dead code.

It has to be first enabled in the ~/.escs/escsrc file.

Search and Just uncomment the lines below.

     # Perform python code analysis to find unused code. 
     # It uses vulture lib.
     # from cspkg.plugins.vulture import Vulture
     # path = '/path/to/vulture'
     # Vulture.c_path(path)
     # load_module(Vulture)    
     

The following keystrokes are available in Python mode.

Check module.

    <Key-d>

Check the whole project path (it uses version system folders as reference to
find project root path).

    <Key-g>

Display previous results.

    <Key-f>

The results are displayed on a listbox and can be used to visit
where it found issues.

Once the results are displayed just press return to visit the files.

The following keys are used to set selection up/down.

Move selection down.

    <Key-j>


Move selection up.

    <Key-k>