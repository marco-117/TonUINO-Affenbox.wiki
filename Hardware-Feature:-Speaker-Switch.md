## Feature: Speaker Switch

If you use the AiO you can skip this text, because the AiO has the possibility to turn off the amplifier on the DFPlayer.

**For every other TonUNIO:**

The DFPalyer has an issue, that i hated. Every time you turn it on it makes this annoying sound.
For this Problem there is a solution. 

With two MOSFET you can build a switch for your speaker to avoid the soundat the startup.

A wiring diagram will be added soon!

When you want to activate the software feature for this switch you have to activateand and configurate the following defines in the Configuration.h.

`#define SPEAKER_SWITCH`

`#define SpeakerOnPin 8 //digital IO Pin`
