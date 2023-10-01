# Project Overview

## Overview
In this project, a simple weather monitor will be implemented. A BME280 sensor
will be used to measure temperature, humidity and pressure. The results will be
displayed on a 20x4 LCD.

![block_diagram](https://github.com/cu-ecen-aeld/final-project-PlaceholderForAProperUsername/assets/85904646/59a7e7d6-2faf-4420-a110-9a79179945dd)


## Target Build System
Yocto

## Hardware Platform
Raspberry Pi 4

## Open Source Projects Used
Only the basic yocto packages (poky/meta-openembedded/meta-raspberrypi) will be used.

## Previously Discussed Content
The yocto build script will be adapted to the current project will be used.

A daemon and start-stop scripts will be used.

The BME280 sensor and the 20x4 LCD will be implemented as char kernel devices.

## New Content
The 20x4 LCD will control GPIOs from the kernel.

The BME280 sensor will communicate via i2c.

## Shared Material
N/A

## Source Code Organization
The source code is integrated in a single meta layer. The BME280 driver and 20x4 LCD driver (HD44780) are in the recipes-kernel directory and the start-stop script and the daemon are located in recipes-utils

https://github.com/PlaceholderForAProperUsername/meta-aeld_final_project

## Schedule Page

https://github.com/users/PlaceholderForAProperUsername/projects/2

