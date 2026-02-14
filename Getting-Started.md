
## Basic Modes

The most important modes of Escs are Normal and Insert. There are other 
modes like Python, Golang etc. In order to get used to Escs it is necessary
to know how to change between modes also learn some concepts.

Escs is an editor that makes only usage of the keyboard to do editting of
files. When a keystroke is issued it executes an operation based on the
actual mode it is on.

Start Escs with the following command. The option `-v` starts it in verbose mode.

    escs -v

Escs will be initially in Normal mode. Issue the following keystroke.

    <Key-i>

**Note:** Escs displays on the statusbar the mode it is in. You will notice
that it changes from Normal to Insert.

It will change the editor to Insert mode where it is possible to insert text.
Type something then press the keystroke below to switch back to Normal mode.

    <Escape>

Let us practice a little bit switching modes. Press the keystroke below in
Normal mode.

    <Key-exclam>

That will switch Escs to Python mode, you will notice it on the statusbar.
This mode implements several tools to work with Python code.

There are other modes for programming languages like C, Golang etc. These modes are
implemented in Normal mode. Switch back to Normal mode with.

    <Escape>

So we have learnt a little bit about modes. Switch to Insert mode.

    <Key-i>

Then type.

    This is a line.
    This is another line.

Switch back to Normal mode.

    <Escape>

Escs has also the concept of global keystrokes, the functionality of these keystrokes remain the same
regardless of the minor mode Escs is in. The previous modes Normal, Insert are minor modes.

## Character Jumps

The cursor is one of the most important things in Escs. In order to move
it around one uses the following keystrokes.

Move cursor up.

    <Key-k>

Move cursor down.

    <Key-j>

Move cursor to the right.

    <Key-h>

Move cursor to the left.

    <Key-l>

For a matter of practicing just try inserting content then getting back to Normal mode to practice
these keystrokes in case you aren't coming from Vim.

One of the strongest keys in modal editors it is that using keys it makes easy to get stuff done
because you don't need to use mouse to scroll up/down nor to search for functionalities.

## Line Start/End Jumps

The line jumps are a quick mean to place the cursor at the beginning or end of a line.
Get in Insert mode with:

    <Key-i>

Type the following text.

    He who has a why to live for can bear almost any how.

Then switch to Normal mode and place the cursor at the middle of that line
by using the keystrokes to move cursor left/right. 

Jump to the beginning of the line.

    <Key-o>

Jump to the end of the line.

    <Key-p>

Try practicing these keystrokes.

## Text Start/End Jumps

When using a regular editor one would have to grab the mouse then scroll the page to get in the beginning/end
of the file that is being edited. In Escs it is a matter of issuing a keystroke.

Get in Insert mode.

    <Key-i>

Add the following content.

    That which does not kill us makes us stronger.
    He who has a why to live for can bear almost any how.
    You must have chaos within you to give birth to a dancing star.
    Become who you are.
    
Use the following keystrokes to jump to the beginning/end of the text.

Place cursor at the beginning of the text.

    <Key-s>

Place cursor at the end of the text.

    <Key-c>

## Word Jumps

In order to jump one word left/right one can use the following keystrokes.

Move cursor one word left.

    <Alt-h>


Move cursor one word right.

    <Alt-l>

These previous keystrokes work regardless of the mode Escs is in. 
They work in primary mode state i.e Main.

## Line Remotion

I use this one a lot. Switch to Normal mode then place the cursor at a given line, then press:

    <Key-D>

It will delete the line.
 
## Line Insertion

These are used as shorthand for switching to Insert mode.

This command works in Normal mode, it inserts a blank line above the cursor position
then puts Escs in Insert mode. 

Place the cursor over a non blank line then press:

    <Key-n>

As the keycommand to insert a blank line up, this one works in normal mode. 

Place the cursor over a line then press:

    <Key-m>

It will insert a blank line below the cursor line then put Escs in Insert mode.

