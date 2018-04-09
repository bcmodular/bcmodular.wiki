={$Page}= 
----
==Description== 
[[include page="{$Page} Description"]]
==Type== 
[[OSC]]
==Module== 
[[image:MultiModeOscM.png]]
==Popup== 
[[image:MultiModeOscM-Popup.png]]
==Module Connections== 
||~ Label ||~ Type ||~ Description ||~ Control Range ||
|| **in** || [[Connections|Audio In]] || External audio input. Passes through to output in place of internal waveforms when chosen by wave select ||   ||
|| **f** || [[Connections|Sync]] || Input for controlling the frequency of the oscillator || Frequency ||
|| **pw** || [[Connections|Sync]] || Pulse Width Modulation input. Bipolar range where 0 = 50% duty-cycle (square) || Bipolar ||
|| **wave select** || [[Connections|Async]] || Selection of the oscillator waveform (Sine, Triangle, Saw Up, Saw Down, Square, Input) || Unipolar ||
|| **sy** || [[Connections|Sync]] || Provides a synchronization signal for connection to sync input on a Slave oscillator ||   ||
|| **out** || [[Connections|Audio Out]] || The oscillator output ||   ||
<span style="font-size: 1.3em; line-height: 1.5;">**Popup Controls**</span>
||~ Label ||~ Description ||
|| **WAVE** || Selection of the oscillator waveform (Sine, Triangle, Saw Up, Saw Down, Square, Input) ||