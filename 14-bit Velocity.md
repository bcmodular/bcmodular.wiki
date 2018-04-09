={$Page}= 
----
==Description== 
[[include component="page" wikiName="bcmodular" page="14-bit Velocity Description"]]
==Usage==
The module features separate outputs for Note On & Note Off velocity control signals.
==Type== 
[[MIDI]]
==Module== 
[[image:14-bit-Velocity.png]]
==Popup== 
[[image:14-bit-Velocity-Popup.png]]
==Module Connections== 
||~ Label ||~ Type ||~ Description ||~ Control Range ||
|| **MIn** || [[Connections|MIDI]] || MIDI input connection ||   ||
|| **On** || [[bcmodular/Connections|Async]] || Note On velocity output || Unipolar ||
|| **Off** || [[bcmodular/Connections|Async]] || Note Off velocity output || Unipolar ||
==Popup Controls== 
||~ Label ||~ Description ||
|| **MIDI CH** || Selection of MIDI channel ||