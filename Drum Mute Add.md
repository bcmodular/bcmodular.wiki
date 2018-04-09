={$Page}= 
----
==Description== 
[[include page="Drum Mute Add Description"]]
==Usage== 
Example usage for this module is where there are three hi-hats in a drum synth patch and triggering any of these hi-hats should mute the other two. In this case, there would need to be three Drum Mute Add modules, where a Drum Mute Add would be paired with the [[MIDI Drum Voice Control]] for each hi-hat sound. Each [[MIDI Drum Voice Control]] would have its Mute In connected to its Drum Mute Add's Mute Out and its Mute Out would be connected to the Mute In of each of the other two Drum Mute Adds. The following image shows this configuration:
[[image:Drum-Mute-Add-Usage.png]]
==Type== 
[[DRUM]]
==Module== 
[[image:Drum-Mute-Add.png]]
==Popup== 
[[image:Drum-Mute-Add-Popup.png]]
==S|C Equivalent== 
[[image:Drum-Mute-Add-S-C.png]]
==Module Connections== 
||~ Label ||~ Type ||~ Description ||~ Control Range ||
|| **in1** || [[Connections|Async]] || 1st Mute Input ||   ||
|| **in2** || [[Connections|Async]] || 2nd Mute Input ||   ||
|| **out** || [[Connections|Async]] || Mute Output, which combines the signals from **in1** and **in2** ||   ||