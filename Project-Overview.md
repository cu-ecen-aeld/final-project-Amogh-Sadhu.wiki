
## Overview
The smart grid battery gateway(SGBG) project is an industrial Iot gateway which monitors battery health and grid voltage to perform peak shaving. It is a miniature version of a grid or we could also say a digital twin, implemented using beaglebone black using an custom linux distro which is built using the yocto-project. The SGBG montitors and logs the current state of the grid and irregularities using a custom driver. The main task of the driver includes reading from the ADC pins and logging it in the last 100 events of the grid in an circular buffer in kernel memory. An userspace socket application is also built which uses the driver to read the grid state and take apropriate actions.

## Motivation
The motivation of this project is to implement something which I have learned in the course time as some sort of a practical example. It will help me get a good grasp on the learned concepts and also improve my knowledge base.

## Goals
1. Reading the apropriate ADC data and managing it efficiently
2. After completing this project, will use it as a template for a real-time grid related personal project.


## Block diagram
![alt](https://github.com/cu-ecen-aeld/final-project-Amogh-Sadhu/blob/main/Project%20overview.drawio.png)

## Target Build System
This project is built using Yocto-project scarthgap release.

## Hardware Platform
This project intends to use beagle-bone black rev c as host to run the custom linux distro along with potentiometers and some LEDs to mimic battery and grid system.

## Open Source Projects Used
None at this point, will update if added later.

## Previously Discussed Content
The custom driver will be and extension of the aesdchar driver which was implemented in the course.
The custom socket application will also be an extension of the aesdsocket multithreading application which was implemented in the course.
The application will relay the information to the user(Other pc/laptop where you see the data) via the ethernet port of the beaglebone board.

## New Content
Reading ADC data via a custom driver

## Shared Material
Driver and application application to modify from [here](https://github.com/cu-ecen-aeld/assignments-3-and-later-Amogh-Sadhu)

## Source Code Organization



ApplicationX code and yocto repository will be hosted in in a repository at [here](https://github.com/cu-ecen-aeld/final-project-Amogh-Sadhu)


## Team project members:
 Amogh Sadhu 

## Schedule Page [click here](https://github.com/users/Amogh-Sadhu/projects/2)