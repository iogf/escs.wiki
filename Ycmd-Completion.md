Escs implements auto completion through Ycmd, it is possible to get auto completion
support for all languages that Ycmd supports.

### Install

For installing ycmd you can follow the steps on:

https://github.com/ycm-core/ycmd

You can also install youcoompleteme vim plugin it would ship Ycmd together.

Once Ycmd is installed it is time to set up the Escs plugin. For such just find the lines
in your ~/.Escs/Escsrc file.

    # Auto completion using ycmd. 
    # Warning: Don't use it with jedi auto completion.
    # from cspkg.plugins.ycmd.client import YcmdCompletion
    
    # When port is None it lets the OS to find 
    # an unused port.
    # path = '/home/user/projects/ycmd-code/'
    # port = None
    # 
    # YcmdCompletion.c_autoload_xconf(False)
    # YcmdCompletion.c_path(path)
    # YcmdCompletion.c_port(port)
    # YcmdCompletion.init_dconf()
    # YcmdCompletion.setup()
    # 
    # load_cls(YcmdCompletion)    
    
Then umcomment and set up your Ycmd package path. 

### Settings

Some projects may demand extra conf. The Escs ycmd plugin allows you to generate a file
where you define extra options for ycmd to work.

The command:

   Command: lycm(path=None)
   Description: Create a .ycm_extra_conf.py in the specified folder path. When
   path is not specified it creates in the user home dir.

Would do the job for you. The extra conf file can be created per project but you can use
a default one in your home dir.

For knowing more about extra conf for Ycmd just check the project page. You would also
find documentation in some vim forums.

**Note:**

When you're getting unexpected results with ycmd then you can ask it for debugging results:

   Command: dycm()
   Description: Ask ycmd to print debug information. It is mostly useful when setting up
   config for some completion engines.

Would print the debug info on sys.stdout so you can read the info by pressing:

    <Alt-q>

In Main mode.
   
### Usage

In order to use Ycmd in a given Xstr instance it demands to be first
enabled. For such just switch to the Xstr instance that you want to get
Ycmd enabled then hit the following keystroke in Extra mode.

Just hit:
    <Key-n>

That will show a message on the status that Ycmd was enabled for that filename.

Once it was enabled then you can start using Ycmd for completions with the following keystroke
below it works in Extra mode as well. 

    <Key-period>


It would be enough to popup a window with the possible completions
for the word under the cursor.

**Note:** For getting in Extra mode just press the key below in Main mode.

    <Alt-v>

