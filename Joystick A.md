={$Page}= 
----
==Description== 
[[include component="page" wikiName="bcmodular" page="Joystick A Description"]]
==Usage== 
[[include page="Game Controller Resolution"]]
==Type== 
[[CONTROL]]
==Module== 
[[image:Joystick-A.png]]
==Popup== 
[[image:Joystick-A-Popup.png]]
==Module Connections== 
||~ Label ||~ Type ||~ Description ||~ Control Range ||
|| **X,Y,Z & R** || [[Connections|Async]] || 32-bit bipolar control outputs for each of the four axes || Bipolar ||
==Module Controls== 
||~ Label ||~ Description ||
|| **READY LED** || When lit indicates selected game controller is ready to use ||
==Popup Controls== 
||~ Label ||~ Description ||
|| **01-08** || Selection of game controller index as per windows game controller dialog for control of module ||
|| **ENABLE** || When selected the module attempts to discover selected game controller. Ready LED lights if successful ||
|| **RETURN TO ZERO** || Center spring option for mouse editing of each axis pair. ||
|| **FADER X,Y,Z & R** || Faders for precise control of each axis. ||