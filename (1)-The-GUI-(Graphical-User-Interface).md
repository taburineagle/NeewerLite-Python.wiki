_Prerequisites needed for the GUI: **Bleak**, **PySide2**_

The default way to use NeewerLite-Python is through the GUI, a graphical look at the lights NeewerLite-Python can control, what their last set mode was, and the controls to change either individual or multiple lights' modes, color temperatures, brightness levels and more.  To use the GUI, you need the PySide2 Python library installed.

Here is an overview of the GUI, from top to bottom:

**The Turn Light(s) Off/On buttons**

[[images/button_turnOffOn.png]]

The Turn Light(s) Off/On buttons puts the selected light (or _lights_, if you have multiple lights selected) into standby (or "power saving") mode, or turns them back on from standby mode.  Standby mode effectively turns the lights "off", but they'll still stay linked to NeewerLite-Python and can be turned back on at any time.  **NOTE!:** Some exclusively battery-powered Neewer lights, such as the SL-80 and the RGB176, turn off completely after being in standby mode for a short period of time (about 5-7 minutes) - once they turn off, they _will_ unlink from NeewerLite-Python and must physically be turned back on and re-linked to be usable again in the program.  Some of the larger lights, such as the SNL/RGB-660 _don't_ do this, and technically stay in power saving mode (and still linked to NeewerLite-Python) until you choose to turn them back on again through the program.  Also, if you currently have no lights selected in NeewerLite-Python, these buttons will be greyed out.

**The Scan/Rescan button**

[[images/button_Scan.png]] [[images/button_rescan.png]] 

Tells NeewerLite-Python to scan for any lights in the range of your computer.  If you've already run the scan once, the button text changes to "Re-scan", letting you scan for nearby lights again.

**The Connect button**

[[images/button_Connect.png]] 

Forces a linking attempt for lights that may have not linked properly.  If there is an error connecting to a light initially, clicking on this button will try to link the light (or lights, if you have multiple lights selected) another time.  If you have a light that's already been linked and click on the Connect button, it will just report back that the light is already linked.

**The Light Selector**

[[images/lightselector.png]]

The Light Selector lets you choose the lights you want to work with.  The columns in the Light Selector are:

