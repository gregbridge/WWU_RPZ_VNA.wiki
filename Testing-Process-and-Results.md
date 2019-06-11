# Testing 
The initial tests showed that this design faced many problems. Functions were created to plot the time domain graphs of the data read by the sound card and a rudimentary transfer function plotting program. Here I will detail testing post-build of the PCB, as most testing before the board's arrival was used to make changes to the PCB before its manufacturing. 

## Primary tests done
The first priority was verifying communication between the raspberry pi, oscillator, and sound card. The time domain graphing program was critical in this as it gave a graphical picture in how the Raspberry pi read the data, regardless of its behavior on the oscilloscope. A massive problem encountered was extreme clipping. This took up much of my effort only to discover that the Microphone Sensitivity must be set to 0, or it will amplify the input signal 10 times past the voltage cut off. It would read 100mV pK-pK voltage as +/- 1 Volt. Changing this setting eradicated that clipping error, however another occurred. 

The LM2904 op-amp had a critical flaw that, despite being rail to rail, it clipped at the 650 mV. This was confirmed both on the oscilloscope and the Time-domain plotting program. In [this](https://e2e.ti.com/support/amplifiers/f/14/p/807672/2989412#2989412) support forum submitted by Frohne, it is explained why this might be the case. The soundcard is outputting some current/voltage back into the op-amp through the mic input. The fix to this was to add a very small 180 Ohm resistor connecting the LM2904 output to ground. Further reading on why this configuration solved the error can be found [here](http://www.ti.com/lit/an/sloa277/sloa277.pdf) on page 9.

## Time Plots

With these issues fixed, the Raspberry Pi was finally in an operating state where the full signal could be read in by the sound card. Testing the time domain data with different load configurations is key to understanding what is happening, as the Bode Plots could vary in output thanks to mathematical errors. The known load used was a 30 dB attenuator. It was also discovered that an internal capacitor within the sound card had a long delay when charging and switching millisecond delays needed to be introduced to get a full signal reading. The resulting plots are shown below:
### Plots with Short
![Time Response with Short](https://github.com/gregbridge/WWU_RPZ_VNA/blob/master/test_results/timeShortREF.png)
![](https://github.com/gregbridge/WWU_RPZ_VNA/blob/master/test_results/timeShortTEST.png)

### Plots with Load
![Plot with attenuator](https://github.com/gregbridge/WWU_RPZ_VNA/blob/master/test_results/timeLoadREF.png)
![](https://github.com/gregbridge/WWU_RPZ_VNA/blob/master/test_results/timeLoadTEST.png)

It is evident in the above figures that the Test channel sees a considerable loss of voltage across the wire. I verified proper resistors were used in the building of the low-pass filters however I have no way easy way to double-check each 0805 capacitor in the Test channel's filter. Probing on the Oscilloscope showed that the fault could be with the cable used.  

### Plots with Open
![Plot with no wire](https://github.com/gregbridge/WWU_RPZ_VNA/blob/master/test_results/timeOpenShort.png)
![](https://github.com/gregbridge/WWU_RPZ_VNA/blob/master/test_results/timeOpenTEST.png)

The above plot without a connection gives us a good measure of the isolation between the two channels.

This function gave a great read out and idea of the effectiveness of the sound card. To better understand the relationship between the oscillator and sound card, I developed an alternate plotting function for this program. It is called by typing ```pyhton3 sigRecTest.py -s 1``` and will plot the time domain response at 10 different frequencies, with ample delays to avoid clipping and vertical dotted lines to indicate where the frequency is changed. An example of this plot with an open circuit is shown below:
![Sweep Plot](https://github.com/gregbridge/WWU_RPZ_VNA/blob/master/test_results/timeOpenSweep.png)

## Transfer Function
The transfer function program is being held back by the the ongoing error with ALSA interrupting the sweeping process. It works almost as if every time it records data at a new frequency, the raspberry pi picks a number out of 100 and randomly decides to have the error. This has blocked me from creating graphs of 100 points or more, however I was able to upgrade from the previous 10 points to 30 points. The following bode plots are across the range of 1 MHz to 1.1 MHz and this was done to try pulling more consistent values. Once the Alsa error can be solved, enough data points can be plotted to better filter out the noise.

### Ten point plot - With Load
![](https://github.com/gregbridge/WWU_RPZ_VNA/blob/master/test_results/LoadMag.png)
![](https://github.com/gregbridge/WWU_RPZ_VNA/blob/master/test_results/LoadPhase.png)

### Thirty pt. Plot - Short
![](https://github.com/gregbridge/WWU_RPZ_VNA/blob/master/test_results/tfShortMag30.png)
![](https://github.com/gregbridge/WWU_RPZ_VNA/blob/master/test_results/tfShortPhase30.png)

### Thirty pt. Plot - Load
![](https://github.com/gregbridge/WWU_RPZ_VNA/blob/master/test_results/tfLoadMag30.png)
![](https://github.com/gregbridge/WWU_RPZ_VNA/blob/master/test_results/tfLoadPhase30.png)
### Thirty pt. Plot - Open
![](https://github.com/gregbridge/WWU_RPZ_VNA/blob/master/test_results/tfOpenMag30.png)
![](https://github.com/gregbridge/WWU_RPZ_VNA/blob/master/test_results/tfOpenPhase30.png)

## Conclusion
With the errors present, it is hard to come to a final verdict on the effectiveness of the bode plot. It currently is very susceptible to noise as evidenced by the bode plots however there appears to be good isolation between the two channels based on the time plots. Determining the cause for the steep loss of voltage for load and short tests would be critical in determining this project's viability, A calibration program would combat this effect however it may not be able to compensate enough for larger loads. This project met many but not all of it's intended goals and gives a good starting point for future development.