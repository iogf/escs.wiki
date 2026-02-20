This plugin is useful to quickly jump to lines that contain a given set of specific words.

Consider the file below:

    This is a file that contains some words.
    It should work as an example for this plugin usage. Since it is a good file that has some words.
    This is another line of this file that contains words.
    This word is in this file since it is necessary as an example.

When pressing:

    <Control-c>
    
In Main mode it would prompt you to insert a string. Consider the string below being inserted:

    word file since
    
It will search for all lines that contain the three words in the pattern 
in regard to the number of occurrences. 

Whenever you press the key below in Main mode:

    <Control-v>
    
It will display the previous matches.