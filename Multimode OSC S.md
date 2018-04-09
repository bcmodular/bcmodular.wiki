={$Page}= 
----
==Description== 
[[include page="{$Page} Description"]]
==Type== 
[[OSC]]
==Module== 
[[image:MultiModeOscS.png]]
==Popup== 
[[image:MultiModeOscS-Popup.png]]
==Module Connections== 
||~ Label ||~ Type ||~ Description ||~ Control Range ||
|| **in** || [[bcmodular/Connections|Audio In]] || External audio input. Passes through to output in place of internal waveforms when chosen by wave select ||   ||
|| **f** || [[bcmodular/Connections|Sync]] || Input for controlling the frequency of the oscillator || Frequency ||
|| **pw** || [[bcmodular/Connections|Sync]] || Pulse Width Modulation input. Bipolar range where 0 = 50% duty-cycle (square) || Bipolar ||
|| **wave select** || [[bcmodular/Connections|Async]] || Selection of the oscillator waveform (Sine, Triangle, Saw Up, Saw Down, Square, Input) || Unipolar ||
|| **sy** || [[bcmodular/Connections|Sync]] || Receives a synchronization signal from the sync output on a Master oscillator ||   ||
|| **out** || [[bcmodular/Connections|Audio Out]] || The oscillator output ||   ||
==Popup Controls==
||~ Label ||~ Description ||
|| **WAVE** || Selection of the oscillator waveform (Sine, Triangle, Saw Up, Saw Down, Square, Input) ||