Escs gives support to use LSP's servers in a built-in manner. A LSP server
can offer several tools like auto-completion or even code formatting for a given language.

There are several modes for working with a variety of programming languages in Escs.
It has built-in plugins for Jedi, Ycmd, Mypy, Pyflakes and others, these tools are used 
through modes like the built-in Python mode. 

A language server usually joins several tools into a single tool e.g Python LSP Server 
that supports Rope, Jedi, Pylint etc. There are several LSP servers that might offer the same
set of functionalities it turns possible the idea of choosing a specific LSP server for a given
LSP's method/feature.

Escs offer auto completion through Ycmd in Extra mode It just demands to press the keystroke below
to have completions for a given word.

    <Key-period>

Some LSP servers couldn't offer all features but yet share some functionality thus Escs
approaches solving such a problem through plugins that implement functionalities separately.
There are built-in plugins like.

    lsp_completion
        **Used for auto-completion.**
    lsp_resolve
        **Used to additional info for a completion item.**
    lsp_hover 
        **Fetch docs/types for a symbol.**
    lsp_sighelp
        **Fetch function parameter docs.**
    lsp_action
        **Used to fix/refactor for a code range.**
    lsp_rename
        **Used to rename symbols across a project.**
    lsp_definition
        **Find definition.**
    lsp_typedef
        **Find type definition.**
    lsp_declaration
        **Find declaration.**
    lsp_impl
        **Find implementation.**
    lsp_refs
        **Find all references.**
    lsp_docsym
        **List symbols (classes, methods).**
    lsp_symbol
        **Find symbols across a workspace.**
    lsp_diagnostics
        **Report errors from the server.**
    lsp_docfmt
        **Format entire document.**
    lsp_rangefmt
        **Format a document range.**
    lsp_typefmt
        **Format as the user types.**
    lsp_find
        **Used to find occurrences for a symbol.**
    lsp_token
        **Used to do Syntax Highghting.**

it allows to use a given server for word completion but other one to check errors. In order to use
LSP features it demands to define a given lsp plugin for a given pair of language/server. As a matter of clarification
suppose you want to use auto completion in Python/Golang files using pylsp and gopls servers for such just 
add the lines to your escsrc file.

    from cspkg.plugins.lsp_completion import LspCompletion
    from cspkg.plugins.python_mode import Python
    from cspkg.plugins.golang_mode import Golang

    confs = {Python: '/path/to/pylsp',
    Golang: '/path/to/gopls'}

    LspCompletion.c_apps(confs)
    load_cls(LspCompletion)

Escs provides built-in support for programming language tools through modes. Take as example 
the Python mode that implements several tools to work with Python files. The code above allows using 
auto completion for working with Python, Golang files using either Python or Golang mode. 

The kesytrokes to do completion are the same in both Golang or Python mode, such scheme should be applied 
along other programming modes as it occurs with debuggers and its keystrokes scheme.

Support for specific document types through third-party plugins could be added with the addition
of new modes. Escs doesn't have a built-in mode for working with Scheme but In case you decided to use escs LSP features 
with scheme programming language then it would be a matter of implementing a mode then proceeding as in the example above.

**Note: Check how to extend Escs with modes**

The auto completion keystroke would be available in the Scheme mode through a scheme LSP server. The same approach would
work similarly for other LSP methods/features.

