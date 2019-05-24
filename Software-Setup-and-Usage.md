# Welcome to the WWU Raspberry Pi Zero Vector Network Analyzer Wiki!
This repository is for anyone wanting to build a cheap and effective Vector Network Analyzer. This page is dedicated to explaining the necessary software for running the Raspberry Pi Zero, VNA Hat, and properly reading and plotting data read in from the sound card. This project has a large list of library dependencies and runs on __python3__, which should be noted if the user aims to use/modify the code. The project was completed for the ENGR357 2019 project at Walla Walla University using work from previous students of ENGR 357 and the guidance of the instructor, Dr. Rob Frohne.

# Installation 
There are multiple steps needed for setting up your RPi-VNA (how I will be referring to it from now on). This setup process has multiple steps and I will list below those steps and instructions or resources on how best to complete them. Many of them I have provided (or am in the progress of providing) additional installation methods to lighten the difficulty of setup. The primary steps and their goals are listed below:

1. Set-up Raspbian Stretch environment
   - Update OS and Enable I2C 
2. Clone in Code from Github Repo
3. Install Python3 and necessary modules
   - This can be done via manual entry, running my shell script, or using a soon-to-be written PiBakery Image
4. Configure Soundcard with ALSA drivers
5. Run Calibration software when needed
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
***

