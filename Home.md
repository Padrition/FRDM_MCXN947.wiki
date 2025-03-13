### Section Index
* [*Home*](https://github.com/Padrition/FRDM_MCXN947/wiki)
  - [Overview](https://github.com/Padrition/FRDM_MCXN947/wiki#Overview)
  - [Resources about the technologies](https://github.com/Padrition/FRDM_MCXN947/wiki#resources-about-the-technologies)
  - [Setting up development environment](https://github.com/Padrition/FRDM_MCXN947/wiki#setting-up-development-environment)
    - [Zephyr set up and installation guide](https://github.com/Padrition/FRDM_MCXN947/wiki#settig-up-zephyr)
    - [First program with Zephyr :green_circle: ](https://github.com/Padrition/FRDM_MCXN947/wiki#first-program-with-zephyr)
    - [Using MicroPython on FRDM-MCXN947](https://github.com/Padrition/FRDM_MCXN947/wiki#using-micropython-on-frdm-mcxn947)
    - [MicroPython port to Zephyr](https://github.com/Padrition/FRDM_MCXN947/wiki#micropython-port-to-zephyr)
  - [Comparing MicroPython and MicroPython port](https://github.com/Padrition/FRDM_MCXN947/wiki#comparing-micropython-and-micropython-port)
  - [How modules are getting included](https://github.com/Padrition/FRDM_MCXN947/wiki#how-modules-are-getting-included)
  - [How to create a new module](https://github.com/Padrition/FRDM_MCXN947/wiki#how-to-create-a-new-module)
  - [Bringing two ports closer](https://github.com/Padrition/FRDM_MCXN947/wiki#bringing-two-ports-closer)
  - [Building HTTP server](https://github.com/Padrition/FRDM_MCXN947/wiki#building-http-server)

# Overview

This is a wiki for a bachelor thesis **MicroPython port for Zephyr RTOS**. In it I document my development process and steps taken during the preparation and future development for the thesis. This documentation can server for other developers, engineers and students that would like to try themselves with those technologies and bring them closer together.

# Resources about the technologies

[Zephyr RTOS](https://zephyrproject.org/) is an [open source](https://github.com/zephyrproject-rtos/zephyr) real time operating system used in embedded development. It provides a kernel, file system, device drivers, firmware, high and low level API and a broad hardware support.

[MicroPython](https://docs.micropython.org/en/latest/) is an [open source](https://github.com/micropython/micropython) subset of Python 3 programming language that is optimized
for use on micro controllers and embedded devices.

[FRDM-MCXN947](https://www.nxp.com/design/design-center/development-boards-and-designs/general-purpose-mcus/frdm-development-board-for-mcx-n94-n54-mcus:FRDM-MCXN947) is a NPX's development board that can extend it's capabilities with extension boards.

# Setting up development environment

### Settig up Zephyr

In [this section](https://github.com/Padrition/FRDM_MCXN947/wiki/Setting-up-Zephyr) you will be guided on how to set up you development environment. All the steps were tested only on Arch Linux, steps provided for other Linux distributions and other operating systems were taken from the [official get started guide](https://docs.zephyrproject.org/latest/develop/getting_started/index.html)

### First program with Zephyr

In [this section](https://github.com/Padrition/FRDM_MCXN947/wiki/Hello,-World-with-Zephyr) you will be guided on how to build a program for *FRDM-MCXN947* and install it on that board. I will also try to explain some Zephyr APIs and will help you write your own program.

### Using MicroPython on *FRDM-MCXN947*

In [this section](https://github.com/Padrition/FRDM_MCXN947/wiki/MicroPython-on-FRDM%E2%80%90MCXN947) you will be guided on how to install MicroPython on the *FRDM-MCXN947* board and how to write programs with Python's embedded subset and flash them onto the board.

### MicroPython port to Zephyr

In [this section](https://github.com/Padrition/FRDM_MCXN947/wiki/MicroPython-port-to-Zephyr-RTOS) you will be guided on how to build and install MicroPython on Zephyr RTOS. This section uses MicroPython port for Zephyr.

# Comparing MicroPython and MicroPython port

After setting up development environment and getting somewhat familiar with Zephyr, NXPs' MicroPython and MicroPyton port to Zephyr we can compare the two implementations.

In [this section](https://github.com/Padrition/FRDM_MCXN947/wiki/Comparing-MicroPython-and-MicroPython-port-to-Zephyr#comparing-both-implementations) I draw parallels between two implementations and try to find which one support which modules.

# How modules are getting included

In [this section](https://github.com/Padrition/FRDM_MCXN947/wiki/Adding-modules-to-Zephyr-MicroPython) I explore how do modules are getting added to MicroPython build, how we can influence what modules are getting added and what not and add an additional functionality to a module.

# How to create a new module

In [this section](https://github.com/Padrition/FRDM_MCXN947/wiki/Creating-a-module) I explore how to create and register a new `MicroPython` 
 module.

# Bringing two ports closer

In [this section](https://github.com/Padrition/FRDM_MCXN947/wiki/Bringing-Zephyr-port-closer-to-NXP's-port) I try to bring `Zephyr MicroPython port` and `NXP's MicroPython port` closer together in terms of modules.

# Building HTTP server
In [this section](https://github.com/Padrition/FRDM_MCXN947/wiki/HTTP-server) I create an HTTP server that serves HTML content with `Zephyr MicroPython port`.