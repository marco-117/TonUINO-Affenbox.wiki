Five Buttons? Pump those numbers up, those ar rookie numbers!

Here you have the possibilitie to integrate more buttons over **ONE** analog input pin. Amazaing, inst it?
How many buttons? As much as you want, nearly.

One Limit is your hardware. You need an input device that supports analog voltage levels.
If these levels are to close, the TonUINO might not detect the levels clearly.

The other Limit are the possiblities of commands and short cuts you can link to an analog voltage level.
Per default there are 10 commands like pause, forward, backward and 9 short cuts.
So more than 19 analog buttons (or whatever) make no sense.

## Wirering
What kind of analog input wirering do i need? Whatever you want!

There is only one rule, the analog input needs an external pull down.
So that the neutral postion is 0V.

Note: The refernce level of the Aio is 4.095V, not 5V! Like the classic Arduino Nano.

**Note 2: The AiO has per default five regular buttons. With the analog input you can only use three regular buttons, because you need one of the analog input pins used by button four or five. In this case you have to deaktivate the** `#define FIVEBUTTONS`**!**

The rest is on you.

Why? How?

In the admin menu you have to teach the TonUINO every voltage level and link it to on command or short cut. This makes ist all variable for you.
Look in the Internet for a good analog input circuit/device/whatever and use it on your TonUNINO.
 
## Software integration
  
In the Configuratiion.h you can find some `#defines` for the aktivation and configuration of the analog input.

`#define ANALOG_INPUT  //activates the function`

`#define ANALOG_INPUT_PIN A4 //pin used for the analog input levels`

AiO users have to deaktivate `#define FIVEBUTTONS`!
