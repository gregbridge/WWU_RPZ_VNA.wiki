# Design 



# Testing 
The initial tests showed that this design faced many problems. Functions were created to plot the time domain graphs of the data read by the sound card and a rudimentary transfer function plotting program. Here I will detail testing post-build of the PCB, as most testing before the board's arrival was used to make changes to the PCB before its manufacturing. 

## Primary tests done
The first priority was verifying communication between the raspberry pi, oscillator, and sound card. The time domain graphing program was critical in this as it gave a graphical picture in how the Raspberry pi read the data, regardless of its behavior on the oscilloscope. A massive problem encountered was extreme clipping. This took up much of my effort only to discover that the Microphone Sensitivity must be set to 0, or it will amplify the input signal 10 times past the voltage cut off. It would read 100mV pK-pK voltage as +/- 1 Volt. Changing this setting eradicated that clipping error, however another occurred. 

[Insert photo of clipped signal]

The LM2904 op-amp had a critical flaw that, despite being rail to rail, it clipped at the 650 mV. This was confirmed both on the oscilloscope and the Time-domain plotting program. In [this](https://e2e.ti.com/support/amplifiers/f/14/p/807672/2989412#2989412) support forum submitted by Frohne, it is explained why this might be the case. The soundcard is outputting some current/voltage back into the op-amp through the mic input. The fix to this was to add a very small 180 Ohm resistor connecting the LM2904 output to ground. Further reading on why this configuration solved the error can be found [here](http://www.ti.com/lit/an/sloa277/sloa277.pdf) on page 9.