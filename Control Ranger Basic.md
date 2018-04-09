={$Page}= 
----
==Description== 
[[include component="page" wikiName="bcmodular" page="Control Ranger Basic Description"]]
==Type== 
[[CONTROL]]
==Module== 
[[image:Control-Ranger-Basic.png]]
==Popup== 
[[image:Control-Ranger-Basic-Popup.png]]
==Module Connections== 
||~ Label ||~ Type ||~ Description ||~ Control Range ||
|| **A** || [[Connections|Async]] || Control to be ranged should be connected here || Bipolar/Unipolar ||
|| **min/max** || [[Connections|Async]] || Control of minimum & maximum values in ranges A and B || Bipolar/Unipolar ||
|| **B** || [[Connections|Async]] || Ranger output for connection to chosen parameter control socket || Bipolar/Unipolar ||
==Popup Controls== 
||~ Label ||~ Description ||
|| **MIN A** || Minmum value of control range A ||
|| **MAX A** || Maximum value of control range A ||
|| **MIN B** || Minmum value of control range B ||
|| **MAX B** || Maximum value of control range B ||
|| **CTRL A** || Current control value in range A ||
|| **CTRL B** || Current control value in range B ||