={$Page}= 
----
==Description== 
[[include page="MVC C Description"]]
==Type== 
[[MIDI]]
==Module== 
[[image:MVC-C.png]]
==Popup== 
[[image:MVC-C-Popup.png]]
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
|| **GlT** || [[Connections|Async]] || Set the amount of time to glide or gliss from one note to the next. (0-127) || Unipolar ||
|| **PtCk** || [[Connections|Async]] || Set the Pitch Track Centre Key (0 = C-2 to 127 = G8)* || Unipolar ||
|| **Unison** || [[Connections|Async]] || Set Unison On/Off (0 = Off, 1 = On). Small LED shows current status || Unipolar ||
|| **Uv** || [[Connections|Async]] || Set the number of Unison Voices (2-16) || Unipolar ||
|| **UD** || [[Connections|Async]] || Set the percentage amount of Detune for Unison Mode (0-100) || Unipolar ||
|| **Retrig** || [[Connections|Async]] || Set Retrigger On/Off (0 = Off, 1 = On). Small LED shows current status || Unipolar ||
|| **LoNote** || [[Connections|Async]] || Set Low Note Priority On/Off (0 = Off, 1 = On). Small LED shows current status || Unipolar ||
|| **Single** || [[Connections|Async]] || Set Single Mode On/Off (0 = Off, 1 = On). Small LED shows current status || Unipolar ||
|| **PB** || [[Connections|Async]] || Outputs MIDI value(s)? for Pitch Bend || Unipolar ||
|| **MW** || [[Connections|Async]] || Outputs MIDI value(s)? for Mod Wheel || Unipolar ||
|| **Vel** || [[Connections|Async]] || Outputs velocity value for current note (0-127) || Unipolar ||
|| **cAT** || [[Connections|Async]] || Outputs current channel aftertouch value (0-127) || Unipolar ||
|| **pAT** || [[Connections|Async]] || Outputs current polyphonic aftertouch value(s)? (0-127) || Unipolar ||
|| **note** || [[Connections|Async]] || Outputs [[MIDI Note Numbers|MIDI Note Number]] for current note (0-127) || Unipolar ||
|| **Foff** || [[Connections|Async]] || Outputs a frequency offset value for current note. Suitable for pitch control of Sample & STS OSC's || Unipolar ||
|| **pTrk** || [[Connections|Sync]] || Outputs ??? || Unipolar ||
|| **Freq** || [[Connections|Sync]] || Outputs converted frequency value for current note || Frequency ||
|| **Go** || [[Connections|Gate]] || Outputs Gate signals for each note || Gate ||
``*`` Note that these don't match standard [[MIDI Note Numbers|MIDI Note Number]] mapping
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
|| **P.TRK KEY** || Slider and textbox to set Pitch Track Centre Key (C-2 to G8) ||
|| **PB RANGE** || Slider and textbox to set Pitch Bend Range in semitones (0-24) ||
|| **Retrig** || Checkbox to set Retrigger On/Off ||
|| **Low Note** || Checkbox to set Low Note Priority On/Off ||
|| **Single** || Checkbox to set Single Mode On/Off ||
|| **POR/GLIS** || Slider and textbox to set Portamento/Glissando Mode (Off, Porta - Portamento, Gliss - Glissando, F. Porta - Fingered Portamento, F. Gliss - Fingered Glissando) ||
|| **GLIDE** || Slider and textbox to set the amount of time to glide or gliss from one note to the next (0-127) ||
|| **Unison On/Off** || Checkbox to set Unison On/Off ||
|| **U. VOICES** || Slider and textbox to set number of Unison Voices (2-16) ||
|| **U. DETUNE** || Slider and textbox to set percentage amount of Detune for Unison Mode (0-100) ||
|| **Curve Edit** || Open Curve Edit box (controls described below) ||
==Curve Controls== 
||~ Label ||~ Description ||
|| **TYPE** || Choose the curve to set (either VELOCITY or AFTERTOUCH) ||
|| **CURVE** || Choose the curve type to use (0-6). See picture of curve types above ||
|| **AMOUNT** || Sets how steep the curve is ||
|| **OFFSET** || Sets the offset for where the curve starts ||
==S|C Equivalent== 
[[image:MVC-C-S-C.png]]