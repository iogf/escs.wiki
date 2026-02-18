Range selection in Escs works in a simple manner. First one drops a mark that is used
as reference for the selection.

Drop selection mark in Normal mode.

    <Key-g>


After dropping the selection mark it just uses the keystroke below in Normal mode
to select the range of text from the selection mark to the cursor position.


    <Key-v>

In order to remove the selected text one just press the keystroke below in Normal mode.

    <Key-x>

The previous keystroke removes selection from the selection mark to the cursor position.

As clarification, consider dropping a selection mark on 1.3 then moving the cursor
to the position 2.4 after that if you press.

    <Key-v>

It selects the range from 1.3 to 2.4. What it was necessary to get just the range 1.6 to 2.4
to be selected? Just move the cursor to position 1.6 then press.

    <Key-x>

That will remove selection from 1.3 to 1.6.