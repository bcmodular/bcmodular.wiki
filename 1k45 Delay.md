={$Page}=
----
==Description==
[[include component="page" wikiName="bcmodular" page="1k45 Delay Description"]]
==Usage==
The delay time on the popup panel is shown in milliseconds (0.8 - 30.2ms) based on a 48kHz sample rate.
==Type==
[[DELAY]]
==Module==
[[image:1k45-Delay.png]]
==Popup==
[[image:1k45-Delay-Popup.png]]
==Module Connections==
||~ Label ||~ Type ||~ Description ||~ Control Range ||
|| **in** || [[bcmodular/Connections|Audio]] || Audio Input || ||
|| **dly** || [[Connections|Async]] || Control input for delay time || 36 - 1450 ||
|| **Out** || [[bcmodular/Connections|Audio]] || Audio Output || ||
==Popup Controls==
||~ Label ||~ Description ||
|| **DELAY** || Adjusts the delay time in milliseconds ||