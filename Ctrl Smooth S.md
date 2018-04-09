={$Page}= 
----
==Description== 
[[include component="page" wikiName="bcmodular" page="Ctrl Smooth S Description"]]
==Important note== 
Control smoothing does have a slight effect on control accuracy. In most cases it's an acceptable margin for error. However where precise control values are required, it's advisable not to use smoothing
==Type== 
[[CONTROL]]
==Module== 
[[image:Ctrl-Smooth-S.png]]
==Popup== 
[[image:Ctrl-Smooth-S-Popup.png]]
==Module Connections== 
||~ Label ||~ Type ||~ Description ||~ Control Range ||
|| **in** || [[Connections|Sync]] || Control signal input || Bipolar/Unipolar ||
|| **amt** || [[Connections|Async]] || Amount of smoothing to be applied || Unipolar ||
|| **out** || [[bcmodular/Connections|Sync]] || Control signal output || Bipolar/Unipolar ||
==Popup Controls== 
||~ Label ||~ Description ||
|| **AMOUNT** || Control of amount of smoothing applied to signal ||