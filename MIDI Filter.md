={$Page}= 
----
==Description== 
[[include page="MIDI Filter Description"]]
==Usage==
By default all MIDI events are selected for filtering. In this state all MIDI events will pass through the filtered MIDI output. By unchecking boxes in the popup the chosen MIDI channels and event types can be allowed to pass through the unfiltered output of the module
==Type== 
[[MIDI]]
==Module== 
[[image:MIDI-Filter.png]]
==Popup== 
[[image:MIDI-Filter-Popup.png]]
==Module Connections== 
||~ Label ||~ Type ||~ Description ||
|| **in** || [[Connections|MIDI]] || MIDI Input to be filtered ||
|| **Inv** || [[Connections|MIDI]] || Unfiltered MIDI data output ||
|| **Filter** || [[Connections|MIDI]] || Filtered MIDI data output ||
==Popup Controls== 
||~ Label ||~ Description ||
|| **All** || When checked all MIDI channels will be selected for filtering ||
|| **1-16** || Check boxes for individual selection of MIDI channels ||
|| **Note On** || When checked MIDI Note On events on selected channels will be filtered ||
|| **Note Off** || When checked MIDI Note Off events on selected channels will be filtered ||
|| **Key Pressure** || When checked MIDI Key Pressure events on selected channels will be filtered ||
|| **Control Change** || When checked MIDI Control Change events on selected channels will be filtered ||
|| **Program Change** || When checked MIDI Program Change events on selected channels will be filtered ||
|| **Chan Aftertouch** || When checked MIDI Channel Aftertouch events on selected channels will be filtered ||
|| **Pitch Bend** || When checked MIDI Pitch Bend events on selected channels will be filtered ||
|| **System** || When checked MIDI System (Common & Realtime) events on selected channels will be filtered ||