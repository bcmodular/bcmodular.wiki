={$Page}= 
----
==Description== 
[[include component="page" wikiName="bcmodular" page="Control Ranger Basic S Description"]]
==Type== 
[[CONTROL]]
==Module== 
[[image:Control-Ranger-Basic-S.png]]
==Popup== 
[[image:Control-Ranger-Basic-S-Popup.png]]
==Module Connections== 
||~ Label ||~ Type ||~ Description ||~ Control Range ||
|| **A** || [[Connections|Async]] || Control to be ranged should be connected here || Bipolar/Unipolar ||
|| **min/max** || [[Connections|Async]] || Control of minimum & maximum values in ranges A and B || Bipolar/Unipolar ||
|| **B** || [[Connections|Sync]] || Ranger output for connection to chosen parameter control socket || Bipolar/Unipolar ||
==Popup Controls== 
||~ Label ||~ Description ||
|| **MIN A** || Minmum value of control range A ||
|| **MAX A** || Maximum value of control range A ||
|| **MIN B** || Minmum value of control range B ||
|| **MAX B** || Maximum value of control range B ||
|| **CTRL A** || Current control value in range A ||
|| **CTRL B** || Current control value in range B ||
|| **DISABLE SCALING** || When enabled gives straight Async to Sync conversion ||