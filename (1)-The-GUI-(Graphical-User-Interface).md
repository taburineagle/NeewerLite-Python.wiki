_Prerequisites needed for the CLI: **Bleak**, **PySide2**_

The default way to use NeewerLite-Python is through the GUI, a graphical look at the lights NeewerLite-Python can control, what their last set mode was, and the controls to change either individual or multiple lights modes, color temperatures, brightness levels and more.  To use the GUI, you need the PySide2 Python library installed.

Here is an overview of the GUI, from top to bottom:

**The Scan/Rescan button**

[[images/button_Scan.png]] [[images/button_rescan.png]] 

Tells NeewerLite-Python to scan for any lights in the range of your computer.  If you've already run the scan once, the button text changes to "Re-scan", letting you scan for nearby lights again.

**The Connect button**

[[images/button_Connect.png]] 

Forces a linking attempt for lights that may have not linked properly.  If there is an error connecting to a light initially, clicking on this button will try to link the light (or lights, if you have multiple lights selected) another time.  If you have a light that's already been linked and click on the Connect button, it will just report back that the light is already linked.

**The Light Selector**

[[images/lightselector.png]]

The Light Selector lets you choose the lights you want to work with.  You can select individual lights by clicking on one entry in the list, multiple lights by holding Ctrl down and clicking each one you want to control, or select all of them at once by hitting Ctrl-A (or Command-A, if you're on MacOS).  Once you have your lights selected, you can hit the Connect button to try linking to each of the lights you have selected, or move the sliders in the various color modes to change the current color mode that the light is using.