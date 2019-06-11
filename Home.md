# Welcome to the Wiki!
This repository is for anyone wanting to build a cheap and effective Vector Network Analyzer. This page is dedicated to explaining the necessary software for running the Raspberry Pi Zero, VNA Hat, and properly reading and plotting data read in from the sound card. This project has a large list of library dependencies and runs on __python3__, which should be noted if the user aims to use/modify the code. The project was completed for the ENGR-357 2019 project at Walla Walla University using work from previous students of ENGR-357 and the guidance of the instructor, Dr. Rob Frohne.

## Abstract
The purpose of this project was to complete the goal set out by Dr. Frohne to develop an affordable and accessible VNA. Previous models were burdened by limited data transfer rates between a micro controller and computer. My design aims to alleviate this issues and increase the accessibility of the VNA as a whole by replacing the computer + Ti board setup with a Raspberry Pi Zero and accompanying circuit board (commonly referred to as Hats). The goal was to lay the ground work for future development of features and create a good low cost VNA framework.

![](https://user-images.githubusercontent.com/28040601/59260620-d3014b00-8bf0-11e9-9dea-4712871c6a3a.jpg)

***
# Version 1 Schematics
The PCB and schematic need tweaking as additional resistors were added and an error was found in the low pass filter capacitor values. Two 180 ohm resistors were added to the buffer op amps to prevent a clipping issue found in physical development. Last update 6/11.

## Schematic
This project uses the same low-pass filter and switching design as the Version 5.0 boards. However the layout is different and there is the addition of buffer amplifiers to help with impedance matching between the filter and sound card.
![](https://user-images.githubusercontent.com/28040601/59254604-5c128500-8be5-11e9-9599-405c7b959787.PNG)

## PCB Design
Version 1 of this PCB aims to make the building process simple and fit snugly on top of the Raspberry Pi Zero. There is plenty of room for further addition of RF shields or other future improvements for future students.
![](https://user-images.githubusercontent.com/28040601/59254597-5a48c180-8be5-11e9-8243-771e72e2a771.PNG)