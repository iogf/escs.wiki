Escs integrates with Pyflakes to find errors, Pyflakes is an analsysis tool. 

For Pyflakes usage it demands to first enable it in your ~/.escs/escsrc file.
For such just find and uncomment the lines below.

    # Keystrokes to perform static analysis. 
    # It uses pyflakes framework.
    
    # from cspkg.plugins.pyflakes import Pyflakes
    # path = '/path/to/pyflakes'
    # Pyflakes.c_path(path)
    # load_cls(Pyflakes)
    
The following keystrokes are available in Python mode.

Check module.

    <Key-l>

Display results.

    <Key-h>

Check the whole project.

    <Key-L>

The project path is based on version system base folders.
