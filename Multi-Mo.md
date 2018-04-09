={$Page}= 
----
==Description== 
[[include component="page" wikiName="bcmodular" page="Multi-Mo Description"]]
==Type== 
[[MIDI]]
==Module== 
[[image:Multi-Mo.png]]
==Popup== 
[[image:Multi-Mo-Popup.png]]
==Module Connections== 
||~ Label ||~ Type ||~ Description ||~ Control Range ||
|| **Message Type** || [[bcmodular/Connections|Async]] || Control input for selection of MIDI message type || Unipolar ||
|| **Ch** || [[Connections|Async]] || Channel on which MIDI data will be output || Unipolar ||
|| **D1** || [[bcmodular/Connections|Async]] || Control input for 1st Data byte of MIDI message || Unipolar ||
|| **D2** || [[bcmodular/Connections|Async]] || Control input for 2nd Data byte of MIDI message || Unipolar ||
|| **Mo** || [[bcmodular/Connections|MIDI]] || MIDI output ||   ||
==Popup Controls== 
||~ Label ||~ Description ||
|| **MIDI CH** || Channel on which MIDI data will be output ||
|| **TYPE** || Selection of MIDI message type (NoteOff, NoteOn, PolyAT, CC, Program, ChanAT, PitchBnd & System) ||