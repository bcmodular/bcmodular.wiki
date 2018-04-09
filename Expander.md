={$Page}= 
----
==Description== 
[[include component="page" wikiName="bcmodular" page="Expander Description"]]
==Usage== 
Attack and release times are sampletick based. Values for these controls on the popup panel are shown in seconds and milliseconds according to a 48kHz sample rate.
==Type== 
[[DYN]]
==Module== 
[[image:Expander.png]]
==Popup== 
[[image:Expander-Popup.png]]
==Module Connections== 
||~ Label ||~ Type ||~ Description ||~ Control Range ||
|| **in** || [[Connections|Audio]] || Audio input ||   ||
|| **out** || [[Connections|Audio]] || Audio output ||   ||
|| **SI** || [[Connections|Sync]] || Sidechain input ||   ||
|| **Th** || [[Connections|Async]] || Threshold control input || Unipolar ||
|| **R** || [[Connections|Async]] || Ratio control input || Unipolar ||
|| **AT** || [[Connections|Async]] || Attack time control input || 3 - 9600 ||
|| **RT** || [[Connections|Async]] || Release time control input || 3 - 1920000 ||
|| **G** || [[Connections|Async]] || Gain control input || Unipolar ||
|| **SO** || [[Connections|Async]] || Sidechain output || Unipolar ||

==Popup Controls== 
||~ Label ||~ Description ||
|| **THRESH** || Expander threshold adjustable between -60 and 0dB ||
|| **ATTACK** || Attack time 0.1 - 200 milliseconds @ 48kHz ||
|| **RELEASE** || Release time 0 - 40 seconds @ 48kHz ||
|| **RATIO** || Expander ratio adjustable between 1.0:1 and 10.0:1 ||
|| **GAIN** || Output gain (-inf to +18dB) with 0dB gain central value ||