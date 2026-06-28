Escs builtin plugins follow a different approach other than external plugins
in regard to extending its functionalities with keystrokes or modes.

There are builtin plugins that implement modes on its own and plugins that extend existing
modes with keystrokes (e.g Normal, Main, Python) modes.

Initialization of builtin plugins is straight it demands merely importing the plugin module/class
then loading it with `load_module` or `load_class`.

The customization of keystrokes (i.e remaping keystrokes) is made with `chkmap` function in the beginning
of your escsrc file.

