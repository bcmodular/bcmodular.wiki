={$Page}= 
----
==Description== 
[[include page="{$Page} Description"]]
==Type== 
[[OSC]]
==Module== 
[[image:MultiModeLFO.png]]
==Popup== 
[[image:MultiModeLFO-Popup.png]]
==Module Connections== 
||~ Label ||~ Type ||~ Description ||~ Control Range ||
|| **wave** || [[Connections|Async]] || Selection of the LFO waveform. || Unipolar ||
|| **gain** || [[Connections|Async]] || Gain control value in dB of LFO output || Level (0dB) ||
|| **R** || [[Connections|Async]] || Retrigger On = 2147483647 / Off = 0 || Min/Max ||
|| **f** || [[Connections|Sync]] || Value in Hz of the frequency of the LFO || Frequency ||
|| **Gate** || [[Connections|Gate]] || Gate input to retrigger LFO ||   ||
|| **Delay** || [[Connections|Async]] || Delay time for onset of modulation when a gate signal is received || Time ||
|| **FadeIn** || [[Connections|Async]] || Fade In (attack) time of LFO amp EG when a gate signal is received || Time ||
|| **FadeOut** || [[Connections|Async]] || Fade Out (decay) time of LFO amp EG when a gate off signal is received || Time ||
|| **Phase** || [[Connections|Async]] || Start phase of LFO waveform when a gate signal is received. Retrigger must be enabled for this to take effect. || Bipolar ||
|| **out** || [[Connections|Sync]] || LFO Output ||   ||
<span style="font-size: 1.3em; line-height: 1.5;">**Popup Controls**</span>
||~ Label ||~ Description ||
|| **WAVE** || Selection of the LFO waveform (sine, triangle, square, saw up, saw down, and random) ||
|| **DELAY** || Delay time for onset of modulation when a gate signal is received (0-3 seconds) ||
|| **FADE IN** || Fade In (attack) time of LFO amp EG when a gate signal is received (0-3 seconds) ||
|| **FADE OUT** || Fade Out (decay) time of LFO amp EG when a gate off signal is received (0-3 seconds) ||
|| **PHASE** || Start phase of LFO waveform when a gate signal is received (-180 - 180°). Retrigger must be enabled for this to take effect. ||
|| **GAIN** || Gain control value in dB of LFO output (-inf - 0.0dB) ||
|| **FREQ** || Value in Hz of the frequency of the LFO (0-80Hz) ||
|| **Retrigger On/Off** || Enables and disables retriggering of LFO from gate input ||