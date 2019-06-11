# Installation 
There are multiple steps needed for setting up your RPi-VNA (how I will be referring to it from now on). This setup process has multiple steps and I will list below those steps and instructions or resources on how best to complete them. Many of them I have provided (or am in the progress of providing) additional installation methods to lighten the difficulty of setup. The primary steps and their goals are listed below:

1. Set-up Raspbian Stretch environment
   - Update OS and Enable I2C 
2. Clone in Code from Github Repo
3. Install Python3 and necessary modules
   - This can be done via manual entry, running my shell script, or using a soon-to-be written PiBakery Image
4. Configure Soundcard with ALSA drivers
5. Set Microphone Sensitivity to 0
6. Run Calibration if available
7. Test with sigRecTest.py
***

## 1. Set-up Rasbian Stretch environment
If you are completely new to Raspberry Pi development and have no idea where to start, I will refer you to the NOOBS installer set up by the Raspbeery Pi Foundation. It is a straightforward executable which sets up Raspbian (The most common OS) and the foundation has a lovely tutorial located [here.](https://projects.raspberrypi.org/en/projects/noobs-install) __Before you go__, make sure to enable  This tutorial will be updated in the future with a [PiBakery](https://www.pibakery.org/) section to further simplify Steps 1-3. Make sure to build an OS with the graphical interface, that is necessary for plotting and running this project.

If you already have a working Raspberry Pi or just got back from setting it up, here is what needs to be done.
__Update to latest Raspbian Stretch Version__ & __Enable I2C__. To upgrade to the latest Raspbian version, run these commands (if you are already up to date, then these commands will notify you of that and you may move along). Navigate up  to the terminal icon and open it. In it, run these commands:

`sudo apt-get update`

`sudo apt-get upgrade`

These may take a while to run. Once it has finished running, enter the command `>ls /dev/*i2c*` and if the output isn't `/dev/i2c-1` than i2c needs to be enabled. To do this, run this command:
`sudo raspi-config`. This will open up the Raspberry Pi's config interface. Using the arrow keys, navigate to `5 Interfacing options` and on `P5` select `yes` to enable it and `yes` when asked about automatic kernel loading.

These detailed with reference from sources [1](https://learn.sparkfun.com/tutorials/raspberry-pi-3-starter-kit-hookup-guide#getting-an-os) & [2](https://learn.sparkfun.com/tutorials/raspberry-pi-spi-and-i2c-tutorial/all#i2c-on-pi)

Note: The code used in this project assumes the si5351a is at the default i2c address. If you are not using that address please change the software accordingly. It also depends on the circuit python library developed for the [si5351a by Adafruit](https://learn.adafruit.com/adafruit-si5351-clock-generator-breakout/circuitpython) which have good code examples.

## 2. Clone in Code from Github Repo

Cloning in the repository to your raspberry pi will give you access to all of the necessary python code. However, if you are not wanting the KiCAD files to take space on your raspberry pi, consider doing a([sparse checkout](https://github.community/t5/How-to-use-Git-and-GitHub/How-can-I-download-a-specific-folder-from-a-GitHub-repo/td-p/88). A tutorial is linked for your reference.

## 3. Install Python3 and necessary modules
It is recommended you update python3 to the latest version.

Within the Python folder is a shell script to install the necessary python modules for this project. Making this script executable and running it will assume yes for installation and run. If you want to run ```pip3``` by hand, here is a list of the python modules that need to be installed:
--Numpy
--Matplotlib
--RPI.GPIO
--[adafruit-blinka](https://learn.adafruit.com/circuitpython-on-raspberrypi-linux/installing-circuitpython-on-raspberry-pi#install-python-libraries-3-10)
--[Adafruit-circuitpython-si5351](https://learn.adafruit.com/adafruit-si5351-clock-generator-breakout/circuitpython#python-installation-of-si5351-library-5-6)
--libffi-dev
--libffi6
--sounddevice


## 4. Configure ALSA to recognize your sound card
Use the linked tutorial to edit your raspberry pi's default audio output to be the sound card. [ALSA config commands](https://learn.adafruit.com/usb-audio-cards-with-a-raspberry-pi/updating-alsa-config)


## 5. Set Microphone Sensitivity to 0
This is important to avoid clipping. Set the microphone's sensitivity on the desktop interface to as low as possible. I was unable to get this setting to be saved as a default but if you are able to it is a MUST.

## 6. Run Calibration if available
A calibration program is not yet available.

## 7. Run sigRecTest.py
A good program to run initially to verify a proper installation is sigRecTest.py. 