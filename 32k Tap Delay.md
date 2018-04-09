={$Page}= 
----
==Description== 
[[include component="page" wikiName="bcmodular" page="32k Tap Delay Description"]]
==Usage== 
The delay times on the popup panel are shown in milliseconds (4 - 682.7ms) based on a 48kHz sample rate.
==Type== 
[[DELAY]]
==Module== 
[[image:32k-Tap-Delay.png]]
==Popup== 
[[image:32k-Tap-Delay-Popup.png]]
==Module Connections== 
||~ Label ||~ Type ||~ Description ||~ Control Range ||
|| **in** || [[bcmodular/Connections|Audio]] || Audio Input ||   ||
|| **D1** || [[Connections|Async]] || Control input for Delay1 time || 194 - 32768 ||
|| **t1** || [[bcmodular/Connections|Audio]] || Delay1 Audio Output ||   ||
|| **D2** || [[Connections|Async]] || Control input for Delay2 time || 194 - 32768 ||
|| **t2** || [[bcmodular/Connections|Audio]] || Delay2 Audio Output ||   ||
|| **D3** || [[Connections|Async]] || Control input for Delay3 time || 194 - 32768 ||
|| **t3** || [[bcmodular/Connections|Audio]] || Delay3 Audio Output ||   ||
|| **D4** || [[Connections|Async]] || Control input for Delay4 time || 194 - 32768 ||
|| **t4** || [[bcmodular/Connections|Audio]] || Delay4 Audio Output ||   ||
|| **D5** || [[Connections|Async]] || Control input for Delay5 time || 194 - 32768 ||
|| **t5** || [[bcmodular/Connections|Audio]] || Delay5 Audio Output ||   ||
|| **D6** || [[Connections|Async]] || Control input for Delay6 time || 194 - 32768 ||
|| **t6** || [[bcmodular/Connections|Audio]] || Delay6 Audio Output ||   ||
|| **D7** || [[Connections|Async]] || Control input for Delay7 time || 194 - 32768 ||
|| **t7** || [[bcmodular/Connections|Audio]] || Delay7 Audio Output ||   ||
|| **D8** || [[Connections|Async]] || Control input for Delay8 time || 194 - 32768 ||
|| **t8** || [[bcmodular/Connections|Audio]] || Delay8 Audio Output ||   ||

==Popup Controls== 
||~ Label ||~ Description ||
|| **DELAY1 - DELAY8** || Adjusts the delay time in milliseconds ||