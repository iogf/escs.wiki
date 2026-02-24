Escs integrates with Python Mypy that is a static type checker.

First enable it in your ~/.escs/escsrc file. 
For such find and uncomment the lines below.

    # Keystrokes to perform type checking 
    # in python code it uses mypy.
    
    # from cspkg.plugins.mypy import Mypy
    # path = '/path/to/mypy'
    # Mypy.c_path(path)
    # load_cls(Mypy)
    
The following keystrokes are available in Python mode.

Check module.

    <Key-k>

Display results.

    <Key-o>

Check whole project.

    <Key-K>

The root project path is determined based on version system folders.


