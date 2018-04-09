={$Page}= 
----
==Description== 
[[include page="SS64 Description"]]
==Usage== 
See [[ScopeSync]] page for full details on usage of this module.
==Module== 
[[image:SS64.png]]
==Popup== 
[[image:SS64-Popup.png]]
==Panel== 
[[image:SS64-Panel.png]]
==Module Connections== 
||~ Label ||~ Type ||~ Description ||~ Control Range ||
|| **<span style="white-space: nowrap;">Data</span>** || [[Connections|Sync]] || The data portion of the ScopeSync communication stream (contains control values). Should be connected via a digital audio channel to the Left output channel of a ScopeSync DAW plugin || Unipolar ||
|| **<span style="white-space: nowrap;">Dest</span>** || [[Connections|Sync]] || The destination portion of the ScopeSync communication stream (contains references to controls). Should be connected via a digital audio channel to the Left output channel of a ScopeSync DAW plugin || Unipolar ||
|| **<span style="white-space: nowrap;">BC-Pipes</span>** || [[Connections|BC-Pipe]] || Depending on the setting selected in the module Popup window, these will output 64 channels of control data to a set of 8 BC-Pipes, defaulting to channel banks A, B, C, D, E, F, G and H. || Unipolar ||
|| **<span style="white-space: nowrap;">MIDI</span>** || [[Connections|MIDI]] || MIDI messages from the ScopeSync stream. If multiple Scope modules are processing a single ScopeSync stream, a MIDI merger must be used to combine the MIDI messages ||   ||
==Module Controls== 
||~ Label ||~ Description ||
|| **<span style="white-space: nowrap;">LED</span>** || Indicates that the ScopeSync connection is live ||
|| **<span style="white-space: nowrap;">Open Panel</span>** || Button to display ScopeSync Panel ||
==Popup Controls== 
||~ Label ||~ Description ||
|| **<span style="white-space: nowrap;">GROUP</span>** || Select which pair of control banks will be processed by this particular ScopeSync module ||
|| **<span style="white-space: nowrap;">CONTROL</span>** || Select which control to edit settings for in the section below it (see [[Control Edit]] for more details on these settings) ||
|| **<span style="white-space: nowrap;">Lock Headers</span>** || Choose whether the headers in the ScopeSync panel should be editable ||
==Panel Controls== 
||~ Label ||~ Description ||
|| **<span style="white-space: nowrap;">HEADER SCRIBBLE STRIP</span>** || Editable text section for control bank notes ||
|| **<span style="white-space: nowrap;">SS</span>** || Enable/disable ScopeSync link ||
|| **<span style="white-space: nowrap;">VAL</span>** || Show parameter values in native ScopeSync format 0.0000 -> 100.0000 or BCM format (as defined in [[Control Edit]]) ||