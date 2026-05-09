Anchors are like text marks that are dropped in the text regions
to jump back to them later.

Escs implements two modes to achieve it is Jump and Drop.

Once entering Drop mode in Main mode with.

    <Alt-bracketleft>

It will change the statusbar mode field to Drop then whatever keystroke
is pressed it will drop a mark at the cursor position.

Consider pressing.

    <Key-j>

In Drop mode then jump to the beginning of the file in Normal mode with.

    <Key-s>

Now switch to Jump mode with.

    <Alt-bracketright>

Then press.

    <Key-j>

It will make the cursor jump back to the position where it was dropped the mark j.
These keystrokes work in Main mode, it changes the minor mode to Jump or Drop accordingly.

When a mark is left it switches back to Normal mode, the same occurs after pressing a key in Jump
mode.