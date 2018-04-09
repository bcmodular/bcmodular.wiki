={$Page}= 
----
Download here: [[@http://bcmodular.co.uk/downloads/BCMODULAR_0_97b.zip|BCMODULAR_0_97b.zip]]

==New modules in v0.97b== 
# 12dB MultiMode Filter
# Allpass Reverberator
# Amplifier 12dB
# Async AND
# Async AND 3
# Async AND 4
# Async Event Count
# Async MUX 2
# Async NOT
# Async OR
# Async OR 3
# Async OR 4
# Async S-H lev-enb
# Async S-H trig-enb
# CLM-01124-1DSP
# CLM-1188-1DSP
# CLM-1188R-1DSP
# CLM-11124-1DSP
# Conditional Send
# Drum Mute Add 3
# Drum Mute Add 4
# Envelope Follower
# Fader A
# Fader S
# Feedback Mix
# Gate Switch
# MasterGain +48dB
# MIDI Clock
# MIDI Seq A
# Mix2 LVA
# Mono Insert Slot
# Multi OSC M
# Multi OSC S
# Raw PWM Osc
# Sample and Hold
# Sample and Hold Generator
# Saw-Pulse OSC
# Transcend Osc
# VU Meter S
# XITE-1 ADAT A Dest
# XITE-1 ADAT A Source
# XITE-1 ADAT B Dest
# XITE-1 ADAT B Source
# XITE-1 AES-EBU Dest
# XITE-1 AES-EBU Source
# XITE-1 Analog Dest
# XITE-1 Analog Source
# XITE-1 MIC-DI Source
# XITE-1 MIDI Dest
# XITE-1 MIDI Source
# XITE-1 Phones Dest
# XITE-1 Z-Link A Dest
# XITE-1 Z-Link A Source
# XITE-1 Z-Link B Dest
# XITE-1 Z-Link B Source

==Bug Fixes and New Features== 
* Altered DSP assignment on ASIO modules to fix XITE-1 compatibility issue
* Fixed preset name bug and missing connection indicators in BC882416 shell
* Fixed preset bug in Tiny Sine LFO module
* Fixed issue some users were having with the Patch Loader module
* Various gfx bugs in modules (misplaced connection indicators, text highlight, etc) fixed
* Old BCM Button preset bank didn't correspond to new parameter control ranges. New preset bank added
* MVC Parameter Control Inputs have been altered to respond to full unipolar range: 0-2147483647
* CLM Async and Sync sockets can now be named from the module popup panel