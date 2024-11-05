### Section Index
* [MicroPython port to Zephyr RTOS](https://github.com/Padrition/FRDM_MCXN947/wiki/MicroPython-port-to-Zephyr-RTOS)
  - [Getting started with MicroPyhon port to Zephyr](https://github.com/Padrition/FRDM_MCXN947/wiki/MicroPython-port-to-Zephyr-RTOS#getting-started-with-micropyhon-port-to-zephyr)
  - [Small program to test out the port](https://github.com/Padrition/FRDM_MCXN947/wiki/MicroPython-port-to-Zephyr-RTOS#small-program-to-test-out-the-port)

# MicroPython port to Zephyr RTOS

> [!NOTE]
> For this section you need to have Zephyr set up, because in this section we will use Zephyr development environment.
> If you have not read [this section](https://github.com/Padrition/FRDM_MCXN947/wiki/Setting-up-Zephyr)

## Getting started with MicroPyhon port to Zephyr
First we will need to clone MicroPythons' git repository.

```
git clone git@github.com:micropython/micropython.git
```

There in `/micropython/ports/zephyr/` lies our port that we will use for building MicroPython.

Now we need to open the directory where `Zephyr` is installed and create or source an existing Pythons' `venv` virtual environment.

#### Linux & macOS
Create virtual environment:
```
python3 -m venv ~/Zephyr/.venv
```
And source it:
```
source ~/Zephyr/.venv/bin/activate
```

#### Windows
Create virtual environment:
```
cd %HOMEPATH%
python -m venv Zephyr\.venv
```

And source it:
```
Zephyr\.venv\Scripts\activate.bat
```

Now we can try to build MicroPython port.

To build it for our `FRDM-MCXN947` board we can run:
```
west build -p always -b frdm_mcxn947/mcxn947/cpu0 ~/micropython/ports/zephyr
```

For me it ran into an error that says:
```
/micropython/ports/zephyr/modzephyr.c:52:5: error: too few arguments to function 'thread_analyzer_print'
   52 |     thread_analyzer_print();
      |     ^~~~~~~~~~~~~~~~~~~~~
```

[README](https://github.com/micropython/micropython/tree/master/ports/zephyr) in MicroPythons' `/ports/zephyr` suggests us to use Zephyr version `3.7.0`, so we can try it.

> [!NOTE]
> In the time of writing the branch `v3.7.0` was not to be found in `Zephyr` repository. Hence I used `v3.7-branch`.
> Consider checking the correct branch name beforehand.

```
cd zephyr 
git checkout v3.7-branch
west update
```

This will switch to the correct version and pull all commits.

Now we can try to build MicroPython again:
```
west build -p always -b frdm_mcxn947/mcxn947/cpu0 ~/micropython/ports/zephyr
```

And this time it builds without any error.

Let's try flash the binary to out board:
```
west flash
```

And if we connect to the board with serial port we can see a familiar message:
```
*** Booting Zephyr OS build v3.7.0-172-g0b41a2713e89 ***
MicroPython v1.25.0-preview.19.g594670e44 on 2024-11-05; zephyr-frdm_mcxn947 with mcxn947
Type "help()" for more information.
>>>
```

## Small program to test out the port

I wrote a small program to test and compare MicroPython on this board from [previous section](https://github.com/Padrition/FRDM_MCXN947/wiki/MicroPython-on-FRDM%E2%80%90MCXN947) with this MicroPython port on Zephyr.

```Python
import time
from machine import Pin

red = Pin(("gpio0", 10), Pin.OUT)
red.value(1)
green = Pin(("gpio0", 27), Pin.OUT)
green.value(1)

while True:
    green.value(0)
    time.sleep(1.5)
    red.value(0)
    time.sleep(1.5)
    green.value(1)
    time.sleep(1.5)
    red.value(1)
```

This will create a cycle in which the RGB led will switch lights like a traffic light.

