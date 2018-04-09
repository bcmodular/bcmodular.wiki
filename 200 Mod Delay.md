={$Page}=
----
==Description==
[[include component="page" wikiName="bcmodular" page="200 Mod Delay Description"]]
==Usage==
With a shorter delay of up to 200 samples, this module is useful for building flanger-like effects. The delay time on the popup panel is shown in milliseconds (0 - 4.2ms) based on a 48kHz sample rate.
==Type==
[[DELAY]]
==Module==
[[image:200-Mod-Delay.png]]
==Popup==
[[image:200-Mod-Delay-Popup.png]]
==Module Connections==
||~ Label ||~ Type ||~ Description ||~ Control Range ||
|| **in** || [[bcmodular/Connections|Audio]] || Audio Input || ||
|| **m** || [[Connections|Sync]] || Modulation input for delay time || ||
|| **MR** || [[Connections|Async]] || Control input for modulation range || Unipolar ||
|| **MO** || [[Connections|Async]] || Control input for modulation offset || Unipolar ||
|| **dly** || [[Connections|Async]] || Control input for delay time || 0 - 200 ||
|| **Out** || [[bcmodular/Connections|Audio]] || Audio Output || ||
==Popup Controls==
||~ Label ||~ Description ||
|| **DELAY** || Adjusts the delay time in milliseconds ||
|| **RANGE** || Adjusts the modulation range ||
|| **OFFSET** || Adjusts the modulation offset ||