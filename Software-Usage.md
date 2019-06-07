# Usage

After following all of the necessary steps, you should have your Pi ready to go.
In its current state, the software consists of config.py and sigRecTest.py (_likely to be renamed_). Make sure the Microphone Sensitivity is set AS LOW AS POSSIBLE. Increasing it will induce clipping into your data cause you many headaches debugging your messy data.


### Config.py 
This program is a file for holding global constants and will be used to store the Calibration value to be accessed by other programs.

### sigRecTest.py
This program has two primary features. Plot the voltages read in by the sound card in the time domain and plot the voltage data as frequency is changed. To enable one feature or the other use the following two commands:

For no frequency sweeping: `python3 sigRecTest.py` 

Plot with frequency sweep: `python3 sigRecTest.py -s`

* Known Issues
   - Does not accept running sound card sample rate at 96 ksps, highest known sample rate is 48 ksps.


### tfplot.py
Primary plotting program. In current iteration, sweeps 10 frequencies and grabs necessary data to create Bode plot of response. 
Run with `python3 tfplot.py`

* Known Issues
   - Due to ALSA error, can't take enough data points to build cleaner graph. 


***
### setup.sh
Shell script to automate python installation process. Currently incomplete and not yet made executable. 

### Other Known Issues
   - ALSA Port error occasionally crashes Python Script, and requires being run again to successfully run.
   - Calibration Program needs to be written.