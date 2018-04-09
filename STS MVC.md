={$Page}= 
----
==Description== 
[[include page="STS MVC Description"]]
==Type== 
[[MIDI]]
==Module== 
[[image:STS-MVC.png]]
==Popup== 
[[image:STS-MVC.png]]
==Curves== 
[[include page="MVC Curves"]]
==Module Connections== 
||~ Label ||~ Type ||~ Description ||~ Control Range ||
|| **Esy** || [[Connections|Esync]] || Handles Esync return signals from Envelopes etc. for polyphony management ||   ||
|| **Min** || [[Connections|MIDI]] || MIDI Input ||   ||
|| **Mch** || [[Connections|Async]] || Set MIDI Channel to listen to messages on. || Unipolar ||
|| **PBr** || [[Connections|Async]] || Set Pitch Bend Range in semitones (0-24) || Unipolar ||
|| **CT** || [[Connections|Async]] || Set Coarse Tuning (-64 -> 64) || Unipolar ||
|| **FT** || [[Connections|Async]] || Set Fine Tuning (-99 -> 99) || Unipolar ||
|| **MW** || [[Connections|Async]] || Outputs Mod Wheel MIDI value(s)? || Unipolar ||
|| **vel** || [[Connections|Async]] || Outputs velocity value for current note (0-127) || Unipolar ||
|| **AT** || [[Connections|Async]] || Outputs current channel aftertouch value (0-127) || Unipolar ||
|| **note** || [[Connections|Async]] || Outputs [[MIDI Note Numbers|MIDI Note Number]] for current note (0-127) || Unipolar ||
|| **Foff** || [[Connections|Async]] || Outputs a frequency offset value for current note. Suitable for pitch control of Sample & STS OSC's || Frequency ||
|| **trig** || [[Connections|ASync]] || Outputs trigger value? || Unipolar ||
|| **Go** || [[Connections|Gate]] || Outputs Gate signals for each note || Gate ||
==Popup Controls== 
||~ Label ||~ Description ||
|| **MIDI CH** || Slider and textbox to set MIDI Channel to listen to messages on. ||
|| **COARSE** || Slider and textbox to set Coarse Tuning (-64 -> 64) ||
|| **FINE** || Slider and textbox to set Fine Tuning (-99 -> 99) ||
|| **PB RANGE** || Slider and textbox to set Pitch Bend Range in semitones (0-24) ||
|| **Curve Edit** || Open Curve Edit box (controls described below) ||
==Curve Controls== 
||~ Label ||~ Description ||
|| **TYPE** || Choose the curve to set (either VELOCITY or AFTERTOUCH) ||
|| **CURVE** || Choose the curve type to use (0-6). See picture of curve types above ||
|| **AMOUNT** || Sets how steep the curve is ||
|| **OFFSET** || Sets the offset for where the curve starts ||