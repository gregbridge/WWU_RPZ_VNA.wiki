# Usage

After following all of the necessary steps, you should have your Pi ready to go.
In its current state, the software consists of config.py and sigRecTest.py (_likely to be renamed_). Make sure the Microphone Sensitivity is set AS LOW AS POSSIBLE. Increasing it will induce clipping into your data cause you many headaches debugging your messy data.


### Config.py 
This program is a file for holding global constants and will be used to store the Calibration value to be accessed by other programs.

### sigRecTest.py
This program currently is being used to test run the sound card and will be eventually be renamed once the Transfer Function plotting is finished. Requires no parameters and when run, collects samples and builds FFT array. It then plots these frequency responses. 
* Known Issues
   - Does not accept running sound card sample rate at 96 ksps, highest known sample rate is 48 ksps
   - Bogs down heavily when plotting many data points.
   - Needs mathematical verification from Dr. Frohne, am unsure if running FFT correctly.
   - Plots need labels

***
### libraries_list.txt
Simple text file with plain text list of needed python modules. Not up to date and likely to be removed thanks to addition of setup.sh

### setup.sh
Shell script to automate python installation process. Currently incomplete and not yet made executable. 

### Other Known Issues
   - ALSA Port error occasionally crashes Python Script, and requires being run again to successfully run.
   - Calibration Program needs to be written.