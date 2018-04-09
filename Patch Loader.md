={$Page}= 
----
==Description== 
[[include page="{$Page} Description"]]
==Usage== 
<span style="line-height: 1.5;">To load a patch into the Patch Loader simply open its Popup BC Panel, click on the disk icon and then browse to the patch you wish to load. Loading time will vary depending on the size of modular patch being loaded.</span>

The loaded modular patch retains it's own presets. Unlike other CLMs the modules in the Patch Loader patch don't respond to preset changes in the host patch. <span style="line-height: 1.5;">Where host preset response is required, two BC-Pipe connections allow control of 16 parameters by the host and MIDI program change messages from the Multi-Mo module can also be used to switch the presets in the loaded patch.</span>

When building patches to share with other Scope users care should be taken with the storage location of Patch Loader patches. If the user doesn't have the patches stored in exactly the same location then they will fail to load. In this instance one solution would be to create a folder in your C: drive into which any patches to be loaded by the patch loader would be placed. This folder can then be distributed alongside the host patch with instructions for the user to place the folder in their C: drive.
==Type== 
[[CLM]]
==Module== 
[[image:Patch-Loader.png]]
==Popup== 
[[image:Patch-Loader-Popup.png]]
==Connections== 
* 1x [[Connections|Audio Input]]
* 1x [[Connections|Audio Output]]
* 2x [[Connections|BC Pipe]]
* 8x [[Connections|Sync]]
* 1x [[Connections|MIDI Input]]
* 1x [[Connections|MIDI Output]]
==Module Controls== 
||~ Label ||~ Description ||
|| **Open Patch Window** || Button to display the loaded patch ||