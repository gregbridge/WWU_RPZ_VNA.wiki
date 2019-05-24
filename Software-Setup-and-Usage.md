# Welcome to the Walla Walla University Raspberry Pi Zero Vector Network Analyzer Wiki!
This repository is for anyone wanting to build a cheap and effective Vector Network Analyzer. This page is dedicated to explaining the necessary software for running the Raspberry Pi Zero, VNA Hat, and properly reading and plotting data read in from the sound card. This project has a large list of library dependencies and runs on __python3__, which should be noted if the user aims to use/modify the code.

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

## Set-up Rasbian Stretch environment
If you are completely new to Raspberry Pi development 

