### Highlighting code

The Escs syntax highlight plugin works for all languages that python pygments library works for.
In order to highligh the inserted text based on the file extension, just press:

    <Escape>

### Changing syntax highlight style

The Escs syntax highlight plugin uses pygments to highlight source code so it is possible to use
python pygments styles with Escs. Check out python pygments syntax highlight styles.

In the Escsrc file, uncomment the lines that import the default style and do the import of the
desired style as shown below.

The following themes are available.

~~~python
from cspkg.plugins.syntax.spider import Spider

# Check out more pygments styles.
# from pygments.styles.emacs import EmacsStyle
# from pygments.styles.murphy import MurphyStyle
# from pygments.styles.abap import AbapStyle
# from pygments.styles.borland import BorlandStyle
# from pygments.styles.fruity import FruityStyle
# from pygments.styles.colorful import ColorfulStyle
# from pygments.styles.tango import TangoStyle
# from pygments.styles.trac import TracStyle
# from pygments.styles.igor import IgorStyle
# from pygments.styles.paraiso_dark import ParaisoDarkStyle
# from pygments.styles.vim import VimStyle
# from cspkg.plugins.syntax.shark_style import SharkStyle
# from cspkg.plugins.syntax.random_style import random_style

# Import and configure EscsStyle to highligh code.
from cspkg.plugins.syntax.escs_style import EscsStyle
Spider.c_style(EscsStyle)
load_cls(Spider)
~~~


### Creating new syntax highlight styles

It is possible to implement new syntax highlight styles and do the import from the Escsrc file.
As Escs uses python pygments to do syntax highlight, check out creation of new styles from python
pygments.



