={$Page}= 
----
[[BCM Modules]] have their own preset lists which are accessible separately from the host modular shell.
==Module Presets== 
Each BCM has a global preset list that can be opened from the button at the top right of its main control panel. These presets store all parameter settings of the BCM module and are only compatible with BCM modules of the same type.
----
==Control Presets== 
Additionally every BCM encoder and button has its own preset list which can be opened from the [[Control Edit]] panel. These presets store all settings relevant to the selected control (including label) with the exception of MIDI Ctrl assignment and are compatible across all [[BCM Modules]] as well as the following [[CLM]] and [[CONTROL]] modules: [[CLM-1188R]], [[Control Array]], [[Control Ranger]], [[Control Ranger 8]]

**Factory Encoder Presets**
To be added

**Factory Button Presets**
BC Modular includes a standard Preset List for Button controls from the [[Control Edit]] page, providing easy access to the most common configurations of parameter:
[[media type="custom" key="23586888"]]
||~ Preset Name ||~ Description ||
|| [[Default Toggle On]] || The most basic configuration of a latching On/Off button, typically to be used with switch controls. ||
|| [[Multi OSC Wave Select]] || Configuration for choosing the oscillator type to be used by a Multi [[bcmodular/OSC|Oscillator]] module, e.g. [[bcmodular/Multimode OSC M|Multimode OSC M]]. ||
|| MVC Midi Ch. ||   ||
|| MVC Porta. Mode ||   ||
N.B. If using a hardware controller (e.g. BCR2000 or BCF2000), the button's Control Mode and values for Val1 and Val2 must match the preset's value for correct bidirectional handling. Also see [[Known Issues]] regarding current issues with Factory Button Presets.