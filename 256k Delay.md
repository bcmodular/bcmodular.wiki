={$Page}= 
----
==Description== 
[[include component="page" wikiName="bcmodular" page="256k Delay Description"]]
==Usage== 
The delay time on the popup panel is shown in milliseconds (0.004 - 5.461s) based on a 48kHz sample rate.
==Type== 
[[DELAY]]
==Module== 
[[image:256k-Delay.png]]
==Popup== 
[[image:256k-Delay-Popup.png]]
==Module Connections== 
||~ Label ||~ Type ||~ Description ||~ Control Range ||
|| **in** || [[bcmodular/Connections|Audio]] || Audio Input ||   ||
|| **dly** || [[Connections|Async]] || Control input for delay time || 194 - 262144 ||
|| **Out** || [[bcmodular/Connections|Audio]] || Audio Output ||   ||
==Popup Controls== 
||~ Label ||~ Description ||
|| **DELAY** || Adjusts the delay time in seconds ||