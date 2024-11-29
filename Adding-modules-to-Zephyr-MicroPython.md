### Section Index
* [*Adding modules to Zephyr MicroPython*](https://github.com/Padrition/FRDM_MCXN947/wiki/Adding-modules-to-Zephyr-MicroPython)
  - [Turning modules off and on](https://github.com/Padrition/FRDM_MCXN947/wiki/Adding-modules-to-Zephyr-MicroPython#turning-modules-off-and-on)
  - [Adding functionality](https://github.com/Padrition/FRDM_MCXN947/wiki/Adding-modules-to-Zephyr-MicroPython#adding-functionality)

# How modules are being added to Zephyr MicroPython
In this section I want to try find out how different modules are being added to Zephyr MicroPython and try play around with it.

## Turning modules off and on
First lets try find out what controls which modules are getting included in the MicroPython build and what do not.

After jumping around between files in MicroPython directory, specifically `ports/zephyr` my attention was caught by `prj.conf` file. In the end of it we can find the following line:
```
CONFIG_MICROPY_CONFIGFILE="mpconfigport.h"
``` 

This suggests that what we might be looking for is located in `mpconfigport.h`.

And indeed in the `mpconfigport.h` we find the following lines:
```c
#define MICROPY_ENABLE_SOURCE_LINE  (1)
#define MICROPY_STACK_CHECK         (1)
#define MICROPY_ENABLE_GC           (1)
#define MICROPY_ENABLE_FINALISER    (MICROPY_VFS)
#define MICROPY_HELPER_REPL         (1)
#define MICROPY_REPL_AUTO_INDENT    (1)
#define MICROPY_KBD_EXCEPTION       (1)
#define MICROPY_PY_ASYNC_AWAIT      (0)
#define MICROPY_PY_BUILTINS_BYTES_HEX (1)
#define MICROPY_PY_BUILTINS_FILTER  (0)
#define MICROPY_PY_BUILTINS_MIN_MAX (0)
#define MICROPY_PY_BUILTINS_PROPERTY (0)
#define MICROPY_PY_BUILTINS_RANGE_ATTRS (0)
#define MICROPY_PY_BUILTINS_REVERSED (0)
#define MICROPY_PY_BUILTINS_STR_COUNT (0)
#define MICROPY_PY_BUILTINS_MEMORYVIEW (1)
#define MICROPY_PY_BUILTINS_HELP    (1)
#define MICROPY_PY_BUILTINS_HELP_TEXT zephyr_help_text
#define MICROPY_PY_ARRAY            (0)
#define MICROPY_PY_COLLECTIONS      (0)
#define MICROPY_PY_CMATH            (0)
#define MICROPY_PY_IO               (0)
#define MICROPY_PY_MICROPYTHON_MEM_INFO (1)
#define MICROPY_PY_MACHINE          (1)
#define MICROPY_PY_MACHINE_INCLUDEFILE "ports/zephyr/modmachine.c"
#define MICROPY_PY_MACHINE_I2C      (1)
#define MICROPY_PY_MACHINE_SPI      (1)
#define MICROPY_PY_MACHINE_SPI_MSB (SPI_TRANSFER_MSB)
#define MICROPY_PY_MACHINE_SPI_LSB (SPI_TRANSFER_LSB)
#define MICROPY_PY_MACHINE_PIN_MAKE_NEW mp_pin_make_new
#define MICROPY_PY_MACHINE_UART     (1)
#define MICROPY_PY_MACHINE_UART_INCLUDEFILE "ports/zephyr/machine_uart.c"
#define MICROPY_PY_STRUCT           (0)
#ifdef CONFIG_NETWORKING
// If we have networking, we likely want errno comfort
#define MICROPY_PY_ERRNO            (1)
#define MICROPY_PY_SOCKET           (1)
#endif
#ifdef CONFIG_BT
#define MICROPY_PY_BLUETOOTH        (1)
#ifdef CONFIG_BT_CENTRAL
#define MICROPY_PY_BLUETOOTH_ENABLE_CENTRAL_MODE (1)
#endif
#define MICROPY_PY_BLUETOOTH_ENABLE_GATT_CLIENT (0)
#endif
#define MICROPY_PY_BINASCII         (1)
#define MICROPY_PY_HASHLIB          (1)
#define MICROPY_PY_OS               (1)
#define MICROPY_PY_TIME             (1)
#define MICROPY_PY_TIME_TIME_TIME_NS (1)
#define MICROPY_PY_TIME_INCLUDEFILE "ports/zephyr/modtime.c"
#define MICROPY_PY_ZEPHYR           (1)
#define MICROPY_PY_ZSENSOR          (1)
#define MICROPY_PY_SYS_MODULES      (0)
#define MICROPY_LONGINT_IMPL        (MICROPY_LONGINT_IMPL_MPZ)
#define MICROPY_FLOAT_IMPL (MICROPY_FLOAT_IMPL_FLOAT)
#define MICROPY_PY_BUILTINS_COMPLEX (0)
#define MICROPY_ENABLE_SCHEDULER    (1)
#define MICROPY_VFS                 (1)
#define MICROPY_READER_VFS          (MICROPY_VFS)
```

Looking at this we can speculate that `0`s and `1`s are `off` and `on` switches for modules in the final MicroPython build.

Let's put this speculation to test and try to disable a module that was enabled for Zephyr's MicroPython port in the [previous section](https://github.com/Padrition/FRDM_MCXN947/wiki/Comparing-MicroPython-and-MicroPython-port-to-Zephyr#comparing-both-implementations)
the `hashlib` module:

```c
#define MICROPY_PY_HASHLIB          (0)
```

After that we will need to rebuild the MicroPython from Zephyr directory like we did [previously](https://github.com/Padrition/FRDM_MCXN947/wiki/MicroPython-port-to-Zephyr-RTOS) :
```
west build -p always -b frdm_mcxn947/mcxn947/cpu0 ~/micropython/ports/zephyr
west flash
```

> [!NOTE]
> After flashing this new build to the *FRDM-MCXN947* I experienced some issues with it. I want not able to connect to the board via serial port and was getting an error `Device /dev/ttyACM0 is locked.`.
>
> After several reflashing and erasing any data from the board with `LinkServer` I was able to connect to it, but neither could get an output or to send any input. It seams that I've "fixed" it by unplugging and plugging back the USB cable that I use to connect the board with my computer. Not sure if it was caused by the new build tho.

If we connect now to the board and try to import the `hashlib` module, which worked [before](https://github.com/Padrition/FRDM_MCXN947/wiki/Comparing-MicroPython-and-MicroPython-port-to-Zephyr#micropython-port-to-zephyr) we will get an error:
```
Traceback (most recent call last):
  File "<stdin>", line 1, in <module>
ImportError: no module named 'hashlib'
```

So we've found it, but let's make one more speculation and try to disable the `socket` module.
```c
#ifdef CONFIG_NETWORKING
#define MICROPY_PY_ERRNO            (1)
#define MICROPY_PY_SOCKET           (0)
#endif
```
Let's build and flash:

```
west build -p always -b frdm_mcxn947/mcxn947/cpu0 ~/micropython/ports/zephyr
west flash
```

Now when we try to import `socket` we do not get an error, even more if we run `help(socket)` after import we get an output as before:
```
object <module 'socket'> is of type module
  __name__ -- socket
  socket -- <class 'socket'>
  AF_INET -- 1
  AF_INET6 -- 2
  SOCK_STREAM -- 1
  SOCK_DGRAM -- 2
  SOL_SOCKET -- 1
  SO_REUSEADDR -- 2
  getaddrinfo -- <function>
  pkt_get_info -- <function>
```
So our second speculation did not hold.

Perhaps there is another place where the `socket` module is getting included. Let's search the `CMakeList.txt` file.

There we can find the following part:
```
set(MICROPY_SOURCE_PORT
    main.c
    help.c
    machine_i2c.c
    machine_spi.c
    machine_pin.c
    modbluetooth_zephyr.c
    modsocket.c # <= The socket module
    modzephyr.c
    modzsensor.c
    mphalport.c
    uart_core.c
    zephyr_device.c
    zephyr_storage.c
    mpthreadport.c
)
list(TRANSFORM MICROPY_SOURCE_PORT PREPEND ${MICROPY_PORT_DIR}/)
```

Here we can see that the `modsocket.c` gets included into the final MicroPython build regardless of how it's listed in `mpconfigport.h` file.
Let's try to comment out the `modsocket.c` from the `CMakeList.txt` file:
```
set(MICROPY_SOURCE_PORT
    main.c
    help.c
    machine_i2c.c
    machine_spi.c
    machine_pin.c
    modbluetooth_zephyr.c
    # modsocket.c
    modzephyr.c
    modzsensor.c
    mphalport.c
    uart_core.c
    zephyr_device.c
    zephyr_storage.c
    mpthreadport.c
)
```
And build it like this with:
```
west build -p always -b frdm_mcxn947/mcxn947/cpu0 ~/micropython/ports/zephyr
west flash
```

After that if we try to do `import socket` we get this:
```
Traceback (most recent call last):
  File "<stdin>", line 1, in <module>
ImportError: no module named 'socket'
```

And so we found two ways to turn on and off modules for Zephyrs' MicroPython port.

## Adding functionality
After learning how to turn on and off modules let's add something of our own.

Let's start simple and add a function to `hashlib` module (or any other if you want). This function will printout `Hello, hashlib` to standard output.

First let's find where `hashlib` is defined.
In the previous part of this section we could turn it on and off by tweaking value of `MICROPY_PY_HASHLIB` macro between `1` and `0` in `mpconfigport.h`. By searching for `MICROPY_PY_HASHLIB` in the `MicroPython` project structure we stumble upon the `modhashlib.c` file where the `hashlib` modules is defined.

Here we can add our function like this:
```c
static void hashlib_printsha(void){
    mp_print_str(MP_PYTHON_PRINTER, "Hello, hashlib\n");
}
```
> [!NOTE]
> I've added the code above after line 72


Here we define a static function called `hashlib_printsha` which takes no parameters. In it's body we use `mp_print_str` function that is defined in `micropython/py/mprint.h` and allows us to print a string to `MP_PYTHON_PRINTER` which is macro that defines our print stream.

When we compile `Zephyrs port of MicroPython`:
```
west build -p always -b frdm_mcxn947/mcxn947/cpu0 ~/micropython/ports/zephyr
```

The compiler warns us that this function is tho created, but never used:
```
warning: 'hashlib_printsha' defined but not used [-Wunused-function]
   73 | static void hashlib_printsha(void){
      |             ^~~~~~~~~~~~~~~~
```
 
Hence we are not done. In fact we need to create a wrapper for our function and add this wrapper to a table `mp_module_hashlib_globals_table` which will expose the function.

> [!NOTE]
> This function will work without a wrapper, but it will give additional input.
>
> You can additionally redefine the `hashlib_printsha` to be like the wrapper.

Let's start with wrapper and define it under our function:
```c
static mp_obj_t py_hashlib_printsha(void){
    hashlib_printsha();
    return mp_const_none;
}
```

This wrapper `py_hashlib_printsha` takes no arguments and returns `mp_obj_t` data type of which you can learn [here](https://docs.micropython.org/en/v1.18/develop/memorymgt.html?highlight=mp_obj_t#the-object-model). In this wrapper we simply call our `hashlib_printsha` function and return `mp_const_none`. 

The following said about `mp_const_none` in [this article](https://www.snaums.de/informatik/adding-a-module-to-micropython.html):
```
mp_const_none is a preprocessor-statement, which will be substituted to a pointer to mp_const_none_obj which in turn is an Python-object of mp_type_NoneType, which only has a print-function, that prints either "null" or "None". I don't want to go into more of a detail here.
```

Under this wrapper we define our constant object function with `MP_DEFINE_CONST_FUN_OBJ_0`:
```c
MP_DEFINE_CONST_FUN_OBJ_0(hashlib_printsha_obj,py_hashlib_printsha);
```
This macro wraps our function into an object called `hashlib_printsha_obj` and enforces that no argument will be used `_0`.

Finally we can add this object to a global table of `hashlib` module:

```c
tatic const mp_rom_map_elem_t mp_module_hashlib_globals_table[] = {
    { MP_ROM_QSTR(MP_QSTR___name__), MP_ROM_QSTR(MP_QSTR_hashlib) },
    #if MICROPY_PY_HASHLIB_SHA256
    { MP_ROM_QSTR(MP_QSTR_sha256), MP_ROM_PTR(&hashlib_sha256_type) },
    #endif
    #if MICROPY_PY_HASHLIB_SHA1
    { MP_ROM_QSTR(MP_QSTR_sha1), MP_ROM_PTR(&hashlib_sha1_type) },
    #endif
    #if MICROPY_PY_HASHLIB_MD5
    { MP_ROM_QSTR(MP_QSTR_md5), MP_ROM_PTR(&hashlib_md5_type) },
    #endif
    { MP_ROM_QSTR(MP_QSTR_printsha), MP_ROM_PTR(&hashlib_printsha_obj)}, // Our function 
};
```
This table define what will be exposed to `MicroPython` when `hashlib` module is imported.
This table consists of **key-value**  pairs where **key** is a representation of a `MicroPython` accessible name and **value** in our case is a pointer to our `hashlib_printsha_obj` object.

> [!NOTE]
> You can tweak the final name of the function by changing `MP_QSTR_printsha` like `MP_QSTR_hellohashlib`.

After added the **name-ptr** pair to the table we can build `MicroPython` again:
```
west build -p always -b frdm_mcxn947/mcxn947/cpu0 ~/micropython/ports/zephyr
```

Now we do not get any warnings, so let's flash it to the board:

```
west flash
```

On the board we can first check if the function was added to `hashlib` module:
```python
import hashlib
help(hashlib)
```
This gives us:
```
object <module 'hashlib'> is of type module
  __name__ -- hashlib
  sha256 -- <class 'sha256'>
  printsha -- <function>
```

Let's now call this function:
```python
hashlib.printsha()
```

And this prints out our text:
```
Hello, hashlib
```

Hence we successfully extended functionality of the `hashlib` module.