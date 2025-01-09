### Section index
 * [Bringing Zephyr port closer to NXP's port](https://github.com/Padrition/FRDM_MCXN947/wiki/Bringing-Zephyr-port-closer-to-NXP's-port)
   - [What we have now](https://github.com/Padrition/FRDM_MCXN947/wiki/Bringing-Zephyr-port-closer-to-NXP's-port#what-we-have-now)
   - [Adding missing modules](https://github.com/Padrition/FRDM_MCXN947/wiki/Bringing-Zephyr-port-closer-to-NXP's-port#adding-missing-modules)
   - [Table after adding modules](https://github.com/Padrition/FRDM_MCXN947/wiki/Bringing-Zephyr-port-closer-to-NXP's-port#table-after-adding-modules)
   - [Work in progres :green_circle: ](https://github.com/Padrition/FRDM_MCXN947/wiki/Bringing-Zephyr-port-closer-to-NXP%27s-port/#work-in-progress)

# Bringing Zephyr port closer to NXP's port
In this article I want to focus on bringing `MicroPython port on Zephyr` closer in terms of modules to `NXP's port of MicroPython`.

## What we have now
We've already did compare the two implementations back in [this article](https://github.com/Padrition/FRDM_MCXN947/wiki/Comparing-MicroPython-and-MicroPython-port-to-Zephyr#comparing-both-implementations). It yielded us this table:

| MicroPython Port to Zephyr | NXP's MicroPython implementation |
| --- | --- |
| | array |
| | asyncio |
| binascii | binascii |
| builins | builtins |
| | cmath |
| | collections |
| | deflate |
| | dht |
| | ds18x20 |
| errno | errno |
| | framebuf |
| gc | gc |
| hashlib | hashlib |
| | heapq |
| | io |
| | json |
| machine | machine |
| math | math |
| | mcx |
| micropython | micropython |
| | onewire |
| os | os |
| | platform |
| | random |
| | re |
| | select |
| | struct |
| socket | |
| sys | sys |
| time | time |
| | uasyncio |
| | uctypes |
| usys | usys |
| utime | utime |
| vfs | |
| zephyr | |
| zsensor | |

And it's visible that much of modules are missing from Zephyrs implementation. Let's add them then.

## Adding missing modules

First I would like to focus on `array`, `collections`, `io`, `struct` modules. The reason is that they are already defined in `mpconfigport.h` header file, but have their value set to `(0)`. Changing them to `(1)`:
```c
#define MICROPY_PY_ARRAY            (1)
#define MICROPY_PY_COLLECTIONS      (1)
#define MICROPY_PY_IO               (1)
#define MICROPY_PY_STRUCT           (1)
```
We can now try build and flash the MicroPython port:

```
west build -p always -b frdm_mcxn947/mcxn947/cpu0 ~/micropython/ports/zephyr
west flash
```

After building and flashing the *Zephyr port of MicroPython* to **FRDM-MCXN947** we can import and work with them:
```python
>>> import array
>>> help(array)
object <module 'array'> is of type module
  __name__ -- array
  array -- <class 'array'>
>>> import collections
>>> help(collections)
object <module 'collections'> is of type module
  __name__ -- collections
  namedtuple -- <function>
>>> import io
>>> help(io)
object <module 'io'> is of type module
  __name__ -- io
  open -- <function>
  StringIO -- <class 'StringIO'>
  BytesIO -- <class 'BytesIO'>
>>> import struct
>>> help(struct)
object <module 'struct'> is of type module
  __name__ -- struct
  calcsize -- <function>
  pack -- <function>
  pack_into -- <function>
  unpack -- <function>
  unpack_from -- <function>
```

Later I will add modules that were included in this subpart to a table and mark them with $${\color{lightgreen}green}$$.

There are some others modules that were available in `NXP's port` but not even listen in `mpconfigport.h`. Here I will add `deflate`, `framebuf`, `heapq`, `json`, `platform`, `random`, `re`, `select` and `uctypes` modules.

First it would be good to find where are they located and find with what macro they can be included:

Fortunately they are all in `/extmod/` directory. 

`deflate` has:
```c
#if MICROPY_PY_DEFLATE
```

`framebuf` has:
```c
#if MICROPY_PY_FRAMEBUF
```

`heapq` has:
```c
#if MICROPY_PY_HEAPQ
```

`json` has:
```c
#if MICROPY_PY_JSON
```

`platform` has:
```c
#if MICROPY_PY_PLATFORM
```

`random` has:
```c
#if MICROPY_PY_RANDOM
```

`re` has:
```c
#if MICROPY_PY_RE
```

`select` has:
```c
#if MICROPY_PY_SELECT
```

`uctypes` has:
```c
#if MICROPY_PY_UCTYPES
```

If we now add those macros to `mpconfigport.h` and set their value to `(1)`:
```c
#define MICROPY_PY_DEFLATE          (1)
#define MICROPY_PY_FRAMEBUF         (1)
#define MICROPY_PY_HEAPQ            (1)
#define MICROPY_PY_JSON             (1)
#define MICROPY_PY_PLATFORM         (1)
#define MICROPY_PY_RANDOM           (1)
#define MICROPY_PY_RE               (1)
#define MICROPY_PY_SELECT           (1)
#define MICROPY_PY_UCTYPES          (1)
```

Build and flash `MicroPython` to **FRDM-MCXN947**:
```
west build -p always -b frdm_mcxn947/mcxn947/cpu0 ~/micropython/ports/zephyr
west flash
```

Then we can use those modules too:
```python
>>> import deflate
>>> help(deflate)
object <module 'deflate'> is of type module
  __name__ -- deflate
  DeflateIO -- <class 'DeflateIO'>
  AUTO -- 0
  RAW -- 1
  ZLIB -- 2
  GZIP -- 3
>>> import framebuf
>>> help(framebuf)
object <module 'framebuf'> is of type module
  __name__ -- framebuf
  FrameBuffer -- <class 'FrameBuffer'>
  FrameBuffer1 -- <function>
  MVLSB -- 0
  MONO_VLSB -- 0
  RGB565 -- 1
  GS2_HMSB -- 5
  GS4_HMSB -- 2
  GS8 -- 6
  MONO_HLSB -- 3
  MONO_HMSB -- 4
>>> import heapq
>>> help(heapq)
object <module 'heapq'> is of type module
  __name__ -- heapq
  heappush -- <function>
  heappop -- <function>
  heapify -- <function>
>>> import json
>>> help(json)
object <module 'json'> is of type module
  __name__ -- json
  dump -- <function>
  dumps -- <function>
  load -- <function>
  loads -- <function>
>>> import platform
>>> help(platform)
object <module 'platform'> is of type module
  __name__ -- platform
  platform -- <function>
  python_compiler -- <function>
  libc_ver -- <function>
>>> import random
>>> help(random)
object <module 'random'> is of type module
  __name__ -- random
  getrandbits -- <function>
  seed -- <function>
>>> import re
>>> help(re)
object <module 're'> is of type module
  __name__ -- re
  compile -- <function>
  match -- <function>
  search -- <function>
>>> import select
>>> help(select)
object <module 'select'> is of type module
  __name__ -- select
  select -- <function>
  poll -- <function>
  POLLIN -- 1
  POLLOUT -- 4
  POLLERR -- 8
  POLLHUP -- 16
>>> import uctypes
>>> help(uctypes)
object <module 'uctypes'> is of type module
  __name__ -- uctypes
  struct -- <class 'struct'>
  sizeof -- <function>
  addressof -- <function>
  bytes_at -- <function>
  bytearray_at -- <function>
  NATIVE -- 2
  LITTLE_ENDIAN -- 0
  BIG_ENDIAN -- 1
  VOID -- 0
  UINT8 -- 0
  INT8 -- 134217728
  UINT16 -- 268435456
  INT16 -- 402653184
  UINT32 -- 536870912
  INT32 -- 671088640
  UINT64 -- 805306368
  INT64 -- 939524096
  BFUINT8 -- -1073741824
  BFINT8 -- -939524096
  BFUINT16 -- -805306368
  BFINT16 -- -671088640
  BFUINT32 -- -536870912
  BFINT32 -- -402653184
  BF_POS -- 17
  BF_LEN -- 22
  FLOAT32 -- -268435456
  FLOAT64 -- -134217728
  SHORT -- 402653184
  USHORT -- 268435456
  INT -- 671088640
  UINT -- 536870912
  LONG -- 671088640
  ULONG -- 536870912
  LONGLONG -- 939524096
  ULONGLONG -- 805306368
  PTR -- 536870912
  ARRAY -- -1073741824
```
Later I will add modules that were included in this subpart to a table and mark them with $${\color{blue}blue}$$.

Finally there are two left modules `asyncio` and `cmath`. `asyncio` is also located in `/etxmod` directory in `modasyncio.c`, in the same file we find :
```c
#if MICROPY_PY_ASYNCIO
```

In the same way we can add this macro to `mpconfigport.h` file:
```c
#define MICROPY_PY_ASYNCIO          (1)
```

`cmath` is located in `/py` directory in `modcmath.c` file. There we find:
```c
#if MICROPY_PY_BUILTINS_FLOAT && MICROPY_PY_BUILTINS_COMPLEX && MICROPY_PY_CMATH
```

`MICROPY_PY_BUILTINS_FLOAT` and `MICROPY_PY_CMATH` we need to add to `mpconfigport.h`
```c
#define MICROPY_PY_BUILTINS_FLOAT   (1)
#define MICROPY_PY_CMATH            (1)
```

And `MICROPY_PY_BUILTINS_COMPLEX` we need to set to `(1)`

```c
#define MICROPY_PY_BUILTINS_COMPLEX (1) #set to (1)
```

Build and flash `MicroPython` to **FRDM-MCXN947**:
```
west build -p always -b frdm_mcxn947/mcxn947/cpu0 ~/micropython/ports/zephyr
west flash
```

And we can now try to use them:
```python
>>> import cmath
>>> help(cmath)
object <module 'cmath'> is of type module
  __name__ -- cmath
  e -- 2.718282
  pi -- 3.141593
  phase -- <function>
  polar -- <function>
  rect -- <function>
  exp -- <function>
  log -- <function>
  sqrt -- <function>
  cos -- <function>
  sin -- <function>
```

`cmath` now works. But if we try to import `asyncio`:
```python
>>> import asyncio
Traceback (most recent call last):
  File "<stdin>", line 1, in <module>
ImportError: no module named 'asyncio'
```

We get an error that there is no such module as `asyncio`.

If we go to `/extmod/modasyncio.c` to the part where the module is being registered we will find the next row:
```c
MP_REGISTER_MODULE(MP_QSTR__asyncio, mp_module_asyncio);
```

This indicates that the module is named `_asyncio` rather than `asyncio`. After trying to import it with the right name:
```python
>>> import _asyncio
>>> help(_asyncio)
object <module '_asyncio'> is of type module
  __name__ -- _asyncio
  TaskQueue -- <class 'TaskQueue'>
  Task -- <class 'Task'>
```

We get it too.

Later I will add modules that were included in this subpart to a table and mark them with $${\color{yellow}yellow}$$.


I've also tried to import `onewire` module from `/extmod/onewire.c`, but when building it would cause build process to crash.

I was not able to locate `mcx`, `ds18x20`, `dht` and `uasyncio` modules.

## Table after adding modules
This is the state of our table after adding modules that were missing to `Zephyr's MicroPython port`:

| MicroPython Port to Zephyr | NXP's MicroPython implementation |
| --- | --- |
| $${\color{lightgreen}array}$$ | array |
| $${\color{yellow}\textunderscore asyncio}$$ | asyncio |
| binascii | binascii |
| builins | builtins |
| $${\color{yellow}cmath}$$ | cmath |
| $${\color{lightgreen}collections}$$ | collections |
| $${\color{blue}deflate}$$ | deflate |
| | dht |
| | ds18x20 |
| errno | errno |
| $${\color{blue}framebuf}$$ | framebuf |
| gc | gc |
| hashlib | hashlib |
| $${\color{blue}heapq}$$ | heapq |
| $${\color{lightgreen}io}$$ | io |
| $${\color{blue}json}$$ | json |
| machine | machine |
| math | math |
| | mcx |
| micropython | micropython |
| | onewire |
| os | os |
| $${\color{blue}platform}$$ | platform |
| $${\color{blue}random}$$ | random |
| $${\color{blue}re}$$ | re |
| $${\color{blue}selec t}$$ | select |
| $${\color{lightgreen}struct}$$ | struct |
| socket | |
| sys | sys |
| time | time |
| | uasyncio |
| $${\color{blue}uctypes}$$ | uctypes |
| usys | usys |
| utime | utime |
| vfs | |
| zephyr | |
| zsensor | |


This left only 5 modules missing in `Zephyrs MicroPython port`.

## Work in progress
I want to briefly touch on how `MicroPython` and `Zephyr` are constantly in development and new modules, better implementations etc. are constantly being added by the community. If you find something missing before trying to implement it try searching among issues and pull requests - there is a chance it might be just waiting to be merged. Actually something alike happened to me as I was preparing to start implementing support for `machine.PWM`. `PWM` sub-module was is in the time of writing is not implemented for `Zephyrs'` port in `MycroPython` repository, but there is a [pull request](https://github.com/micropython/micropython/pull/16046) that would bring it. Instead of trying to implement PWM myself I decided to clone those [changes](https://github.com/Ayush1325/micropython/tree/zephyr-pwm) from PR and try them out with **FRDM-MCXN947** board.

The only changes I needed to do is to create in cloned `MicroPython` fork `frdm_mcxn947_mcxn947_cpu0.conf` file in `/ports/zephyr/boards`. In the file add :
```
CONFIG_PWM=y
CONFIG_PWM_MCUX=y
```
Build and flash to the board from `Zephyr/zephyr` directory:
```
west build -p always -b frdm_mcxn947/mcxn947/cpu0 /path_to/micropython/ports/zephyr/
west flash
```

Then you can try use `machine.PWM`:
```python
from machine import PWM
pwm = PWM(("pwm0",0),freq=500, duty_ns=200)
print(pwm) # Outputs <PWM Controller 1003ad90 channel=0  duty_ns=200 freq=500, flags=0>
print(pwm.duty_ns()) #Outputs 200
``` 

The `PWM` sub-module would be added even without `CONFIG_PWM` and `CONFIG_PWM_MCUX` flags, but pwm device would not be enabled and you would be getting `ValueError: device pwm0 not found` error.