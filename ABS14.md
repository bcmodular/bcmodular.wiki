={$Page}= 
----
==Description== 
[[include component="page" wikiName="bcmodular" page="ABS14 Description"]]
==Usage== 
To make use of this module you require a MIDI controller capable of sending 14-bit CC's like the [[Behringer B-Control]] or Novation SL MkII controllers. Alternatively the ABS14 CONTROLLER panel application included with BC Modular can be used.

The ABS14 module fully supports 14-bit CC input via it's MIDI In socket. However, MIDI output is restricted to preset recall of the module's internally stored CC values. In practice this means that your controller will be updated with the correct parameter values when switching presets on your BC Modular shell. Unlike the [[BCM Modules|BCM modules]] the ABS14 will not respond to changes of the parameters it's connected to via the BC Pipes outwith MIDI control - for example mouse control of parameters on popup panels. Therefore it's worth keeping this in mind when using the ABS14 MIDI Out so as to ensure your controller always matches the correct parameter values.
==Type== 
[[MIDI]]
==Module== 
[[image:ABS14.png]]
==Popup== 
[[image:ABS14-Popup.png]]
==Module Connections== 
||~ Label ||~ Type ||~ Description ||~ Control Range ||
|| **MIn** || [[bcmodular/Connections|MIDI]] || MIDI Input ||   ||
|| **01 - 32** || [[Connections|BC Pipe]] || 4x BC Pipe connections for the 32 controls || Unipolar ||
|| **Mo** || [[bcmodular/Connections|MIDI]] || MIDI Output ||   ||
==Popup Controls== 
||~ Label ||~ Description ||
|| **MIDI CH** || Select which Midi Channel the ABS14 Module uses ||