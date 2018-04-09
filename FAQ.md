={$Page}= 
----
===What does the BC stand for?=== 
It stands for "Better Control", as the package aims to improve on the overall control of Sonic Core's Modular.

===Do I need a Behringer midi controller to use BC Modular?=== 
You don't need any external controller to use BC Modular, as the on-screen modules can be controlled by mouse. However, to get more hands-on control, any standard midi controller (or windows compatible game controller) can be used. Currently, the ten BCM modules provided with BC modular have a similar appearance to the Behringer B-Control range of MIDI controllers. This is the only real benefit to using one of these as opposed to a different MIDI controller since what you see on screen will be a closer match to what you see on the controller.

===What is 14-bit MIDI control and how can I use it?=== 
Regular MIDI control is 7-bit which gives 127 steps across the range of your control. For many parameters this works fine with no noticable issues or artifacts. However, for some parameters more detailed control is required to fine tune values and avoid audible stepping. 14-bit MIDI control increases the number of steps to 16383 for smoother and more precise control.

To take advantage of 14-bit MIDI control, you will need to use a controller which either sends 14-bit pitch bend messages like Mackie Control or <span class="wiki_link_ext">14-bit MSB/LSB CC pairs ([[@http://www.midi.org/techspecs/midimessages.php#3|CC# 0-63]])</span>. Normally this higher resolution can only be fully achieved by MIDI controllers which feature endless encoders like the Behringer B-Control or Novation SL units since MIDI controllers using analog potentiometers (regular knobs / faders) rarely have AD converters with higher than 10-bit resolution.

For users who prefer sequencer automation to hands on control these 14-bit CC's can also be programmed from most popular DAW software or can be recorded via the included [[@http://ctrlr.org|Ctrlr]] panel.

[[include page="Game Controller Resolution"]]

===Scope is 32-bit and I record my audio at this resolution so why can't I get the same depth of control?=== 
You can. Just like Scope Modular, BC Modular can be modulated by audio rate signals.The additional IOs available in BC Modular allow for more modulation from external hardware or via software like [[@http://www.expert-sleepers.co.uk/silentway.html|Expert Sleepers Silent Way]]

===Are there any known issues?=== 
It's software, there always are! Please check here if you are having problems: [[Known Issues]]. If you find a problem that's not listed there, please post in the [[@http://bcmodular.co.uk/forum/viewforum.php?f=3|Support Forum]]