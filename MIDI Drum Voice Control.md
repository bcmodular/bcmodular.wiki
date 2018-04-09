={$Page}= 
----
==Description== 
[[include page="MIDI Drum Voice Control Description"]]
==Type== 
[[MIDI]]
==Module== 
[[image:MIDI-Drum-Voice-Control.png]]
==Popup== 
[[image:MIDI-Drum-Voice-Control-Popup.png]]
==S|C Equivalent== 
[[image:MIDI-Drum-Voice-Control-S-C.png]]
==Module Connections== 
||~ Label ||~ Type ||~ Description ||~ Control Range ||
|| **<span style="white-space: nowrap;">Esy</span>** || [[Connections|Esync]] || Esync return connection, to receive polyphony messages from envelopes ||   ||
|| **<span style="white-space: nowrap;">Min</span>** || [[Connections|MIDI]] || MIDI Input ||   ||
|| **<span style="white-space: nowrap;">Note</span>** || [[Connections|Async]] || Set the [[MIDI Note Numbers|MIDI note]] that this module responds to || Unipolar ||
|| **<span style="white-space: nowrap;">GIn</span>** || [[Connections|Gate]] || Gate signal input, e.g. from an MVC or gate output of a sequencer module. Used instead of the MIDI Input ||   ||
|| **<span style="white-space: nowrap;">vel (in)</span>** || [[Connections|Async]] || Set the velocity value to be used when the module is triggered by a gate signal || Unipolar ||
|| **<span style="white-space: nowrap;">mute (in)</span>** || [[Connections|Async]] || Connect the Mute Out of another Drum module to this input. When a signal is received here, the current sound is cut off. Typically used for hi-hat groups, where an open hi-hat sound might need to be closed by a closed hi-hat. ||   ||
|| **<span style="white-space: nowrap;">mute (out)</span>** || [[Connections|Async]] || Connect this to the Mute Input of another Drum module. Transmits a signal whenever the module is triggered ||   ||
|| **<span style="white-space: nowrap;">vel (out)</span>** || [[Connections|Async]] || Sends the current MIDI velocity value, either that received on the MIDI In, or that set on the **vel** input || Unipolar ||
|| **<span style="white-space: nowrap;">Go</span>** || [[Connections|Gate]] || Gate Output. Sends a gate signal whenever a MIDI Note On message is received at the MIDI In or a gate signal is received at the Gate Input ||   ||