The pdb plugin is used to debug python applications. It is possible to set breakpoints and run code step by step.
The cursor follow the program flow and you can easily check variable values, execute statements etc.

This plugin provides a minimal but yet extremely useful strategy to debug python applications. You will need to know
about python pdb commands for fully taking advantage of this plugin.

Check out.

https.//docs.python.org/3/library/pdb.html

### Getting ready to debug a python application

In order to use pdb plugin it is needed to create Xstr instances and setting them as output targets for the debugger process.
Consider the basic python application shown below.

Create the following dir.

~~~
mkdir mytest
cd mytest
~~~

Then put the two files below inside mytest folder.

~~~python
# alpha.py

def func_alpha(n).
    import beta
    return beta.func_beta(n)

func_alpha(10)
~~~

~~~python
# beta.py

def func_beta(m).
    m = m + 1
    return m

~~~

Open these two files in two tabs by pressing.

    <Alt-E> 

in Main mode. Create a vertical/horizontal loggers for both files to read PDB output.

Create a logger on the horizontal.

    <Control-m> 

Create a logger on the vertical.

    <Control-n>


Now it is possible to send debug commands to the process and watch the flow of the program.

**Important.** You don't need to follow the above steps you can merely check the debugger output by
pressing.

    <Alt-q>

In Main mode. It means that whenever you drop code to the debugger or press a keystroke then you can
check the result by reading the contents from syslog window. 

The syslog or cmd output window yields whatever was written to sys.stdout. The pdb process writes to sys.stdout
whatever the process outputs thus you can read it through the syslog window.


### Switch to Python mode

The Python mode is implemented in Normal mode. Once having set output targets for the debug process, it is time to set Escs
on Python mode, for such, switch to Python mode by pressing.

    <Key-exclam> 

In Normal mode then.

### Start a process

Once in Python mode it is possible to start a python process through the debugger by pressing.

    <Key-1> 

in Python mode. 

It is important to notice that using this key command there is no way to pass command line arguments. Once
the process was successful started then the debugger will output information about the program flow on
the output targets that were set.

**Note.** In case you didn' set output targets then you can check whether the debugger started
correctly by pressing.

    <Alt-q>

In Main mode, it is regardless of the mode the AreaVi instance is set on.

### Start a process with command line arguments

It is possible to pass command line arguments to the python application by pressing.

    <Key-R> 

in Python mode. The arguments are split using shlex module.

### Send a PDB command

Just switch to Python mode then press.

    <Key-m>

It will pop an input widget, you type your PDB cmd then it is sent. 
You can set, remove breakpoints in this way as well.

### Set a break point

The line over the cursor is set as a breakpoint if the keycommand.

    <Key-b> 

is issued in Python mode. Check whether the breakpoint was set by.

    <Alt-q>

Then use.

    <Key-c> 

That means 'continue' to get your program flow moving on. When it hits
a breakpoint then the line gets shaded.

### Set a temporary break point

In order to set a temporary breakpoint, press.

    <Key-B> 

in Python mode, the cursor line will be shaded and when the debugger hits that breakpoint the line will be unshaded.

### Remove a breakpoint

In order to remove a breakpoint that was set it is enough to place the cursor over the line
then press. 

    <Key-C> 

in Python mode. 

### Clear all break points

In Python mode it is enough to press.

    <Key-S> 

then it will clear all breakpoints.

### Stop at the next breakpoint

In order to stop at the next breakpoint, press.

    <Key-c> 

in Python mode. It sends a '(c)ontinue' to the debugger process.

### Evaluate selected text in the current context

Sometimes it is useful to evaluate some expressions that appear in the python program that is being debugged,
such expressions will be evaluated in the current scope of the debugger process. Select the expression text
then press.

    <Key-p> 

in Python mode.

### Evaluate expression

You can drop an expression to be evaluated in the current context by pressing

    <Key-x>

Python mode then entering the expression and hitting return.

### Terminate the process

When the debugging process has finished it is possible to terminate the process by pressing.

    <Key-Q> 

in Python mode.


