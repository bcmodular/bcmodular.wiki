={$Page}= 
----
==Description== 
[[include page="MVC B Description"]]
==Type== 
[[MIDI]]
==Module== 
[[image:MVC-B.png]]
==Popup== 
[[image:MVC-B-Popup.png]]
==S|C Equivalent== 
[[image:MVC-A-S-C.png]]
==Curves== 
[[include page="MVC Curves"]]
==Module Connections== 
||~ Label ||~ Type ||~ Description ||~ Control Range ||
|| **Min** || [[Connections|MIDI]] || MIDI Input ||   ||
|| **MidiCh** || [[Connections|Async]] || Set MIDI Channel to listen to messages on. || Unipolar ||
|| **PBr** || [[Connections|Async]] || Set Pitch Bend Range in semitones (0-24) || Unipolar ||
|| **Coarse** || [[Connections|Async]] || Set Coarse Tuning (-64 -> 64) || Unipolar ||
|| **Fine** || [[Connections|Async]] || Set Fine Tuning (-99 -> 99) || Unipolar ||
|| **Esy** || [[Connections|Esync]] || Handles Esync return signals from Envelopes etc. for polyphony management ||   ||
|| **pgM** || [[Connections|Async]] || Set Portamento/Glissando Mode || Unipolar ||
|| **GlT** || [[Connections|Async]] || Set the amount of time to glide or gliss from one note to the next. (0-127) || Unipolar ||
|| **Vel** || [[Connections|Async]] || Outputs velocity value for current note (0-127) || Unipolar ||
|| **AT** || [[Connections|Async]] || Outputs current channel aftertouch value (0-127) || Unipolar ||
|| **note** || [[Connections|Async]] || Outputs [[MIDI Note Numbers|MIDI Note Number]] for current note (0-127) || Unipolar ||
|| **Foff** || [[Connections|Async]] || Outputs a frequency offset value for current note. Suitable for pitch control of Sample & STS OSC's || Unipolar ||
|| **Freq** || [[Connections|Sync]] || Outputs converted frequency value for current note || Frequency ||
|| **Go** || [[Connections|Gate]] || Outputs Gate signals for each note || Gate ||
==Module Controls== 
||~ Label ||~ Description ||
|| **MidiCh** || Textbox to set MIDI Channel to listen to messages on ||
|| **Coarse** || Textbox to Set Coarse Tuning (-64 -> 64) ||
|| **Fine** || Textbox to Set Fine Tuning (-99 -> 99) ||
==Popup Controls== 
||~ Label ||~ Description ||
|| **MIDI CH** || Slider and textbox to set MIDI Channel to listen to messages on ||
|| **COARSE** || Slider and textbox to set Coarse Tuning (-64 -> 64) ||
|| **FINE** || Slider and textbox to set Fine Tuning (-99 -> 99) ||
|| **PB RANGE** || Slider and textbox to set Pitch Bend Range in semitones (0-24) ||
|| **POR/GLIS** || Slider and textbox to set Portamento/Glissando Mode (Off, Porta - Portamento, Gliss - Glissando, F. Porta - Fingered Portamento, F. Gliss - Fingered Glissando) ||
|| **GLIDE** || Slider and textbox to set the amount of time to glide or gliss from one note to the next (0-127) ||
|| **Curve Edit** || Open Curve Edit box (controls described below) ||
==Curve Controls== 
||~ Label ||~ Description ||
|| **TYPE** || Choose the curve to set (either VELOCITY or AFTERTOUCH) ||
|| **CURVE** || Choose the curve type to use (0-6). See picture of curve types above ||
|| **AMOUNT** || Sets how steep the curve is ||
|| **OFFSET** || Sets the offset for where the curve starts ||