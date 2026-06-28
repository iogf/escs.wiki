External plugins that implements modes or change built-in  keystroke's 
handles should use the concept of keystroke placeholders to avoid conflicts 
with existing built-in nor thirdy-party plugins also allowing better 
customization of keystrokes map.

The below plugin implements the Falcon mode thus it makes usage of a 
keystroke/event placeholder for further user customization.

```python
from escs_falcon import FalconNS, Falcon
from cspkg.plugins.normal_mode import Normal

class FalconNS(Namespace):
    pass

class Falcon(Plugin):
    def __init__(self, xstr):
        self.add_kmap(FalconNS, Normal, 
            '<Falcon-Switch-Mode>', self.do_stuff)

        # It is optional to use placeholders since escs_falcon 
        # implements Falcon mode.
        self.add_kmap(FalconNS, Falcon, '<Key-f>', self.do_stuff)

```

**Note: Keystroke placeholder's names should start with the plugin name then a string
that is exposing its functionality.**

Could be configured in your escsrc with.

```python
chkmap(FalconNS, (Normal, '<Falcon-Switch-Mode>'), (Normal, '<Key-1>'))
```

The chkmap calls should be added in the beginning of the escsrc file.
It would be loaded/imported with.

```python
import escs_falcon
load_module(escs_falcon)
```

As a rule of thumb, plugins that map handles to built-in keystrokes 
or it depends on other external plugins to implement functionality should use
placeholders to avoid keystroke conflicts.

Let us consider someone has implemented a mode named Snake and also added keystrokes
to perform some actions. The plugin was packaged and shared around internet, users would
download it through pip. 

The Snake mode is for working with a programming language and you decided
you want to implement a plugin that has keystrokes to do some cool 
stuff when your Escs is in Snake mode. 

Your plugin will be named wings it will added functionality to the `escs_snake`
plugin that implements a Snake mode with some cool operations.


You first installs the plugin that implements the Snake mode.

```python
    pip install escs_snake
```

Then you load it in your escsrc file so you are ready to implement your plugin that 
will be named `escs_wings`. In such case you'll use placeholders as well.

```python
from escs_sneak import Snake

class WingsNS(Namespace):
    pass

class Wings(Plugin):
    def __init__(self, xstr):
        # As Snake mode is implemented off Wings then we use a placeholder
        # for users customization.
        self.add_kmap(WingsNS, Snake, '<Wings-Do-Stuff>', self.do_stuff)
```

Users would import and change `<Wings-Do-Stuff>` placeholder to the most suitable keystroke according
with their needs.


