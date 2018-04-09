={$Page}= 
----
==Description== 
[[include page="MIDI Channel Changer Description"]]
==Type== 
[[MIDI]]
==Module== 
[[image:MIDI-Channel-Changer.png]]
==Popup== 
[[image:MIDI-Channel-Changer-Popup.png]]
==Module Connections== 
||~ Label ||~ Type ||~ Description ||~ Control Range ||
|| **MIn** || [[Connections|MIDI]] || MIDI Input for signal to have MIDI channel changed || ||
|| **Ch** || [[Connections|Async]] || Connection for setting the destination MIDI channel || Unipolar (1-16) ||
|| **out** || [[Connections|MIDI]] || MIDI Output with signal mapped to new MIDI channel || ||
==Module Controls== 
||~ Label ||~ Description ||
|| **Dest** || Text box for setting the destination MIDI channel ||
==Popup Controls== 
||~ Label ||~ Description ||
|| **DEST CH** || Slider for setting the destination MIDI channel ||