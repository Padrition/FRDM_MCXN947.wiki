### Section Index
* [MicroPython on FRDM-MCXN947](https://github.com/Padrition/FRDM_MCXN947/wiki/MicroPython-on-FRDM%E2%80%90MCXN947)
  - [Installing MicroPython on FRDM-MCXN947](https://github.com/Padrition/FRDM_MCXN947/wiki/MicroPython-on-FRDM%E2%80%90MCXN947#installing-micropython-on-frdm-mcxn947)
  - [Writing and flashing MicroPyton programs](https://github.com/Padrition/FRDM_MCXN947/wiki/MicroPython-on-FRDM%E2%80%90MCXN947#writing-and-flashing-micropyton-programs)

# MicroPython
[MicroPython](https://docs.micropython.org/en/latest/) is an open source subset of Python 3 tats optimized to be run on microcontroller and development boards.

In this section I will show how to use MicroPython to program *FRDM-MCXN947*.

## Installing MicroPython on FRDM-MCXN947

First we need to install MicroPython on the board.
As of November 2024, if you visit [MicroPython's download page](https://micropython.org/download/?vendor=NXP) and filter it for NXP's products you will not find *FRDM-MCXN947* in the list of supported devices(Maybe you can use the binary for the devices listed, but I've not tried). Sure there are ways to build the MicroPython binary from the source code for this board, but I will not dive into it, perhaps in some time there will be listed binaries for *FRDM-MCXN947*.

But we still can find binaries to install in [this article](https://community.nxp.com/t5/NXP-Tech-Blog/Quick-start-guide-for-MicroPython-on-FRDM-MCXN947-board/ba-p/1799949) from NXP. 

This article not only gives us a binary to work with, but also explains how we can install it and run our first MicroPython programs on *FRDM-MCXN947*. I would recommend give it a look, tho the methods used there to flash programs onto a board did not work for me.

After downloading `firmware.bin` from the [article page](https://community.nxp.com/t5/NXP-Tech-Blog/Quick-start-guide-for-MicroPython-on-FRDM-MCXN947-board/ba-p/1799949) we can install MicroPython onto our board.

First connect your *FRDM-MCXN947* via MCU-LINK(J17) to your PC.

Then run the following `LinkServer` command:
```
LinkServer flash MCXN947:FRDM-MCXN947 load firmware.bin  --addr 0
```

> [!NOTE]
> You can erase everything from the board with `LinkServer flash MCXN947:FRDM-MCXN947 erase `

> [!NOTE]
> If you do not have `LinkServer` installed reading [this part](https://github.com/Padrition/FRDM_MCXN947/wiki/Setting-up-Zephyr#installing-nxp-linkserver) of the [Setting up Zephyr](https://github.com/Padrition/FRDM_MCXN947/wiki/Setting-up-Zephyr) article.

This will install MicroPython onto the board and if we use a serial terminal to peek into the board we will see a welcome message and REPL like this:

```
MicroPython v1.23.0-preview.83.g6cc5c454f on 2024-02-02; FRDM_MCXN947 with MCXN947VDF
Type "help()" for more information.
>>> 
```

Here you can try to write some MicroPython code and play around with the board.

## Writing and flashing MicroPyton programs

> [!NOTE]
> For this subsection I did not try to use `rshell` for Windows, you can try using the article mentioned below.

Here I will show how to write and install your first MicroPython program onto the board and run it.

You also can use the method used in the [NXP article](https://community.nxp.com/t5/NXP-Tech-Blog/Quick-start-guide-for-MicroPython-on-FRDM-MCXN947-board/ba-p/1799949) but it did not work for me.

For the method I used you will need to setup a Python `venv` virtual environment.

```
python3 -m venv ~/MicroPythonProject/.venv
```

And source it:

```
source ~/MicroPythonProject/.venv/bin/activate
```

And install an `rshell` utility:
```
pip install rshell
```

This will help us connect to the REPL on out board, then we can simply copy our `main.py` program onto the board and it will run.

> [!NOTE]
> If you copy `main.py` program onto the board with MicroPython this program will run automatically when the board boots.

> [!TIP]
> Much more later on in the process of using MicroPython Zephyr port and trying to load programs on the FRDM-MCXN947 board
> I ran into the following issue:
> ```
> Copying '/home/padrition/main.py' to '/pyboard/main.py' ...
> timed out or error in transfer to remote: b'F'
> ```
> using `rshell`, after trying to increase buffer size, set or unset some flags I still didn't find a better solution to use `ampy` instead.
> To install `ampy` you will need to setup python virtual environment and install it using `pip` :
> ```
> pip install adafruit-ampy
> ```
> after that you can use on of the following commands:
> ```
> ampy --port /dev/ttyACM0 run you_micropython_code.py # will run the code on board and output boards output to your terminal
> ampy --port /dev/ttyACM0 run --no-output you_micropython_code.py # will not output boards output
> ```

In the same directory where you created Python `venv` environment create a `main.py` file and populate it with this code:
```Python
import machine, time

P3T_ADDR = 72

i2c = machine.I2C(5, scl=machine.Pin('P1_17'), sda=machine.Pin('P1_16'))

class P3T1755:
    def __init__(self, i2c, addr):
        self.addr = addr
        self.i2c = i2c

        self.i2c.writeto(self.addr, b'\x00')

    def read(self):
        temp_raw = i2c.readfrom(self.addr, 2)
        temp_converted = ((temp_raw[0] << 4) | (temp_raw[1] >> 4)) * 0.0625
        return temp_converted

ts = P3T1755(i2c, P3T_ADDR)

while(True):
    print("Temperature: {:.2f} Deg.C".format(ts.read()))
    time.sleep_ms(100)
```

Now close serial terminal connected to the board if you have one open or `rshell` will not be able to connect to REPL.

Connect `rshell` to the *FRDM-MCXN947* :

```
rshell -p /dev/ttyACM0
```

If everything ran good you will see similar output:
```
Using buffer-size of 32
Connecting to /dev/ttyACM0 (buffer-size 32)...
Trying to connect to REPL  connected
Retrieving sysname ... unknown
Testing if ubinascii.unhexlify exists ... Y
Retrieving root directories ... 
Setting time ... Nov 01, 2024
Evaluating board_name ... pyboard
Retrieving time epoch ... Jan 01, 2000
Welcome to rshell. Use Control-D (or the exit command) to exit rshell.
```

Now we just need to copy our `main.py` program code onto the board.

```
cp main.py /pyboard/
```

After copying we can close `rshell` and reset the *FRDM-MCXN947* by pressing and holding SW1(RESET) button that's near MCU-LINK(J17).

Now you can open serial terminal.

Here is the output I'm getting:

```
Temperature: 26.75 Deg.C
Temperature: 26.75 Deg.C
Temperature: 26.75 Deg.C
Temperature: 26.75 Deg.C
Temperature: 26.75 Deg.C
Temperature: 26.75 Deg.C
Temperature: 26.75 Deg.C
Temperature: 26.75 Deg.C
Temperature: 26.75 Deg.C
Temperature: 26.75 Deg.C
Temperature: 26.75 Deg.C
Temperature: 26.69 Deg.C
```

Which means that we've successfully wrote the program onto our *FRDM-MCXN947*.