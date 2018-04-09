={$Page}=
----
==Description==
[[include component="page" wikiName="bcmodular" page="2k Tap Delay Description"]]
==Usage==
The delay times on the popup panel are shown in milliseconds (0.8 - 41.7ms) based on a 48kHz sample rate.
==Type==
[[DELAY]]
==Module==
[[image:2k-Tap-Delay.png]]
==Popup==
[[image:2k-Tap-Delay-Popup.png]]
==Module Connections==
||~ Label ||~ Type ||~ Description ||~ Control Range ||
|| **in** || [[bcmodular/Connections|Audio]] || Audio Input || ||
|| **D1** || [[Connections|Async]] || Control input for Delay1 time || 36 - 2000 ||
|| **t1** || [[bcmodular/Connections|Audio]] || Delay1 Audio Output || ||
|| **D2** || [[Connections|Async]] || Control input for Delay2 time || 36 - 2000 ||
|| **t2** || [[bcmodular/Connections|Audio]] || Delay2 Audio Output || ||

==Popup Controls==
||~ Label ||~ Description ||
|| **DELAY1** || Adjusts the delay time in milliseconds ||
|| **DELAY2** || Adjusts the delay time in milliseconds ||