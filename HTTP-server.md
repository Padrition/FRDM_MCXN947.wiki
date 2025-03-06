### Section index

# Introduction
As part of my Bachelor thesis I needed to put to test the knowledge and experience I would gain through the journey of working with FRDM-MCXN947, Zephyr and MicroPython. I was given a choice to either pickup and continue development of UI library, try to integrate some AI model with the board using MicroPython Zephyr port, or build a web server from where it will be possible to control the board. I chose the latter and in this article I will walk you through how I did so.

# Web server
The product of this section is an http server that serves simple `HTML` content with some `JS` from where you could send a request back to the server. 