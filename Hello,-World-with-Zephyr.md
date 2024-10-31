### Section Index
* [Hello, World with Zephyr]()

# Building and flashing programs on FRDM-MCXN947
In this section we will install(flash) on our board two programs to see if we have working Zephyr development environment. (See the [set up section](https://github.com/Padrition/FRDM_MCXN947/wiki/Setting-up-Zephyr) if you have not yet.)

## Building first program

First we need to navigate to the Zephyr directory we created in the [previous section](https://github.com/Padrition/FRDM_MCXN947/wiki/Setting-up-Zephyr).

In it you will need to source Pythons `venv` virtual environment if it is not sourced already.
#### Linux & macOS
```
source .venv/bin/activate
```

#### Windows
```
.venv\Scripts\activate.bat
```

this will enable us to use `west` utility.

Navigate to `/zephyr` directory, there are all necessary utilities, configurations, drivers and Zephyr RTOS itself.

From here we will build our first application. Zephyr provides multiple sample programs that are included in `/samples` directory. You can choose one you like, but here I will first guide you using `blinky` program that is included in '/basic/blinky'.

Use `west` to build it for our board:
```
west build -p always -b frdm_mcxn947/mcxn947/cpu0 samples/basic/blinky
```

`west` has a `build` tool that will build a program for our board. The `-p always` flag will do a clean (re)build and `-b` flag specifies the board we are building for. Last we specify the program we want to build.

After a successful building our binary will be saved in `/build` directory.


## Flashing first program

After we successfully build the `blinky` program we can flash it onto our board.

First we need to have the board connected to our PC. Connect USB-C to MCU-Link(J17) port and USB to your computer.

Run `flash` tool:
```
west flash
```
If every thing goes correctly the `blinky` program will be flashed onto your *FRDM-MCXN947* board and you will see bright red RGB light glowing with 1 second period.

> [!NOTE]
> Blinky is by default install on *FRDM-MCXN947* boards and you might not notice any change

> [!IMPORTANT]
> When I first tried to flash a program on my board I would get error saying that LinkServer is not installed
> or is not properly configured. If you getting the same error you can refer to [this](https://github.com/Padrition/FRDM_MCXN947/wiki/Setting-up-Zephyr#installing-nxp-linkserver) sub section.

By default `west flash` will use `LinkServer` to install binary onto the *FRDM-MCXN947* board. But if you choose, you can flash it with `J-Link`, [here](https://docs.zephyrproject.org/latest/boards/nxp/frdm_mcxn947/doc/index.html#using-j-link) is the subsection from Zephyr that describes how to do that.