**The Light Name** column displays each light by its custom name (if there's one set for that light), its model type (such as "NEEWER-RGB660 PRO") and the detected signal level/RSSI from when the light was first detected (the closer to 0, the better the signal, the closer to -100, the weaker the signal)

**The MAC Address/GUID** column displays the MAC address (or if you're on MacOS, the GUID) of each light

**The Linked** column displays whether a light is linked (it will show LINKED), not linked (it will show NOT LINKED), and what the current power state (ON or STBY) and channel the light is currently using

The **Status** column displays information about the current light ("Waiting to send...", "Waiting to connect...", "Light turned off/on", etc.), as well as the last mode (and the specific settings about that mode) once you send a command to the light

**NOTE!:** If a light disconnects from NeewerLite-Python for whatever reason (it loses power, goes out of range, etc.) - the Linked and Status columns will be the first place that is shown, by saying "NOT LINKED" and "Light disconnected!", respectively.

You can select individual lights by clicking on one entry in the list, multiple lights by holding Ctrl down and clicking each one you want to control, or select all of them at once by hitting Ctrl-A (or Command-A, if you're on MacOS).  Once you have your lights selected, you can hit the Connect button to try linking to each of the lights you have selected, or move the sliders in the various color modes to change the current color mode that the light (or _lights_, again, if you have multiple ones selected) is using.

The **Custom Preset Buttons**

[[images/customPresets.png]]

_The example above shows several types of presets - a custom snapshot preset, a custom global preset, another custom snapshot preset, a default (preset) global snapshot, another custom snapshot preset, 2 default (preset) global presets, and a custom snapshot preset._

 The **Custom Preset Buttons** allow you to store and recall customized preset parameters to be used with one (or multiple) lights at the same time.  By default, every one of the 8 preset buttons is assigned a default _Global preset_, which affects all lights that are currently selected in the same way.  If no lights are selected when you click on a _Global preset_, all of the lights available to NeewerLite-Python will be auto-selected.

The standard default _Global presets_ are:

**1** - CCT mode / 5600K / 100% brightness
**2** - CCT mode / 3200K / 100% brightness
**3** - CCT mode / 5600K / 0% brightness _(technically **off** in terms of brightness)_
**4** - HSI mode / 0º hue / 100% saturation/ 20% intensity _(RED)_
**5** - HSI mode / 240º hue / 100% saturation/ 20% intensity _(BLUE)_
**6** - HSI mode / 120º hue / 100% saturation/ 20% intensity _(GREEN)_
**7** - HSI mode / 300º hue / 100% saturation/ 20% intensity _(PURPLE)_
**8** - HSI mode / 160º hue / 100% saturation/ 20% intensity _(CYAN)_

There are two different types of custom presets, _Global presets_ (like the pre-defined ones mentioned above) and _Snapshot presets_.  _Global presets_ (they are _Global_ because they effect everything selected in the same way) store one set of parameters that you can call up for multiple lights (for example, one preset might store _CCT mode, 5200K, 100% brightness_) and loads those parameters for every light that's currently selected in the light selector (or all of the lights currently available if none are selected).  _Snapshot presets_ (named that way because they store a _snapshot_ of a bunch of configuration settings at once) are much more flexible, because they store multiple sets of light parameters in one preset - so, for example, if you have 2 different backlights using 2 different HSI values, a foreground light using a CCT value for a spotlight, as well as a 4th light that you want to turn off, you can save all of the light(s) parameters of all 4 lights in one _Snapshot preset_ to recall all at once at a later time.

To store a new preset, right-click (or if you're on Mac and only have a one-button mouse, Control-click) and a dialog will ask you whether or not you want to save a _Global preset_, using the last parameters you've previously used or a _Snapshot preset_, which stores the last set parameter for each light individually.  When saving a _Snapshot preset_, you can also choose to save parameters for either all of the lights currently available, or (if you have one or more lights selected) just the lights you currently have selected.

To erase a custom preset and revert it back to the default setting, hold ALT down while right-clicking/Control-clicking a preset button.

To recall a preset, left-click on the button that contains the preset you'd like to load.  If you hover over a _Snapshot preset_, a tool tip will display the parameters for each light that preset will affect, along with highlighing the same lights in the light selector in light green.  If a light is stored in a _Snapshot preset_, but is not currently available to NeewerLite-Python (if it's currently turned off, for example), the tool tip will show "---LIGHT NOT AVAIALBLE AT THE MOMENT---" instead of the name/type of light that would normally show.

**The Mode Selector tabs** - The mode selector tabs let you switch the light (or lights, if you have multiple ones selected) into the various color modes, CCT (for color temperature and brightness only), HSI (Hue Saturation Intensity, for full color gamut control of lights that allow it), and ANM (or SCENE) mode (for specialized animations that some lights allow) - click on a tab to change the light's mode to that mode, and then drag the sliders in the various modes to change the values of the light.  Here are a look at the various color mode tabs -

**The CCT Mode tab**

[[images/tab_CCT.png]]

The CCT mode tab allows you to change the color temperature (from 3200ºK, which is colder white, to 5600º\*K, which is warmer white) and brightness in CCT mode (which is basically various shades of white, similar to a Frezzi with color temperature filters) - all Neewer lights with app control allow CCT mode, but some don't allow HSI mode, so this tab is always accessible.  The **Color Temperature** slider adjusts the current color temperature you're sending to the light, with a gradient underneath showing an approximation of the color temperature you're selecting.  The **Brightness** slider adjusts how bright the light is.

_\* - In addition to the normal operation in this mode, several Neewer lights (such as the SL-80) let you set the color temperature to a higher value than the default highest temperature of 5600ºK - for example, the SL-80 can go as high as 8300ºK.  So if you have the higher ranges turned on for the light you're controlling (settable in the Preferences tab, described below), NeewerLite-Python will attempt to send the higher color temp values once you slide past 5600ºK on the slider._

**The HSI Mode tab**

[[images/tab_HSI.png]]

The HSI mode tab allows you to change hue, saturation and intensity for Neewer lights that allow HSI control.  Bi-color lights (like the SNL-660) don't allow full color gamut control, so for lights that don't allow it, you can turn access to this tab on or off.  The **Hue** slider adjusts the current base color you're sending to the light, with a gradient underneath showing an approximation of which color you're selecting.  The **Saturation** control adjusts how "vibrant" the color is (so for slightly dimmer red, select a hue of 0 and adjust the saturation down a little bit.)  The **Intensity (Brightness)** slider adjusts how bright the light currently is (so you can have, for example, full-on red, but slightly darker, adjust the hue slider to 0, and the saturation to 100%, but turn the brightness down a little bit.)

**The Animation/Scene tab**

[[images/tab_ANM.png]]

The Animation/Scene mode tab allows you to load "scenes", which are pre-programmed animations for use with Neewer lights that support them.  Along with lights like the SNL-660 that don't allow HSI mode, they also won't allow ANM/SCENE modes, because they can't display multiple colors.  Most Neewer lights that support scenes let you use 9 separate ones, ranging from police sirens to lightning.  Clicking on the **scene button** tells the light to play that scene.  As before, the **Brightness** slider adjusts how bright the light is when displaying the scene.

**The Light Preferences tab**

[[images/tab_Prefs.png]]

The Light Preferences tab allows you to change preferences for individual lights.  You can give lights custom names (like "Spotlight", "Behind set", "Side fill", etc.), and change operational parameters.  **Allow wider range of color temperatures for the CCT slider** turns on the ability (for lights that support it, like the SL-80) to use a wider range of color temperatures with the CCT color temperature slider.  **This light can only use CCT mode** does two things - it turns off the HSI and ANM tabs for that specific light, and it sends the CCT information in a slightly different way (Bi-color lights, like the SNL-660, send the color temp/brightness data to those lights differently), which allows it to work with bi-color-only Neewer lights.  Saving the preferences creates a file with the same name as the MAC address (or, if you're on MacOS, the GUID) of that specific light, in a special folder called light_prefs in the directory that you have NeewerLite-Python installed in.

**The Global Preferences tab** _(new in 0.7)_

[[images/tab_GlobalPrefs.png]]

The Global Preferences tab allows you to change application-wide defaults for NeewerLite-Python.  The options available are:

**Scan for Neewer lights on program launch** - This option, when turned on, will automatically scan for Neewer lights in your area when you first launch the program.  If you turn this off, save the settings, and re-launch NeewerLite-Python, the program will launch but not look for lights without a manual scan.

**Automatically link to newly found lights** - This option will automatically attempt to link to any newly found Neewer lights, whether on launch or using a later manual scan.  Turned off, NeewerLite-Python will discover new lights, but you must manually link to them to be able to use them.

**Print debug information to the console** - This option will disable NeewerLite-Python posting status updates (the "Background Thread Running" messages, and other similar statuses) to the console.  It's helpful in most cases to leave this option turned on, but you can disable the messages if you'd rather.

**Remember the last parameters set for lights on exit** - This option saves the current mode (CCT/HSI/SCENE), as well as the current parameters for that mode (like color temperature, hue, saturation, brightness, scene, etc.) for each light in a "sidecar" file named after the current light's MAC address (or GUID for MacOS) inside a directory called `light_prefs`.  After finding lights in NeewerLite-Python, the program first looks for these custom files to set things up before adding the light to the light selector.  So you can leave a light in a specific mode, close the program, and launch it again 10 hours later exactly how it left off when you quit out.

**Maximum Number of retries** - This option determines how many times NeewerLite-Python will attempt operations (linking, etc.) in all 3 program modes (GUI, CLI and HTTP).

**Acceptable IPs to use for the HTTP Server** - This option determines the IP addresses NeewerLite-Python's HTTP server daemon will allow access from to disallow non-wanted access from outside addresses.  127.0.0.1 is included by default (the local machine's IP) to test the server out, along with some of the more common router IP ranges (192.168.\*.\* and 10.0.\*.\*).  Wildcards (ranges of IP addresses) are stored in the program as just blank spaces after the base IP address you want to add (so 192.168 is the same as 192.168.\*.\*, and 10.0 is the same as 10.0.\*.\*), and the HTTP server verifies each request from this list before granting access to control the lights the server has access to.  Please put one IP address (or IP wildcard) per line.

**Custom GUI Keyboard Shortcut Mapping** - The rest of the Global Preferences tab is dedicated to this section, allowing you set custom keyboard mappings for any of the shortcuts in the program (check out [(1.1) Keyboard Shortcuts (Hotkeys)](https://github.com/taburineagle/NeewerLite-Python/wiki/(1.1)-Keyboard-Shortcuts-(Hotkeys)) for a list of all of the hotkeys and what they do).  To assign a new key to a hotkey, click on the white box, and type a new key combination into it (if you click the box and type CTRL-H, the shortcut will be set to CTRL-H, once you save the preferences).  To restore the default value for a hotkey, click on the X button to the right of the shortcut's white field.

At the very bottom of the Global Preferences tab are 2 buttons, **Reset Preferences to Defaults**, which restores all preferences to their default values, and **Save Global Preferences**, which writes the currently stored global preferences to a file called `NeewerLite-Python.prefs` in the folder you have the program stored in (which NeewerLite-Python loads when the program first launches).  **NOTE!:** If you reset all preferences to their default values (which does restore all current in-program preferences to their default) but do not click on the Save Global Preferences button afterwards (to write those defaults back to the `NeewerLite-Python.prefs` file), the last saved preferences will still be used when NeewerLite-Python re-launches.  If you want to run the program with no custom preferences, you can also delete the `NeewerLite-Python.prefs` file.

**The Status Bar**

[[images/statusbar.png]]

The status bar at the bottom of the screen shows the currently running operation (searching for lights, linking, etc.), or the current bytestring being calculated to send to the light.