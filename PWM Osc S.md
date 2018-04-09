={$Page}= 
----
==Description== 
[[include page="{$Page} Description"]]
==Type== 
[[OSC]]
==Module== 
[[image:PWMOscS.png]]
==Popup== 
[[image:PWMOscS-Popup.png]]
==Module Connections== 
||~ Label ||~ Type ||~ Description ||~ Control Range ||
|| f || [[bcmodular/Connections|Sync]] || Input for controlling the frequency of the oscillator || Frequency ||
|| pw || [[bcmodular/Connections|Sync]] || Pulse Width Modulation input. Bipolar range where 0 = 50% duty-cycle (square) || Bipolar ||
|| sy || [[bcmodular/Connections|Sync]] || Receives a synchronization signal from the sync output on a Master oscillator ||   ||
|| out || [[bcmodular/Connections|Audio Out]] || The oscillator output ||   ||