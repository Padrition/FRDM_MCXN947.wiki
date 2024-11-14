### Section index
* [Comparing MicroPython and MicroPython port to Zephyr](https://github.com/Padrition/FRDM_MCXN947/wiki/Comparing-MicroPython-and-MicroPython-port-to-Zephyr)
  - [Supported modules](https://github.com/Padrition/FRDM_MCXN947/wiki/Comparing-MicroPython-and-MicroPython-port-to-Zephyr#supported-modules)
  - [Comparing both implementations](https://github.com/Padrition/FRDM_MCXN947/wiki/Comparing-MicroPython-and-MicroPython-port-to-Zephyr#comparing-both-implementations)


# Comparing MicroPython and MicroPython port to Zephyr

## Supported modules
First we will take a look into what modules are supported in both NXPs' MicroPython implementation and MicroPython port to Zephyr. After that is done we can compare both implementations in terms of modules they support.

From MicroPythons' [MicroPython libraries page](https://docs.micropython.org/en/latest/library/index.html) we can learn that on some ports of MicroPython we can view supported modules by using:
```Python
help('modules')
```

#### NXPs' MicroPython

After entering `help('modules')` to REPL we receive:
```
__main__          asyncio/stream    gc                os
_asyncio          binascii          hashlib           platform
_boot             builtins          heapq             random
_onewire          cmath             io                re
array             collections       json              select
asyncio/__init__  deflate           machine           struct
asyncio/core      dht               math              sys
asyncio/event     ds18x20           mcx               time
asyncio/funcs     errno             micropython       uasyncio
asyncio/lock      framebuf          onewire           uctypes
Plus any modules on the filesystem
```

Also the welcome message suggest that we can use `help(module name)` to get some information on the module, but first we need to import this module:
```Python
import cmath
help(cmath)
```
This returns:
```
object <module 'cmath'> is of type module
  __name__ -- cmath
  e -- 2.718282
  pi -- 3.141593
  phase -- <function>
  polar -- <function>
  rect -- <function>
  exp -- <function>
  log -- <function>
  log10 -- <function>
  sqrt -- <function>
  cos -- <function>
  sin -- <function>
```

From which we can deduce that `e` and `pi` are constants and there are mathematical functions like `sin` , `cos`, `sqrt` and others.

We also can use `help()` on module parts like this:
```Python
import array
help(array.array)
```
This will return us information for class `Array` of module `array`:
```
object <class 'array'> is of type type
  append -- <function>
  extend -- <function>
```

We can even use this on the functions, but we will be only informed that it's of type `function`.

#### MicroPython port to Zephyr

After entering `help('modules')` to REPL we get:
```
help('modules')
object modules is of type str
  find -- <function>
  rfind -- <function>
  index -- <function>
  rindex -- <function>
  join -- <function>
  split -- <function>
  rsplit -- <function>
  startswith -- <function>
  endswith -- <function>
  strip -- <function>
  lstrip -- <function>
  rstrip -- <function>
  format -- <function>
  replace -- <function>
  lower -- <function>
  upper -- <function>
  isspace -- <function>
  isalpha -- <function>
  isdigit -- <function>
  isupper -- <function>
  islower -- <function>
  encode -- <function>
```
Which means that current version of MicroPython port to Zephyr does not support using `help('modules')` to print out the implemented modules.

If we look to MicroPython ports' [README](https://github.com/micropython/micropython/blob/master/ports/zephyr/README.md) it has a
* list of supported features:
    * REPL (interactive prompt) over Zephyr UART console.
    * time module for time measurements and delays.
    * machine.Pin class for GPIO control, with IRQ support.
    * machine.I2C class for I2C control.
    * machine.SPI class for SPI control.
    * socket module for networking (IPv4/IPv6).
    * "Frozen modules" support to allow to bundle Python modules together with firmware. Including complete applications, including with run-on-boot capability.
    * virtual filesystem with FAT and littlefs formats, backed by either DiskAccess or FlashArea (flash map).

And we can try to use `help(module name)` again to get module information:
```Python
import time
help(time)
```
This gives us:
```
object <module 'time'> is of type module
  __name__ -- time
  time -- <function>
  time_ns -- <function>
  sleep -- <function>
  sleep_ms -- <function>
  sleep_us -- <function>
  ticks_ms -- <function>
  ticks_us -- <function>
  ticks_cpu -- <function>
  ticks_add -- <function>
  ticks_diff -- <function>
```
Also we can get information on module parts:
```Python
import machine
help(machine.Pin)
```
Return us help information for class `Pin` of module `machine`:
```
object <class 'Pin'> is of type type
  init -- <function>
  value -- <function>
  off -- <function>
  on -- <function>
  irq -- <function>
  IN -- 65536
  OUT -- 131072
  PULL_UP -- 16
  PULL_DOWN -- 32
  IRQ_RISING -- 88080384
  IRQ_FALLING -- 54525952
```
As with other implementation if we try to call `help()` on a function we will only find out that it's a function.


Although it seams from the lack of `help('modules')` and from the `supported feature list` that NXPs implementation has implemented more modules but do not rush for these conclusions.

If we try to import some modules that are not listed in `supported features`:
```Python
import math
help(math)
```

We will not only not get an error that module `math` do not exist but also a `help(math)` response:
```
object <module 'math'> is of type module
  __name__ -- math
  e -- 2.718282
  pi -- 3.141593
  sqrt -- <function>
  pow -- <function>
  exp -- <function>
  log -- <function>
  cos -- <function>
  sin -- <function>
  tan -- <function>
  acos -- <function>
  asin -- <function>
  atan -- <function>
  atan2 -- <function>
  ceil -- <function>
  copysign -- <function>
  fabs -- <function>
  floor -- <function>
  fmod -- <function>
  frexp -- <function>
  ldexp -- <function>
  modf -- <function>
  isfinite -- <function>
  isinf -- <function>
  isnan -- <function>
  trunc -- <function>
  radians -- <function>
  degrees -- <function>
```

After spending some time and through trial and error I've got this list of modules that I'm able to import and use `help()` on them:
```
binascii    hashlib        os        usys     zsensor

builins     machine        socket    utime

errno       math           sys       vfs

gc          micropython    time      zephyr
```

## Comparing both implementations

Here I've prepared  this table to let you compare available modules in both MicroPython implementations:

| MicroPython Port to Zephyr | NXP's MicroPython implementation |
| --- | --- |
| binascii | array |
| builins | asyncio |
| errno | binascii |
| gc | builtins |
| hashlib | cmath |
| machine | collections |
| math | deflate |
| micropython | dht |
| os | ds18x20 |
| socket | errno |
| sys | framebuf |
| time | gc |
| usys | hashlib |
| utime | heapq |
| vfs | io |
| zephyr | json |
| zsensor | machine |
| | math |
| | mcx |
| | micropython |
| | onewire |
| | os |
| | platform |
| | random |
| | re |
| | select |
| | struct |
| | sys |
| | time |
| | uasyncio |
| | uctypes |

> [!NOTE]
> Of all listed above modules **MicroPython NXP's implementation** do not support only `socket` module.
>
> In turn **MicroPython port to Zephyr** do not support `array`, `asyncio`, `cmath`, `collections`, `deflate`, `dht`,
> `ds18x20`, `framebuf`, `select`, `ausyncio`, `heapq`, `io`, `json`, `mcx`, `onewire`, `platform`, `random`, `re`,
> `struct`, `uctypes`.