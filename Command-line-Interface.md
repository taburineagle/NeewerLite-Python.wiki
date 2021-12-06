_Prerequisites needed for the CLI: **Bleak**_

NeewerLite-Python has a command-line interface that allows communication with Neewer lights without needing to use the normal GUI, which simplifies some installations.  If you're using a more bare-bones setup (like a Raspberry Pi with only a command-line interface which can't use GUI-based programs), you can install Bleak, forego installing the PySide2 package and still use NeewerLite-Python to control lights from the command line.

To use the CLI version of NeewerLite-Python, use the --cli parameter when you launch the program.  For a simple example:

`python3 ./NeewerLite-Python.py --cli`

**Other parameters available for CLI mode:**

`--light=` - the MAC address of the light you want to control

`--mode=` - the mode parameter specifies which mode to use (possible options are **CCT**, **HSI**, **ANM** or **SCENE**)

`--silent` - start NeewerLite-Python in "quiet" mode, which prints fewer debug messages to the console

**CCT mode-specific parameters:**

`--temp=` or `--temperature=` - the color temperature to set the current light to (from **3200K-8500K**, if your light supports the higher temperatures)

`--bri=` or `--brightness=` or `--intensity=` - how bright to set the light (from **0-100**)

**HSI mode-specific parameters:**

`--hue=` - the color hue to set the light to (from **0-360**º)

`--sat=` or `--saturation=` - the saturation (color intensity) to set the light to (from **0-100**)

`--bri=` or `--brightness=` or `--intensity=` - how bright to set the light (from **0-100**)

**ANM/SCENE mode-specific parameters:**

`--scene=` or `--animation=` - Which animation to use (from **1-9**)

`--bri=` or `--brightness=` or `--intensity=` - how bright to set the light (from **0-100**)

**Examples:**