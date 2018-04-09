={$Page}= 
----
==Description== 
[[include component="page" wikiName="bcmodular" page="Control Curve Description"]]
==Type== 
[[CONTROL]]
==Module== 
[[image:Control-Curve.png]]
==Popup== 
[[image:Control-Curve-Popup.png]]
==Module Connections== 
||~ Label ||~ Type ||~ Description ||~ Control Range ||
|| **in** || [[Connections|Async]] || Control signal input || Bipolar/Unipolar ||
|| **curv** || [[Connections|Async]] || Selection of curve type to be applied || Unipolar ||
|| **amt** || [[Connections|Async]] || Intensity of selected curve type || Unipolar ||
|| **ofst** || [[bcmodular/Connections|Async]] || +/- offset amount to be applied || Unipolar ||
|| **out** || [[bcmodular/Connections|Async]] || Control signal output || Bipolar/Unipolar ||
==Popup Controls== 
||~ Label ||~ Description ||
|| **CURVE** || Selection of curve type to be applied ||
|| **AMOUNT** || Intensity of selected curve type ||
|| **OFFSET** || +/- offset amount to be applied ||