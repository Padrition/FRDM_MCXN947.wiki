### Section index
* [Creating a module](https://github.com/Padrition/FRDM_MCXN947/wiki/Creating-a-module)
  - [Creating a dummy module](https://github.com/Padrition/FRDM_MCXN947/wiki/Creating-a-module#creating-a-dummy-module)

# Creating a module
In this section we will add our own module to `Zephyrs MicroPyhton`. I mostly use [this page](https://docs.micropython.org/en/v1.18/develop/porting.html#) from MicroPython documentation and source code as a reference.

## Creating a dummy module

First let's create a module that will just have one function that print's something out. It will also be registered and included into `Zephyrs MicroPython` build.

Let's create a `macro` with which we would be able to turn our module on and off like in [the previous article](https://github.com/Padrition/FRDM_MCXN947/wiki/Adding-modules-to-Zephyr-MicroPython#turning-modules-off-and-on). In `ports/zephyr/mpconfigport.h` we will define a macro :
```c
#define MICROPY_MY_MODULE           (1)
```

Now let's create a `modmymod.c` file in `ports/zephyr` directory and add the following code which I will explain after:
```c
#include "py/runtime.h"

#if MICROPY_MY_MODULE

static mp_obj_t mymod_info(void) {
    mp_print_str(MP_PYTHON_PRINTER, "hello from mymod\n");
    return mp_const_none;
}
static MP_DEFINE_CONST_FUN_OBJ_0(mymod_info_obj,mymod_info);

static const mp_rom_map_elem_t mymod_module_globals_table[] = {
    { MP_OBJ_NEW_QSTR(MP_QSTR___name__), MP_OBJ_NEW_QSTR(MP_QSTR_mymod) },
    { MP_OBJ_NEW_QSTR(MP_QSTR_mystr), MP_OBJ_NEW_QSTR(MP_QSTR_mystringvalue) },
    { MP_ROM_QSTR(MP_QSTR_info), MP_ROM_PTR(&mymod_info_obj)},
};
static MP_DEFINE_CONST_DICT(mymod_module_globals,mymod_module_globals_table);

const mp_obj_module_t mymod_module = {
    .base = {&mp_type_module},
    .globals = (mp_obj_dict_t *)&mymod_module_globals,
};

MP_REGISTER_MODULE(MP_QSTR_mymod, mymod_module);

#endif
```

First we include [C runtime APIs](https://docs.micropython.org/en/latest/develop/publiccapi.html#the-public-c-api) with:
```c
#include "py/runtime.h"
```

The we add preprocess macro pair to only include our module and code for it if `MICROPY_MY_MODULE` macro that we've defined is set to `(1)`:
```c
#if MICROPY_MY_MODULE
.
.
.
#endif
```

Then we create a function `mymod_info` that takes no arguments and returns `None`. This function will print *hello from mymod* once called.
Then we use `MicroPytons` API to create a function object that explicitly takes no arguments and is named `mymod_info_obj`.
```c
static mp_obj_t mymod_info(void) {
    mp_print_str(MP_PYTHON_PRINTER, "hello from mymod\n");
    return mp_const_none;
}
static MP_DEFINE_CONST_FUN_OBJ_0(mymod_info_obj,mymod_info);
```

Then we create a a table where we can list all objects that are to be included into it. The we turn the table into a dictionary by using `MP_DEFINE_CONST_DICT`: 
```c
static const mp_rom_map_elem_t mymod_module_globals_table[] = {
    { MP_OBJ_NEW_QSTR(MP_QSTR___name__), MP_OBJ_NEW_QSTR(MP_QSTR_mymod) },
    { MP_OBJ_NEW_QSTR(MP_QSTR_mystr), MP_OBJ_NEW_QSTR(MP_QSTR_mystringvalue) },
    { MP_ROM_QSTR(MP_QSTR_info), MP_ROM_PTR(&mymod_info_obj)},
};
static MP_DEFINE_CONST_DICT(mymod_module_globals,mymod_module_globals_table);
```

Then we create our module `mymod_module` setting it's type to `mp_type_module` and including our `mymod_module_globals` dictionary. After that we register the module under `mymod` name: 
```c
const mp_obj_module_t mymod_module = {
    .base = {&mp_type_module},
    .globals = (mp_obj_dict_t *)&mymod_module_globals,
};

MP_REGISTER_MODULE(MP_QSTR_mymod, mymod_module);
```

Finally we only need to include our module to `CMakeList.txt`:
```
set(MICROPY_SOURCE_PORT
    main.c
    help.c
    machine_i2c.c
    machine_spi.c
    machine_pin.c
    modbluetooth_zephyr.c
    modsocket.c
    modmymod.c # <== our module
    modzephyr.c
    modzsensor.c
    mphalport.c
    uart_core.c
    zephyr_device.c
    zephyr_storage.c
    mpthreadport.c
)
```

Now we can navigate to Zephyrs `/zephyr` directory and build the `Zephyr MicroPython port`:
```
west build -p always -b frdm_mcxn947/mcxn947/cpu0 ~/micropython/ports/zephyr
```

And flash it to the **FRDM-MCXN947** board:
```
west flash
```

Now we can import our `mymod` and print help text for it:
```python
import mymod
help(mymod)
```

Which will give us:
```
object <module 'mymod'> is of type module
  __name__ -- mymod
  mystr -- mystringvalue
  info -- <function>
```

Which shows all objects that we've included in the `mymod` module. We can also call the `info` function and use the `mystr` string:
```python
mymod.info()
hello from mymod

print(mymod.mystr)
mystringvalue
```
