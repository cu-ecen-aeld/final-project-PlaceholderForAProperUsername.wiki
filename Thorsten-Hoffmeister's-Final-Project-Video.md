# Overview

This page provide's an overview of Thorsten Hoffmeister's contribution to the AELD Final Project.

# Video Outline

See <TODO: insert link to video>

This video demonstrates:

- Introduction of hardware used and how they are connected
- Implementation of the 20x4 LCD driver
- Implementation of the bme280 driver

## Challenges

- Adding a Linux Kernel Module with Yocto (I suspect I violated some naming convention by using - or _)
- Adding a Device Tree Overlay with Yocto (Couldn't get it to run after several hours and switched to the old style by hardcoding the information)

## Lessons Learned

- How to implement a Linux Kernel Device with Yocto
- How to use GPIO from the Kernel Space
- How to implement an I2C driver in kernel space